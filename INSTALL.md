# Illustrator 助手 · 开发预览版安装说明

适用 Windows 和 Adobe Illustrator 2026（30.x）。本次发布标签为 `v0.1.0-dev.20261202.1`，CEP 扩展内部版本为 `0.1.0`。

## 安装与更新

1. 保存文档并退出 Illustrator。升级前可备份现有插件目录。
2. 在版本页的 Assets 中下载 `IllustratorAssistant-0.1.0-dev.zxp` 和 `SHA256SUMS.txt`。安装工具使用 ZXP 文件。 [本版下载页](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261202.1)
3. 在下载目录打开 PowerShell，运行 `Get-FileHash .\IllustratorAssistant-0.1.0-dev.zxp -Algorithm SHA256`，与本文末尾的 SHA-256 对照。
4. 使用支持 Adobe CEP 的 ZXP 安装工具安装签名包。用户级安装的常见位置为 `%APPDATA%\Adobe\CEP\extensions\com.local.illustrator.designassistant`。安装成功后，`CSXS\manifest.xml`、`index.html` 和 `META-INF\signatures.xml` 应直接位于扩展目录下。
5. 重启 Illustrator，打开「窗口 → 扩展功能 → Illustrator 设计助手」。点击「版式抽卡」，选择海报类型和画幅，再点「再抽一张」。

## 抽卡与模型连接

- 在「构图来源」选择「始终本地生成」可持续抽卡，无需配置 API。
- 要让模型生成构图，在「连接」填写服务地址、API 密钥和可用的文字模型，然后点「保存配置」。仅填域名时，插件默认使用 `/v1`。如服务商使用自定义基础路径，请完整填写。连接测试会查询模型列表。
- 返回「版式抽卡」，选择「自动（优先模型）」，点「AI 抽一张」。每次最多发起一次构图请求，发送文案、画幅和近期构图的位置数据。抽卡使用的照片在本机处理。额度、频率和费用由服务商决定。调用失败会保留当前海报，可以切换到本地继续抽。
- 「生成到 Illustrator」默认输出「文字」和「底图」两层。「导出图层」也可切换为三层，将配图与背景分开。SVG 和 PDF 支持继续编辑，PNG 适合直接交付。

## 保存密钥

点击「保存配置」后，密钥由当前 Windows 账户通过 DPAPI 加密，保存在插件安装目录之外。重新打开面板时，插件会恢复与服务地址匹配的凭据。要删除记录，点击「清除密钥」。

## 文件核对

安装包大小为 136,125 字节。SHA-256 为 `7f9c67306aabbf634830735b035a5a4e4ed832132267006ad3f2f72136e1588f`。

本包使用开发自签名证书，签名未加时间戳，证书预计于 2027 年 12 月 2 日到期。签名校验失败时，请重新下载，并核对文件散列。[Adobe CEP 打包与安装指南](https://github.com/Adobe-CEP/Getting-Started-guides/blob/master/Package%20Distribute%20Install/readme.md)
