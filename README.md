# xSoth

Windows x64 桌面开发工作台。按项目和环境集中管理接口调试、数据库查询、SSH 终端、Docker 容器、日志与部署任务。

[下载 Windows x64 安装包](https://github.com/SothLtl/xSoth/releases/latest/download/xSoth-Setup-x64.exe) · [查看版本记录和文件校验值](https://github.com/SothLtl/xSoth/releases)

## [1.1.0 版本更新](https://github.com/SothLtl/xSoth/releases/tag/v1.1.0)

- 在「开发工具 → 图表绘制」中绘制流程图、思维导图和架构图，支持打开和保存 draw.io 文件。
- 配置 AI 助手后，可以用自然语言生成图纸，继续在当前页修改，保留手动调整的节点位置和样式。
- 在「关于 xSoth」和「软件更新」中直接访问 GitHub 和下载安装包。
- 移除测试版网络抓包模块。原先将该模块设为启动页的用户，升级后会进入项目概览。

## 首次安装

1. 下载 `xSoth-Setup-x64.exe`。安装包已包含 WebView2 运行时。
2. 保存工作、退出旧版，运行安装程序。使用同一个 Windows 账户安装时会保留原工作区。
3. 打开 xSoth，在「偏好设置 → 软件更新」中检查 GitHub 更新，可按需开启启动时检查。

## 后续更新

发现新版后，点击「一键更新并重启」。程序会验证更新清单签名、安装包大小和 SHA-256，安装成功后重新打开。若有未保存的工作或正在执行的任务，请先处理，再继续安装。

离线更新时，下载同一版本的 `xSoth-Setup-x64.json` 和 `xSoth-Setup-x64.exe`，放在同一目录。在软件更新中选择本地清单，校验后手动运行安装程序。

此仓库用于分发安装包和更新说明。GitHub 自动提供的 Source code 压缩包仅包含本仓库的发布资料。
