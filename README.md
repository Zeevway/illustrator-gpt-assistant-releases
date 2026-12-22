# Illustrator 设计助手 · 安装包与更新

适用于 Windows 10/11 x64 和 Illustrator 2026（30.x）。

**[下载一键安装包（约 11.9 MB）](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.2/IllustratorAssistantSetup.exe)** · [安装和换机说明](INSTALL.md) · [校验值](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.2/SHA256SUMS.txt)

保存文档并退出 Illustrator，双击 EXE。安装完成后，打开「窗口 → 扩展功能 → Illustrator 设计助手」。Windows 安装程序未做 Authenticode 签名，内置扩展使用开发者自签名。

## [开发预览版 v0.1.0-dev.20261222.2](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261222.2)

修复了部分代理环境下 7 个内置样本源同时被拦截的问题。更新后进入「版式抽卡 → 样本源管理」点击「测试全部」。每个内置源都要成功读取图片并取色才会通过测试。

- **用自己的图片取样**。进入「版式抽卡 → 样本源管理」，添加本地文件夹并指定适用素材类型。勾选「包含子文件夹」即可一起读取。图片留在原处，每次取样重新扫描。
- **设置取样比例**。默认仅联网。可改为仅本地，或在「混合样本」中调节本地抽取概率。支持逐项测试和测试全部。
- **新增邮件营销海报**。共 9 种素材类型。邮件主视觉默认 4:3，产品信息和行动文案可单独编辑。

AI 抽卡默认只从本地样本提取色值、明暗和疏密等数字，不发送样本文件名、路径或图片。可以单次授权发送一张缩略图。若希望全程离线抽卡，选择「始终本地生成」和「仅本地样本」。

图片转矢量默认使用 Hugging Face 云端服务，离线模型可按需安装。

[仅下载签名扩展 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.2/IllustratorAssistant-0.1.0-dev.zxp) · [查看所有版本](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases)
