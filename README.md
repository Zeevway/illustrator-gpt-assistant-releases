# Illustrator 设计助手 · 安装包与更新

适用于 Windows 10/11 x64 和 Illustrator 2026（30.x）。

**[下载一键安装包（约 12.0 MB）](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.3/IllustratorAssistantSetup.exe)** · [安装和换机说明](INSTALL.md) · [校验值](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.3/SHA256SUMS.txt)

保存文档并退出 Illustrator，双击 EXE。安装完成后，打开「窗口 → 扩展功能 → Illustrator 设计助手」。Windows 安装程序未做 Authenticode 签名，内置扩展使用开发者自签名。

## [开发预览版 v0.1.0-dev.20261222.3](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261222.3)

- **常规改稿**支持按图层、画板、字体和填色筛选，也可以在预览里拖框。常用操作可在本地完成，例如输入「网格排列 3 列，间距 4 mm」。
- **预览和回退**支持并排、滑动与差异对比。可定位每项改动、取消勾选后更新预览，也能从最近 8 个版本继续修改。
- **包装改稿**可调整四面折叠盒的刀线、折线和标注。勾选「迁移原稿图文」后按盒面等比适配。请按印厂要求填写复核参数，检查安全距离、出血和跳过的对象，打样确认后再生产。
- **批量与副本工具**支持用 CSV 替换模板文字和色块，批量生成可编辑文件。图层整理、多画板适配、图片替换和裁切在新文档中完成。
- **草图转图标**支持用中文描述寻找 Google Material Symbols 图标。输入时先在本地匹配，按回车或点击「语义搜索」可使用已配置的文字模型。

「仅本地执行」可离线改稿。自动模式遇到未识别的要求可能调用模型。AI 分析会发送修改要求和范围内的对象信息与文字，勾选「AI 视觉理解」后还会发送预览图。图片编辑和重绘会另行发送所选图片，语义搜索会发送搜索词。模型服务可能计费。

## 版式抽卡与图片转矢量

- **用自己的图片取样**。进入「版式抽卡 → 样本源管理」，添加本地文件夹并指定适用素材类型。勾选「包含子文件夹」即可一起读取。图片留在原处，每次取样重新扫描。
- **设置取样比例**。默认仅联网。可改为仅本地，或在「混合样本」中调节本地抽取概率。支持逐项测试和测试全部。
- **新增邮件营销海报**。共 9 种素材类型。邮件主视觉默认 4:3，产品信息和行动文案可单独编辑。

AI 抽卡默认只从本地样本提取色值、明暗和疏密等数字，不发送样本文件名、路径或图片。可以单次授权发送一张缩略图。若希望全程离线抽卡，选择「始终本地生成」和「仅本地样本」。

图片转矢量默认使用 Hugging Face 云端服务，离线模型可按需安装。

[仅下载签名扩展 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.3/IllustratorAssistant-0.1.0-dev.zxp) · [查看所有版本](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases)
