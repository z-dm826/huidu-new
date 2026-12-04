# huiduforklinux

> 灰度科技 LCDPlayer 控制软件 **Windows → Linux** 迁移（逆向重写）项目规划
>
> 状态：**可行性验证完成，尚未开始编码** ｜ 最后更新：2026-12-01

---

## 0. 一句话结论

**可以迁移。不需要逆向 Windows SDK——源码里已存在纯 JS 的 `mqtt` + `udp` 通信路径，可完全绕开那个缺失的 `cn.huidu.device.api.exe`。** 安卓设备端无需改动，全部适配工作集中在服务端；唯一必须继承的关键是原服务的 `lanUuid`。

---

## 1. 项目背景

### 1.1 目标程序

| 项 | 值 |
|---|---|
| 原始包 | `C:\App\test\LCDPlayer\dist\LCDPlayer.exe` |
| 应用身份 | magic-control 1.0.0（基于灰度科技 SDK 二次开发），作者邮箱 icrank@qq.com |
| 厂商 | **深圳市灰度科技股份有限公司**（huidu.cn） |
| 技术栈 | Electron + Vue3 + Element Plus + SQLite + aedes(MQTT) + ffmpeg + LibreOffice + nginx |
| 当前状态 | 在本机启动即退出（exit 0），非可部署完整包 |
| 主进程源码 | 已从 `app.asar` 提取，327 KB，见 `../electron-index-extracted.js` |

厂商身份是**双向确认**的：代码里有 `trace.huidu.cn`、`cn.huidu.device.api.exe`、`huidu-auth.oss-cn-shenzhen.aliyuncs.com`、WebSocket 子协议 `huidu-custom-protocol`、注册表 `Huidu/LCDPlayer/Trace/installation-id/v1`；设备型号白名单 `HD-972S/40S/40M/3288S/3566S/3568S/3568V/3399F` 与官网 LCD Android Board 产品页逐项吻合，官网下载列表也明确列有 LCDPlayer。

### 1.2 业务链路（实测还原）

```
安卓终端(黑盒) ──UDP 9527──> PC 控制软件 ──MQTT 10010──> 安卓终端
                                  │
                                  ├──HTTP 10011 / WebSocket 10012 / nginx 10013
                                  ├──SQLite（13 张表）
                                  └──ffmpeg 转码 / LibreOffice 文档转换
```

**接入过程（不是设备找软件，是软件找设备）：**

1. PC 每 **2 秒**向 `255.255.255.255:9527` 广播 `ProbeDevice`（命令 `0x01`）
   - 本机 socket 绑定在各网卡的 **9001** 端口，多网卡各起一个 `udp4` socket
2. 设备回 `0x02`，报 **SN**（15/32 字节两种格式）与型号
3. PC 用型号白名单过滤：`M10/M20/M21/M30/40S/40M/972S/3288S/3566S/3568S/3399F/133T/133M/3568V/M8D/352C/811V/3288SC/52...`
4. 发 `GetServerInfo`（`0xCD01`）读设备现有配置：`mode / lan.status / lan.bind / lan.uuid`
5. 未绑定 / 未锁 / UUID 不匹配 → 发 `SetServerInfo`（`0xCD03`）下发
   `http://本机IP:10013` + `本机IP:10010` + `uuid` + `bind`
6. 设备自行连接 broker，用 **SN 作为 clientId**；broker 无用户名/密码认证

---

## 2. 为什么可以迁移：关键证据

### 2.1 三种通信模式，其中两种跨平台

启动逻辑中（`electron-index-extracted.js` 约 `[318485]`）：

```js
vt.getConfig("communicationType").then(o => {
  o.type == null || o.type == "api"
    ? this.startSdkCommunicationService(i.http)  // 依赖 Windows SDK exe
    : this.startMqttCommunicationService()        // 纯 JS aedes broker
})
```

| 模式 | 实现 | 依赖 SDK | 跨平台 |
|---|---|---|---|
| `api`（默认） | `cn.huidu.device.api.exe` + 本地 HTTP 30080 | 是 | ❌ |
| `mqtt` | 纯 JS aedes broker，监听 `0.0.0.0` | 否 | ✅ |
| `udp` | `dgram udp4` 广播探测 | 否 | ✅ |

**`startUdpService()` 在构造函数中无条件启动**，与通信模式无关。设备发现能力本来就内置在 JS 里，SDK 只承担 `deviceList()` 轮询。业务层（`publishProgram` / `terminalControl` / `deviceClose`）均已做模式分支，`mqtt` 是完整功能路径，不是半成品。

### 2.2 MQTT 接入契约

- broker：aedes，监听 `0.0.0.0`，**无认证**，clientId 直接当设备 SN 用
- 下发：`aedes.publish()`，QoS=1
- 六个主题已知：

| 主题 | 用途 |
|---|---|
| `/json/lcd/message` | 业务消息 |
| `/image/lcd/screenShot` | 截屏 |
| `/zip/lcd/playStats` | 播放统计 |
| `/zip/lcd/operateLog` | 操作日志 |
| `/zip/lcd/runningLog` | 运行日志 |
| `/zip/lcd/visitorStats` | 访客统计 |

- 服务端地址由 `SetServerInfo` **下发**给设备 → 无需刷固件、无需改 APK、无需设备手填

### 2.3 安卓端为什么不是障碍

设备是 MQTT **客户端**，broker 在服务端。设备端完全封闭反而简化问题：所有协议适配都在服务端完成。代码里没有任何"等待设备提交服务器地址"的逻辑，全部是服务端 → 设备的单向配置下发。

> 边界说明：APK 不在产物中，无法 100% 排除设备本地有隐藏设置页。需向厂商确认，或真机进工程模式查看。

### 2.4 端口配置（`dist/port.ini`）

```ini
[AllPort]
mqtt=10010      http=10011
websocket=10012 nginx=10013
```

---

## 3. 方案选型

| 方案 | 描述 | 工作量 | 内存 | 推荐度 |
|---|---|---|---|---|
| **A. 去 Electron，纯 Node 服务重写** | 保留 MQTT/UDP/SQLite/媒体处理逻辑，Web UI 用轻量前端 | 3–5 人月 | 空闲 60–120 MB，峰值 <300 MB | ⭐ **推荐** |
| B. Electron 保留，加 Linux target | 改 platform 分支 + 路径，重编译原生模块 | 2–3 人月 + 依赖坑 | 峰值 330–600 MB | 过渡可用 |
| C. Windows 边车混合 | Linux 跑主体，保留一台 Windows 只跑 SDK 做"发现边车" | 约 1 周验证 | 双机成本 | 快速验证价值 |

**选择 A**：服务端场景下 Electron 只提供界面，却占 70% 内存开销；原生模块（node-sass 已停止维护、sqlite3 ABI）在 Linux 重编译是主要风险源，去掉 Electron 可一并消除。

---

## 4. 目标架构

```
┌─────────────────────────────────────────────┐
│              安卓终端（不改动）                │
│         UDP 9527  ↑↓   MQTT 10010            │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│  Linux 服务（Node 20 LTS，systemd 托管）      │
│  ┌────────────┐ ┌────────────┐ ┌──────────┐ │
│  │ UDP 发现器  │ │ MQTT broker│ │ HTTP API │ │
│  │ :9001→9527 │ │ aedes:10010│ │ :10011   │ │
│  └─────┬──────┘ └─────┬──────┘ └────┬─────┘ │
│        └────────┬─────┴──────────────┘       │
│          ┌──────▼──────┐   ┌──────────────┐  │
│          │  业务调度层  │   │ WebSocket    │  │
│          │ 节目/终端/锁 │   │ :10012       │  │
│          └──────┬──────┘   └──────────────┘  │
│  ┌─────────────▼──────────────┐              │
│  │ SQLite(13表) + 媒体处理队列  │              │
│  │ ffmpeg / LibreOffice(headless)│            │
│  └────────────────────────────┘              │
└─────────────────────────────────────────────┘
```

---

## 5. 分阶段实施计划

### Phase 0 — 真机验证（**必须先做，不通过则后续无意义**）

- [ ] 从旧机器导出 `lanUuid` / license 数据（见 6.1）
- [ ] 抓 UDP 9527 报文，比对代码里的 `ProbeDevice` 字节序列
- [ ] 把测试 broker 指向新服务，验证设备能否用 SN 直接接入
- [ ] 验证 `SetServerInfo` 下发后设备是否真的重连
- [ ] 确认厂商是否提供 Linux SDK / 协议授权（决定是否需要走抓包路线）

### Phase 1 — 协议层复现

- [ ] Node `dgram udp4` 实现 `ProbeDevice` 广播（每 2 秒）
- [ ] 实现 `0x02` 应答解析：SN（15/32 字节）、型号、IP
- [ ] 实现 `GetServerInfo` / `SetServerInfo`（`0xCD01` / `0xCD03`）
- [ ] 移植约 358 个协议枚举项（代码中 `d(类,"常量")` 形式）
- [ ] 实现 `commonSendMsg()` 通用报文拼装
- [ ] 设备白名单与 `deviceRoutes` 映射表

### Phase 2 — 核心服务

- [ ] aedes broker + 六个主题订阅
- [ ] HTTP API 五类路由（原 Express）
- [ ] WebSocket 服务 + `huidu-custom-protocol` 子协议
- [ ] 业务模块 10 类：Sync / PlayTask / Task / Set / Get / Command 等
- [ ] `publishProgram` / `terminalControl` / `deviceClose` 的 mqtt 分支

### Phase 3 — 数据迁移

- [ ] SQLite 13 张表结构还原（`CREATE TABLE IF NOT EXISTS` 语句可见）
- [ ] 旧库迁移脚本 + 数据校验
- [ ] `communicationType.type` 设为 `mqtt`（**绕开 SDK 的开关**）
- [ ] `lanUuid` 硬编码沿用原值

### Phase 4 — 媒体处理

- [ ] ffmpeg 命令拼接改写（去掉 `C: & cd` 语法，改绝对路径）
- [ ] LibreOffice headless 转换（Linux 上更稳定）
- [ ] nginx 配置重写：`root` 改本机有效路径，去掉 `C:/Users/Admin/...`
- [ ] 输出目录、文件名大小写适配

### Phase 5 — Web 界面

- [ ] 选项一：复用原前端构建产物（从 asar 提取，静态托管）
- [ ] 选项二：轻量重写（如界面不复杂，收益更大）

### Phase 6 — 回归与部署

- [ ] 真机兼容性回归：M10/M20/M30/3568S/3399F 等十余型号
- [ ] 7×24 稳定性 + 内存曲线（用 `../Measure-MemUsage.ps1` 的 Linux 版 `/proc` 采样）
- [ ] systemd unit + 日志轮转 + 看门狗
- [ ] 灰度切换：新旧服务并存观察

---

## 6. 关键实现细节

### 6.1 `lanUuid` 必须继承（**最高优先级风险**）

代码中：

```js
b.lanUuid = z.getLicense()
```

`getLicense()` 用 **CPU 序列号做 HMAC-MD5**，密钥 `hd@Web-109$$%%`。设备有锁绑定逻辑，会比对 `localUuid` 与收到的 `revUuid`——uuid 变了，设备判定"被换服务器"就拒绝连接。

**迁移时必须从旧机器导出原值并在新服务中硬编码沿用**，不能重新生成。

同时依赖 CPU 序列号的还有：安装 ID、密码找回（`MachineGuid` 来自注册表 `HKLM\SOFTWARE\Microsoft\Cryptography`）。这些在 Linux 上没有对应数据源，需一并处理。

### 6.2 Windows 强耦合点清单（必须改写）

| 模式 | 命中 | 处理方式 |
|---|---|---|
| `C:/lcdplayer` 绝对路径 | 11 处 | 改相对路径或配置化 |
| PowerShell / wmic | 9 处 | 硬件指纹改 `/proc` / `dmidecode`，或直接继承原值 |
| `cn.huidu.device.api.exe` | 5 处 | 用 mqtt + udp 模式绕开 |
| `& cd` 命令链接符 | 8 处 | 改 shell 绝对路径 |
| 盘符截取 `substring(0,2)` | 3 处 | 删除 |
| `taskkill` / `nginx.exe` | 7 处 | 改 systemd / process 管理 |
| 注册表 query/add | 3 处 | 改配置文件 |
| `setAppUserModelId` | 1 处 | Windows 专有，删除 |

### 6.3 当前包为什么缺 SDK

1. **SDK 本来就不在 Electron 包里**——它是灰度独立分发的 Windows 二进制，通过硬编码路径 `C:/lcdplayer/nginx/sdk/` 外挂调用。老版本 exe 里也没有内嵌（字符串扫描 0 命中）。
2. **拷贝时漏了**——机器上有 `C:\lcdplayer\nginx`，但无 `sdk` 子目录；两份 nginx.conf 的 `root` 都指向 `C:/Users/Admin/lcdplayer/html`（不存在），说明是从用户名为 Admin 的机器整体拷来的。
3. **版本错配**——`ver.ini` 写 `ver=1.1.28.0`，exe 内部是 `1.0.0.0`，不是配套正式发行版。

**但 SDK 缺失只影响默认 `api` 模式**（见 2.1），因此不构成迁移阻断。

---

## 7. 内存与部署规划

| 方案 | 系统 | 应用 | 配套服务 | 合计 | 建议内存 |
|---|---|---|---|---|---|
| 老版本单 exe（现状） | 1.8 GB | 65–78 MB（**实测**） | nginx+ffmpeg+soffice ≈0.4 GB | ~2.1 GB | 4 GB 够 |
| 新版 Electron | 1.8 GB | 400–600 MB（推算） | 同上 | ~2.5–2.8 GB | 8 GB，4 GB 能跑但不建议 7×24 |
| **本项目（纯 Node）** | Linux 约 0.3 GB | 60–120 MB 空闲 / <300 MB 峰值 | 同上 | ~0.9 GB | **2 GB 足够** |

系统基线实测（本机 Windows 10）：`svchost` 81 进程合计 1.0 GB、`MsMpEng` 423 MB、`explorer` 233 MB、`dwm` 63 MB、`SearchIndexer` 56 MB。Linux 侧省掉 DWM、Defender、崩溃恢复等开销。

> 注意：Linux 版的内存节省的前提是核心功能已完整实现。如果为了省内存而丢失设备发现能力，不值得。

---

## 8. 风险登记册

| # | 风险 | 等级 | 缓解 |
|---|---|---|---|
| R1 | `lanUuid` 未继承导致设备拒绝连接 | **致命** | Phase 0 必须从旧机导出 |
| R2 | 厂商未提供协议授权，逆向合规性存疑 | **高** | 先书面确认；或走厂商合作 |
| R3 | 358 个协议枚举项遗漏/字节序错误 | 高 | 真机逐项回归，建协议测试夹具 |
| R4 | UDP 广播跨网段/防火墙不通 | 中高 | 评估单播/中继方案 |
| R5 | 设备型号兼容性（十余款） | 中 | 建型号矩阵，逐款验证 |
| R6 | 原有 SQLite 数据迁移丢失 | 中 | 迁移前备份 + 校验脚本 |
| R7 | 缺少 APK，无法确认设备端隐藏配置 | 中 | 向厂商确认或真机工程模式 |
| R8 | 云端授权链路（`trace.huidu.cn`）失效 | 中 | 明确是否可离线运行 |

---

## 9. 待厂商 / 真机确认（**决定项目走向**）

1. 是否有 **Linux 版设备 SDK** 或发现协议文档？
2. 协议是否**授权自研接入**？
3. 设备端是否支持**手动填写服务器 IP/域名**？（从 PC 端代码看没有此入口，但 APK 不在产物中）
4. 云端授权链路能否离线运行？
5. `cn.huidu.device.api.exe` 的 `deviceList()` 返回数据结构能否拿到样本？

---

## 10. 仓库约定

- 主分支：`master`
- 核心源码目录规划：`src/udp/`、`src/mqtt/`、`src/api/`、`src/db/`、`src/media/`、`web/`
- 协议分析产物放 `docs/`，真机抓包样本放 `captures/`（注意脱敏）
- 所有结论必须附可复核证据（代码偏移 / 抓包文件 / 实测命令输出）
- **实测值与推算值必须明确区分**，不得把架构估算当真实数据

## 11. 参考文件

| 文件 | 内容 |
|---|---|
| `docs/windows-artifacts.md` | Windows 原始文件快照（私有 Release 附件、SHA-256、解包说明与合规提示） |
| `../electron-index-extracted.js` | 从 asar 提取的 327 KB 主进程源码，所有代码偏移以此为准 |
| `../LCDPlayer-Linux迁移风险评估.html` | 源码级功能缺失风险报告 |
| `../LCDPlayer-内存测试报告.html` | 实测内存数据与部署冗余规划 |
| `../Measure-MemUsage.ps1` | Windows 内存采样脚本（已实测通过） |
| `.workbuddy/memory/2026-11-27.md` | 协议发现过程日志 |
| `.workbuddy/memory/2026-12-01.md` | 目录探查与 SDK 缺失分析日志 |
