# huidu-new — LCDPlayer distribution

LCDPlayer（magic-control 1.0.0，灰度/汇度设备控制软件）的 Windows 发行包完整归档，以及它的 Linux 迁移资料。本仓是该项目唯一的仓库：发行包、规划、协议与可行性结论都在这里。

当前版本：1.1.29.0（`dist/ver.ini`）。

## 发行包内容

| 目录/文件 | 内容 |
|---|---|
| `dist/` | LCDPlayer 本体：Electron 打包产物（`LCDPlayer.exe` + `resources/app.asar`，两者走 Git LFS） |
| `ffmpeg/` | FFmpeg Windows 静态构建（视频转码/截图） |
| `libreOffice/` | LibreOffice 完整目录（Office 文档转 PDF） |
| `nginx/` | Nginx Windows 版（本地静态文件服务，:10013） |
| `sdk/` | 灰度设备 API：`cn.huidu.device.api.exe`（Go 写的常驻 HTTP 服务，127.0.0.1:30080）+ `config/` |
| `LCDplayer操作说明_V1.1.pdf` | 操作说明 |
| `vcredist_x64.exe` / `vcredist_x86.exe` | VC++ 运行库 |
| `Uninstall LCDPlayer.exe` | 卸载程序 |

端口（`dist/port.ini`）：mqtt 10010 / http 10011 / websocket 10012 / nginx 10013。

## Linux 迁移资料（docs/）

- `docs/migration-plan.md` — Windows → Linux 迁移规划（原 `huiduforklinux` 仓的 README，2026-12-04 并入本仓）
- `docs/windows-artifacts.md` — 旧 Windows 快照包的清单文档（同上并入）
- `docs/linux-feasibility-report-2026-12-04.md` — 本仓发行包的 Linux 部署可行性实查报告

## 可行性结论（2026-12-04 实查）

**能 Linux 部署，没有架构级卡点。** 本仓 app.asar 与旧快照包逐字节一致（SHA-256 相同、13,127 个文件 0 差异），此前提取的协议规格（UDP 发现 / MQTT / HTTP / WebSocket / SQLite / lanUuid）继续适用。已知卡点详见实查报告，其中：sdk exe 可由主程序的 MQTT 直连模式绕开；pdf-poppler 需改直调系统 poppler-utils；sqlite3 需 Linux 版 prebuild。

## 历史

- 2026-12-04：本仓建立，导入重新安装、重新打包的发行包（比旧快照多了 `sdk/` 目录）。
- 2026-12-04：旧规划仓 `huiduforklinux` 的两份文档并入本仓 `docs/`，旧仓随后删除；其 Release 的旧快照 tar（windows-artifacts.tar.gz）因核心文件与本仓逐字节一致、且内容已被本仓发行包覆盖，未搬运。
