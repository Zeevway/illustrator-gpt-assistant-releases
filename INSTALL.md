# Illustrator 设计助手 · 开发预览版安装说明

适用于 Windows 和 Adobe Illustrator 2026（30.x）。发布标签为 `v0.1.0-dev.20261204.1`，CEP 扩展内部版本为 `0.1.0`。

## 安装与更新

1. 保存工作并退出 Illustrator。
2. 在本版发布页的 Assets 中下载 `IllustratorAssistant-0.1.0-dev.zxp` 和 `SHA256SUMS.txt`。在下载目录打开 PowerShell，运行下面的命令，并将结果与校验文件中的值对照。

   ```powershell
   Get-FileHash .\IllustratorAssistant-0.1.0-dev.zxp -Algorithm SHA256
   ```

3. 使用支持 Adobe CEP 的 ZXP 安装工具安装签名包。升级现有版本时，选择替换旧版。
4. 重启 Illustrator，在「窗口 → 扩展功能 → Illustrator 设计助手」打开面板。顶部应显示「Illustrator 面板」。点「草图转图标」，看到「绘制」「选择」和「按草图生成矢量图标」即可确认已打开新版。检查面板时可以保持所有文档关闭。

## 将草图放入画板

1. 打开目标 Illustrator 文档，在「草图转图标」的白色画布上画几笔。抬笔后点选一个候选图标，它会在草图原处等比替换。也可以切换到 Google Material Symbols，按英文图标名或常用中文关键词搜索。
2. 要保留多个独立的手绘对象，画完一个后点「新图形」。切换到「选择」，可以拖动已有对象、拖动角上的控制点等比缩放，或删除选中的对象。点「撤销」可返回上一步。
3. 构图完成后点「插入 Illustrator」，整幅图将作为可编辑矢量组置入当前画板。

## 联网识别与 AI 生成

「联网识别」默认开启。当前图形的笔画坐标、相对时间和草图区域尺寸会发给 Google 进行识别。关闭后仍可使用本地笔画匹配和关键词搜索；Google 图标缩略图和选中的 SVG 按需联网下载。

使用图库时无需模型密钥。要按自己的草图生成图标，在「连接」中填写模型服务地址、API 密钥和支持图片输入、SVG 输出的「矢量与改稿模型」，然后点「保存配置」。返回草图页并点「按草图生成矢量图标」，目标笔迹会以 PNG 发送至配置的服务。生成后先看预览，点「应用到画布」才会替换目标图形。服务费用按所用提供商的规则计算。

## 文件校验

安装包为 **568,251 字节**，SHA-256 为 `60e5c6d72395bc9d5d677eb15bd04806d09df14c70e38680714b1211941757f5`。

本包使用未加时间戳的开发自签名证书，证书预计于 2027 年 12 月 4 日到期。[Adobe CEP 打包与安装指南](https://github.com/Adobe-CEP/Getting-Started-guides/blob/master/Package%20Distribute%20Install/readme.md)
