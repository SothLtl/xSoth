# xSoth

Windows x64 桌面开发工作台。按项目和环境集中管理接口调试、数据库查询、SSH 终端、Docker 容器、日志与部署任务。

[轻量安装包](https://github.com/SothLtl/xSoth/releases/latest/download/xSoth-Setup-x64.exe) · [完整离线包](https://github.com/SothLtl/xSoth/releases/latest/download/xSoth-Offline-x64.exe) · [版本记录和文件校验值](https://github.com/SothLtl/xSoth/releases)

## [1.1.0 修订版](https://github.com/SothLtl/xSoth/releases/tag/v1.1.0)

已安装 1.0.0 的用户请重新检查更新，获取新的轻量安装包。已安装初版 1.1.0 的用户请下载轻量包，退出 xSoth 后手动覆盖安装一次。同版本不会触发自动升级。

- GitHub 更新使用轻量安装包。修订版支持自动测速、跟随系统、手动代理和直连，可选择 4、8 或 16 路并发，显示下载速度和预计剩余时间，支持暂停和断点续传。
- 在「开发工具 → 图表绘制」中绘制流程图、思维导图和架构图，支持打开和保存 draw.io 文件。
- 配置 AI 助手后，可以用自然语言生成图纸，继续在当前页修改，保留手动调整的节点位置和样式。
- 在「关于 xSoth」和「软件更新」中直接访问 GitHub 和下载安装包。
- 移除测试版网络抓包模块。原先将该模块设为启动页的用户，升级后会进入项目概览。

## 首次安装

1. Windows x64 已安装 WebView2 时使用 `xSoth-Setup-x64.exe`。未安装或不确定时使用含运行时的 `xSoth-Offline-x64.exe`。
2. 保存工作、退出旧版，运行安装程序。使用同一个 Windows 账户安装时会保留原工作区。
3. 打开 xSoth，在「偏好设置 → 软件更新」中检查 GitHub 更新，可按需开启启动时检查。

## 后续更新

发现新版后，点击「一键更新并重启」。程序会验证更新清单签名、安装包大小和 SHA-256，安装成功后重新打开。若有未保存的工作或正在执行的任务，请先处理，再继续安装。

离线更新时，下载同一版本的 `xSoth-Setup-x64.json` 和 `xSoth-Setup-x64.exe`，放在同一目录。在软件更新中选择本地清单，校验后手动运行安装程序。

此仓库用于分发安装包和更新说明。GitHub 自动提供的 Source code 压缩包仅包含本仓库的发布资料。
