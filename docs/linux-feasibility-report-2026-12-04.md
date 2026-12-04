# huidu-new（ver 1.1.29.0）Linux 部署可行性实查报告

日期：2026-12-04。方法：asar 清单/逐文件哈希比对、主进程源码定向 grep、REA 7.0.0 定向分析主进程（`rea/rea-new-main-evidence.json`）、sdk exe 仅 file/strings 级检查。**本报告不含 sdkkey.config 的任何密钥值。**

## ① 结论（verdict）

**能 Linux 部署，没有架构级卡点。** 新包的主程序与旧包（1.1.28.0）是**逐字节同一个构建**，旧包已完成的协议规格（PROTOCOL-SPEC）与 Linux 重写雏形（huidu-linux）全部继续适用。真正的 Windows 依赖只有 5 处，均为「换二进制 / 换命令拼法 / 补一个系统调用替代」的工程量，唯一需要决策的是 sdk exe：它是一个 Go 写的常驻 HTTP 服务、源码不在手边——但主程序有完整的 MQTT 直连模式可绕开它（见 ③-1）。

## ② 关键事实：新包 vs 旧包

| 项 | 结果 |
|---|---|
| app.asar 大小 | 311,161,008 字节，新旧相同 |
| app.asar SHA-256 | 新旧**完全一致**（`5304eaf6…84667`） |
| asar 文件清单 | 新 13,127 个文件，与旧逐一比对：文件名集合相同、每个文件的 size 与 integrity 哈希 **0 差异**（旧清单 15,217 条含 2,090 条目录条目，归一化后一致） |
| 主进程 `dist/electron/index.js`（327,479 字节，package.json main 入口，name=magic-control，version=1.0.0） | SHA-256 与旧 `huidu-analysis/main-index.js` **完全一致** |
| ver.ini | 1.1.28.0 → **1.1.29.0**（仅版本号标签） |
| port.ini | 内容与旧相同（mqtt 10010 / http 10011 / websocket 10012 / nginx 10013），仅行尾 LF/CRLF 差异（下载环节造成） |
| nginx.conf / fastcgi.conf | 与旧内容相同（仅行尾差异）；nginx.conf 的静态根仍写死 `C:/Users/Admin/lcdplayer/html`、listen 10013、带 white.ip 白名单 |
| **新增：`sdk/` 目录** | 旧包**没有** sdk（旧规格书注「本机缺失」）；新包补齐：`cn.huidu.device.api.exe`（8,012,800 字节）+ `config/sdkkey.config` + `config/serverhost.config`（0 字节空文件） |
| app-update.yml | 新仓不存在（旧包同样无实测记录，不构成差异点） |

REA 定向复核：对新 asar 以 `--source-path dist/electron/index.js` 分析成功（82 秒），subject SHA-256 与旧分析（`rea/results/rea-main-analysis.json`）一致，等于再次证明是同一 artifact。

## ③ 证据

### 原生模块（.node）清单——asar 内共 11 个

| 模块 | 平台构建 | Linux 处置 |
|---|---|---|
| `sqlite3/lib/binding/napi-v6-win32-unknown-x64/node_sqlite3.node`（1,829,888 B） | **仅 win32-x64** | 唯一真缺口。sqlite3 npm 包本身跨平台：Linux 上 `npm rebuild`/装官方 linux-x64 prebuild 即可；包内还自带 sqlite 源码 tar.gz 可现编。主进程 require sqlite3 仅 1 处（dms 数据库层） |
| `bufferutil/prebuilds/linux-x64/node.napi.node`（10,328 B） | darwin / **linux-x64** / win32 均有 | 现成可用（ws 性能优化件，可选） |
| `utf-8-validate/prebuilds/linux-x64/node.napi.node`（6,232 B） | darwin / **linux-x64** / win32 均有 | 现成可用（同上，可选） |
| `node-sass/vendor/win32-x64-93/binding.node`（2,040,320 B）、`darwin-x64-102_binding.node` | 无 linux | 主进程 0 处 require node-sass——只是前端构建期依赖，运行时不加载，**可忽略** |
| pdf-poppler 的 win/osx 二进制 | 见外部调用表 | 见 ③ 表 |

asar 内无任何 .exe/.dll（除 pdf-poppler unpacked 目录内的 win poppler DLL/EXE）。

### 外部程序调用清单（主进程 `dist/electron/index.js`，child_process 的 exec/execFile/spawn）

| 调用对象 | 调用方式与参数 | 频率 | Linux 替代 |
|---|---|---|---|
| **cn.huidu.device.api.exe**（sdk） | `startTool()`：先由 `modifySdk()` 把安装目录 `./sdk` 拷到工作目录 `C:/lcdplayer/nginx/sdk`，再 cmd 拼串 `C: & cd "<sdk工作目录>" & .\cn.huidu.device.api.exe -scandevice=true -stdout=false -verbose=false -lcdPlayerPort=<http端口10011> [-lcdPlayerHost=<本机IP>]`，`We.exec` 拉起后不管；关闭时 `taskkill /F /IM cn.huidu.device.api.exe` | **常驻服务**（见下） | 无现成 Linux 版二进制（见 ③-1）；或绕开（MQTT 模式） |
| ffmpeg / ffprobe | `handleFFmpegCmdInfo()`：工作目录 = `<_exePath>/ffmpeg/bin/`，命令拼成 Windows cmd 串 `<盘符>: & cd "<dir>" & ffmpeg -ss/-to/-vf scale …` / `ffprobe -v quiet -show_format -print_format json`。用途：视频转码、截取片段、首帧图、超大图缩放、媒体信息 | 按次拉起 | Linux ffmpeg/ffprobe 同名同参，系统包或静态构建；只需改命令拼法（去掉盘符 `&` 串联，改 cwd+execFile） |
| soffice（LibreOffice） | `cd <_exePath>/libreOffice/program/ & soffice --headless --invisible --convert-to pdf:writer_pdf_Export "<file>" --outdir "<dir>"` | 按次（Office 文档转 PDF） | Linux LibreOffice 的 soffice 命令行参数完全一致，改路径即可 |
| pdf-poppler | 主进程 `convertPdf2Pngs()` 调 `dl.convert(file,{format:"jpeg",scale:1024*倍率,out_dir,out_prefix})`；该库用 execFile 调其 unpacked 目录内 `pdftocairo`（win poppler-0.51 / osx poppler-0.62·0.66） | 按次（PDF 转图） | **有硬卡点**：pdf-poppler 的 `index.js` 写死只支持 darwin/win32，**其他平台直接 `process.exit(1)`**——而主进程在模块加载时就 require 它，Linux 上原样跑会一启动就退出。改法很小：弃用该库、直调系统 poppler-utils 的 `pdftocairo`（参数同构），或给它打平台补丁 |
| nginx.exe | 启动：安装目录 `./nginx` 拷到 `C:/lcdplayer/nginx`，补 white.ip/nginx.conf 后 `We.spawn("nginx.exe",{cwd:工作目录})`；reload 写死 `c: & cd C:/lcdplayer/nginx & nginx.exe -s reload`；关闭 `taskkill /F /IM nginx.exe` | 常驻（静态文件服务 :10013） | Linux nginx 同一 conf 即可（改掉写死的 `C:/Users/Admin/lcdplayer/html` 根路径）；spawn/kill/reload 换成 Linux 进程管理 |
| taskkill | 杀 sdk exe、nginx.exe 各 1 处 | — | pkill / 按 pid kill |
| reg.exe + 注册表 | Telemetry（Trace）模块：`reg.exe query HKLM\SOFTWARE\Microsoft\Cryptography /v MachineGuid`、自有键 `…\Huidu\LCDPlayer\Trace` 的 InstallationId 读/写 | 按次 | 非核心功能（上报身份）。Linux 用 `/etc/machine-id` 替代，Trace 可后置或关掉 |
| powershell / wmic | `getCpuSerial()`：`wmic cpu get ProcessorId` 或 PowerShell `Get-CimInstance Win32_Processor`；`getHardSerial()`：PowerShell 查 Win32_DiskDrive 序列号（失败兜底 "noknown"） | 按次 | 见 ③-2（lanUuid） |

### sdk exe 的形态（file/strings 级，未做原生反编译）

- `file`：PE32+ executable (console) x86-64, for MS Windows（stripped to external PDB）。
- **是 Go 程序，不是 .NET**：strings 含 `Go build ID`、`go1.20.14`、源码路径 `D:/VscodeWorkspace/go/cn.huidu.device.api/{api,base,data,device,task,data/lcd,data/led,data/proxy}`、goroutine 运行时串。Go 本身跨平台——若能拿到源码可直接编译 Linux 版；只有二进制时不能在 Linux 原生运行（Wine 不作正经方案）。
- **常驻 HTTP 服务**：主进程侧写死 `host=http://127.0.0.1:30080`（strings 侧亦见 `:30080`），接口：`GET /api/device/list/`（设备列表）、`POST /raw/<设备ID>`（设备命令透传）、`POST /raw/file/`、`/raw/localFile/`（节目文件）。鉴权：请求头 `sdkKey` + `date`(UTC) + `sign=HmacMD5(body+sdkKey+date, sdkSecret)`（CryptoJS）。主进程启动后每 **6 秒**轮询一次设备列表（`handlerSdkApi`），并做设备状态同步队列。
- sdkkey.config 格式：纯文本、逗号分隔的 **2 个十六进制令牌，长度分别为 16 与 96 字符**，无字段名、无 JSON 结构（值未记录）。主进程源码内另内嵌同名的 sdkKey/sdkSecret 常量用于上述签名（值未记录）。serverhost.config 为 0 字节空文件，无信息。
- strings 其他线索：`./config/`、`sdkkey.config`、`scandevice`、`lcdPlayerPort/lcdPlayerHost` 参数名、`/api/sdkkey/`、`/api/server/`、`/run.sh`（疑似给设备下发的脚本名）、DNS 223.5.5.5:53 与 8.8.8.8:53。

### 协议一致性（步骤 7）

主进程文件与旧包**逐字节相同**，故 UDP 发现（:9001 广播）、MQTT（aedes）、HTTP/WS 路由、协议枚举、lanUuid 算法与旧 `PROTOCOL-SPEC.md` **无任何差异**，无需逐条 diff。版本号 1.1.29.0 只是 ver.ini 标签，程序体未变。

## ④ 真卡点（按严重程度排序）

1. **sdk exe 无 Linux 版（唯一需要决策的点）**。它承担 api 通信模式下的设备发现/命令透传/节目下发。但主进程有第二种通信模式：配置 `communicationType.type` 非 `api` 时走 `startMqttCommunicationService`（aedes MQTT 直连设备，UDP 服务与模式无关恒开）——旧真机联调与 huidu-linux 雏形走的正是这条路。**结论：不用 sdk exe 也能部署；只有当目标设备只认 api 模式时，才需要向厂商要 Go 源码/Linux 版，或按其 127.0.0.1:30080 的 HTTP 接口规格（已摸清：路径+签名算法）自己重写一个等价服务。**
2. **lanUuid 依赖 Windows CPU 序列号**。`getLicense()=HMAC-MD5(固定盐, CPU序列号).toUpperCase()`，而 `getCpuSerial()` 只会 wmic/PowerShell 两招、失败即抛错。Linux 需给一个**稳定**的替代序列源（如 DMI 序列号 / `/etc/machine-id` 派生），且值一旦定下不能变（设备侧会比对 lanUuid 做绑定/上云配置）——这与旧项目已知的「lanUuid 卡点」是同一件事，新包没有变化也没有恶化。
3. **pdf-poppler 在 Linux 上会 `process.exit(1)`**（见上表）。一行级的坑：不处理则主进程一起动就死；处理只是换成直调系统 `pdftocairo`。
4. **sqlite3 只有 win32 预编译**。Linux 上重装/重编该一个模块即可，DB 文件与 SQL 不变。
5. **满地的 Windows 命令拼串与写死路径**：盘符 `X: & cd … & …` 拼法、`C:/lcdplayer/nginx` 工作目录、nginx.conf 里 `C:/Users/Admin/lcdplayer/html`、`taskkill`、`reg.exe`/Trace 注册表身份。都是机械替换（路径常量 + execFile 化 + machine-id），无逻辑难点，但数量多，需一轮集中清理。
6. Electron 壳本身：若走「原样跑 Electron」路线需 Linux 版 Electron 运行时重打包；若走 huidu-linux 的 Node 服务重写路线则与壳无关。两种路线都不受 1–5 之外的额外限制。

## 附：产物清单（~/workspace/huidu-new-check/）

- `app.asar`、`cn.huidu.device.api.exe`、`ver.ini`、`port.ini`、`nginx.conf`、`fastcgi.conf`、`sdkkey.config`（0600，仅本地核对格式，未写入任何报告）
- `asar-list-new.txt`（13,127 文件，含 size/unpacked 标记）、`added.txt`/`removed.txt`（与旧清单 diff，removed 全为旧清单的目录条目）
- `extract/dist/electron/index.js` + `extract/package.json`（解出的主进程与清单）
- `external-calls-evidence.txt`（外部调用上下文摘录，**已脱敏**）
- `sdk-strings.txt`（sdk exe strings 全量）
- `rea/rea-new-main-evidence.json`（REA 定向分析证据，约 202 MB）+ summary/err
