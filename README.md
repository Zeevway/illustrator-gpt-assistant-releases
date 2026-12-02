# Illustrator 助手 · 安装包与更新

适用于 Windows 上的 Adobe Illustrator 2026（30.x）。安装签名 ZXP 后，从「窗口 → 扩展功能 → Illustrator 设计助手」打开面板。

## 当前开发预览版 v0.1.0-dev.20261202.1

[下载已签名 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261202.1/IllustratorAssistant-0.1.0-dev.zxp) · [版本说明](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261202.1) · [SHA-256 校验值](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261202.1/SHA256SUMS.txt) · [安装说明](INSTALL.md)

本版新增「版式抽卡」。选择文字海报或图片海报，设好画幅，就可以保留自己的文案连续尝试新构图。本地抽卡无需 API，也没有次数配额。在「连接」保存文字模型配置后，选择「自动（优先模型）」即可使用「AI 抽一张」，每抽最多调用一次模型。

图片可批量添加、替换、裁切或转成主题双色调。文字可以按段调整字体、字号和前景色。生成到 Illustrator 后，默认把文字和底图分为两层，关闭「底图」即可单独编辑文字。支持下载 PNG、SVG，以及通过 Illustrator 保存可编辑 PDF。

537 项自动测试和 16 项浏览器检查通过。固定文案与配色连续抽取 120 次，得到 120 种文字布局。在 Illustrator 30.0 中重开 PDF、SVG 后，实测可编辑文字、嵌入的图片和图层均保留。模型分支使用受控响应验证。

其他版本可在 [GitHub Releases](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases) 下载。
