# Windows 原始文件快照

> 本仓库为**私有仓库**。以下内容涉及第三方商业软件，仅限本项目内部迁移研究使用，**不得对外分发**。

## 附件位置

[GitHub Release: windows-artifacts-v1](https://github.com/z-dm826/huiduforklinux/releases/tag/windows-artifacts-v1)

| 项 | 值 |
|---|---|
| 文件名 | `windows-artifacts.tar.gz` |
| 大小 | 667,630,246 字节（636.7 MiB） |
| SHA-256 | `19ce41ff93c2e1b1d12fa5e336c7b85d3ba365a4223d110346ed41790d577080` |
| GitHub 摘要 | `sha256:19ce41ff...` （与本地计算一致，已校验） |
| 格式 | tar + gzip |

选择 Release 附件而非 git 跟踪的原因：GitHub 对普通 git 仓库**单文件硬限 100 MiB**，而 `app.asar`(296.7 MB)、`LCDPlayer.exe`(142.1 MB)、`LCDPlayer_V1.1.29.0.exe`(364.2 MB) 均超限。Release 附件不进 git 历史，克隆仓库不会被拖慢。

## 包内内容

```
LCDPlayer/                          # 完整目录，4926 文件 / 763.5 MB
  dist/                             # Electron 应用，主 exe 142.1 MB
    resources/app.asar              # 296.7 MB，已提取主进程源码
    port.ini                        # mqtt 10010 / http 10011 / ws 10012 / nginx 10013
    ver.ini                         # ver=1.1.28.0（与 exe 1.0.0.0 不符）
    debug.log                       # 启动失败日志
  ffmpeg/bin/                       # ffmpeg.exe 75.5 MB / ffprobe.exe 75.4 MB
  libreOffice/                      # 仅 help 与许可证，缺 program\soffice.exe
  nginx/                            # nginx.exe + conf（root 指向不存在的 C:/Users/Admin/...）
  vcredist_x64.exe / x86.exe
LCDPlayer_V1.1.29.0.exe             # 老版本单文件，364.2 MB，可正常启动（实测基线）
```

## 下载与解包

```bash
# 需 GitHub token（私有仓库）
TOKEN=<your_token>
curl -L -H "Authorization: Bearer $TOKEN" \
  -o windows-artifacts.tar.gz \
  https://github.com/z-dm826/huiduforklinux/releases/download/windows-artifacts-v1/windows-artifacts.tar.gz

# 校验
sha256sum windows-artifacts.tar.gz
# 期望: 19ce41ff93c2e1b1d12fa5e336c7b85d3ba365a4223d110346ed41790d577080

# 解包（Git Bash / Linux）
tar -xzf windows-artifacts.tar.gz
```

## 用途说明

- `LCDPlayer/dist/resources/app.asar` → 迁移规划的主要证据来源，主进程源码已提取至仓库上级目录 `electron-index-extracted.js`
- `LCDPlayer_V1.1.29.0.exe` → 唯一能在本机正常启动的版本，内存实测基线 WS 65–78 MB
- `LCDPlayer/nginx` + `ffmpeg/bin` → 配套服务，Linux 上均有原生版本可替换
- 缺失项：`nginx/sdk/cn.huidu.device.api.exe` 全盘不存在；但 `mqtt` + `udp` 模式可绕开

## 法律与合规提示

包内二进制版权归**深圳市灰度科技股份有限公司**所有。本快照仅用于内部技术迁移评估，不构成任何授权。对外传播、再分发或商业使用需自行取得厂商书面许可。
