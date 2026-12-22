# Illustrator 设计助手安装说明

[开发预览版 v0.1.0-dev.20261222.1](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261222.1) 适用于 Windows 10/11 x64 和 Illustrator 2026（30.x）。

## 安装或更新

1. 下载 [IllustratorAssistantSetup.exe](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.1/IllustratorAssistantSetup.exe)，约 11.9 MB。请先核对下方校验值。Windows 安装程序未做 Authenticode 签名，系统可能提示发布者未知。
2. 保存文档并退出 Illustrator。在日常使用 Illustrator 的 Windows 账户中双击 EXE，等待安装完成。更新时安装程序会备份旧面板。
3. 重新打开 Illustrator，进入「窗口 → 扩展功能 → Illustrator 设计助手」。已安装 EXE 的用户无需再装 ZXP。

## 使用本地样本

在「版式抽卡 → 样本源管理」点「添加文件夹」，选择本机文件夹，勾选适用素材类型，按需勾选「包含子文件夹」。保存后测试该源，查看可用图片数。

支持 PNG、JPEG 和 WebP。单张限 16 MB、约 1,678 万像素，需有两种可辨颜色。每个文件夹最多扫描 2,000 张。插件直接读取原文件，每次取样重新扫描。移动文件夹或换电脑后请重新选择路径，模型服务密钥也需在新电脑上重新填写。

- **仅联网样本**为默认设置。可添加公开 HTTPS 地址，单独测试或测试全部。
- **仅本地样本**只从匹配当前素材类型的文件夹取样。AI 抽卡仍会请求配置的模型服务。
- **混合样本**可设置本地抽取概率。两类来源都占一定比例时，如选中的来源不可用，会尝试另一类来源。
- **离线抽卡**请选择「始终本地生成」。如需抽取文件夹配色，选择「仅本地样本」或把混合取样设为本地 100%，同时取消勾选「抽卡时保留配色和字体」。

AI 抽卡默认只将本地样本的色值和明暗、疏密等数字用于模型参考，样本文件名和路径留在本机。勾选「允许下次 AI 抽卡发送一张本地缩略图」后，如果下次抽到本地图片，会将一张最长边不超过 512 像素的缩略图发给当前文字模型。请确认该模型支持图片输入，并检查样本中有无敏感内容。换色和测试均不发送本地图片。

## 图片转矢量

默认连接 Hugging Face。点击「开始矢量化」会把所选图片发给云端，繁忙时可能排队。需要离线转换时，在「连接」切换到本地模型，点「修复本地服务」。首次配置离线模型需要联网，建议预留 12 GB 磁盘空间。

选择安装本地模型时，安装程序从 `files.pythonhosted.org` 获取推理组件，先尝试 `hf-mirror.com`，失败后尝试 `huggingface.co` 获取模型。下载后校验文件大小和 SHA-256。使用的是[百度 Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 的[社区量化版本](https://huggingface.co/languel/Unlimited-SVG-WebGPU/tree/9382b3199d1c5a0c33dd3696050b8397c43312f0)。

## 长图转换与本地颜色描摹

本地模型会显示当前设备和已生成的标记数。细节较多的图片需要更长时间。在默认一键部署下，服务持续报告正在处理时，面板会继续等待。显存不足时，模型会尝试从已生成的位置切换到 CPU 继续。

在「改稿 → 图片转矢量」选好图片后，点「使用本地颜色描摹」可直接生成可编辑的色块路径。模型推理期间也可点「停止模型并用本地颜色描摹」。当前图片随即切换到描摹，批量中已完成的图片会保留。渐变和小字可能会被简化，建议检查叠加预览后再导入。

## 已安装、换机与修复

- 配置本地模式后，可在面板中启动服务，无需 API 密钥，可离线转换。服务只监听本机 `127.0.0.1:18191`。本机其他应用也能访问该端口。关闭面板后服务可以继续运行，不注册开机自启。
- 保留原有自定义服务时，请确认目标地址。选择云端矢量化服务会将所选图片发给该服务，可能产生费用。换电脑后请重新填写需要使用的云端密钥。
- 下载中断后点「重试」或重新运行 EXE。若组件损坏，在「连接」里点「修复本地服务」。若安装器提示端口占用，请先正常退出使用该端口的程序。
- 安装窗口可点「查看日志」。服务和日志位于 `%LOCALAPPDATA%\IllustratorDesignAssistant\UnlimitedSVG`，升级时旧面板备份位于 `%APPDATA%\Adobe\CEP\IllustratorAssistant-Backup`。
- 只想单独升级面板时，可使用 CEP 安装工具安装[签名 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.1/IllustratorAssistant-0.1.0-dev.zxp)。ZXP 只含扩展，首次部署或更新本地模型运行时请选择 EXE。已用 EXE 安装无需重复安装 ZXP。

## 包装刀版与矢量图

需要调整四面折叠纸盒的实际尺寸时，请使用「改稿 → 常规改稿」。例如输入 `81mm改69mm、39mm改35mm、70mm改63mm`，核对识别到的折线、刀线、标注和成品尺寸。先在副本上检查，生产前按印厂要求复核。图片矢量化适合图案和图标，可能改变文字和细节。

## 将草图放入画板

1. 打开目标 Illustrator 文档，在「草图转图标」的白色画布上画几笔。抬笔后点选一个候选图标，它会在草图原处等比替换。也可以切换到 Google Material Symbols，按英文图标名或常用中文关键词搜索。
2. 要保留多个独立的手绘对象，画完一个后点「新图形」。切换到「选择」，可以拖动已有对象、拖动角上的控制点等比缩放，或删除选中的对象。点「撤销」可返回上一步。
3. 构图完成后点「插入 Illustrator」，整幅图将作为可编辑矢量组置入当前画板。

## 联网识别与 AI 生成

「联网识别」默认开启。当前图形的笔画坐标、相对时间和草图区域尺寸会发给 Google 进行识别。关闭后仍可使用本地笔画匹配和关键词搜索。Google 图标缩略图和选中的 SVG 按需联网下载。

使用图库时无需模型密钥。要按自己的草图生成图标，在「连接」中填写模型服务地址、API 密钥和支持图片输入、SVG 输出的「矢量与改稿模型」，然后点「保存配置」。返回草图页并点「按草图生成矢量图标」，目标笔迹会以 PNG 发送至配置的服务。生成后先看预览，点「应用到画布」才会替换目标图形。服务费用按所用提供商的规则计算。

## 文件校验

在下载目录打开 PowerShell，运行 `Get-FileHash .\IllustratorAssistantSetup.exe -Algorithm SHA256`。请与下表或 [SHA256SUMS.txt](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.1/SHA256SUMS.txt) 核对。如不一致，请勿运行。

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| IllustratorAssistantSetup.exe | 11,913,216 | `75d6e85dd046e6ab6f6b68188ca12dc5b9004fd4ca43081a9f45cad19ed3e6e5` |
| IllustratorAssistant-0.1.0-dev.zxp | 649,329 | `6f4c93df6abbdd7350ee22a3a2c5ecf9dbface27490be4f20250d99ef2ebf4a4` |

[签名扩展 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261222.1/IllustratorAssistant-0.1.0-dev.zxp) 仅含面板，使用开发者自签名证书。
