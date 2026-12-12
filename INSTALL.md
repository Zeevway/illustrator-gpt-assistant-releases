# Illustrator 设计助手 · 安装与更新

适用于 Windows 10/11 x64 和 Adobe Illustrator 2026（30.x）。当前开发预览版为 [v0.1.0-dev.20261212.1](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/tag/v0.1.0-dev.20261212.1)，扩展内部版本为 `0.1.0`。

## 新电脑只需下载一个文件

1. [下载 IllustratorAssistantSetup.exe](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261212.1/IllustratorAssistantSetup.exe)，约 12 MB。请核对下方的 SHA-256。Windows 安装程序尚未做 Authenticode 签名，系统可能提示发布者未知。
2. 保存工作并退出 Illustrator。若正在运行上一版独立服务，请先在原服务目录双击 `Stop-Unlimited-SVG.cmd`。使用平时打开 Illustrator 的 Windows 账户，双击 EXE，等待出现「安装完成」。
3. 打开 Illustrator，进入「窗口 → 扩展功能 → Illustrator 设计助手」。在「连接 → Unlimited-SVG · 矢量化服务」选择本地模型，点「检查服务」。
4. 打开「改稿 → 图片转矢量」，选一张 PNG 或 JPG，点击「开始矢量化」。检查原图、叠加和矢量预览，再保存 SVG 或导入画板。

首次安装建议在系统盘预留 12 GB。安装程序内置专用 Python，无需另装 Python、Node.js 或 CUDA 工具包。首次联网下载约 2.77 GB 的社区量化模型及推理组件，CPU 模式合计约 2.81 GB，NVIDIA CUDA 模式约 4.10 GB。硬件不适用或显卡自检失败时会尝试 CPU。

安装程序从 `files.pythonhosted.org` 获取推理组件，先尝试 `hf-mirror.com`，失败后尝试 `huggingface.co` 获取模型。下载后校验文件大小和 SHA-256。使用的是[百度 Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 的[社区量化版本](https://huggingface.co/languel/Unlimited-SVG-WebGPU/tree/9382b3199d1c5a0c33dd3696050b8397c43312f0)。

## 长图转换与本地颜色描摹

本地模型会显示当前设备和已生成的标记数。细节较多的图片需要更长时间。在默认一键部署下，服务持续报告正在处理时，面板会继续等待。显存不足时，模型会尝试从已生成的位置切换到 CPU 继续。

在「改稿 → 图片转矢量」选好图片后，点「使用本地颜色描摹」可直接生成可编辑的色块路径。模型推理期间也可点「停止模型并用本地颜色描摹」。当前图片随即切换到描摹，批量中已完成的图片会保留。渐变和小字可能会被简化，建议检查叠加预览后再导入。

## 已安装、换机与修复

- 默认本地模式会在打开面板时启动服务，无需 API 密钥，可离线转换。服务只监听本机 `127.0.0.1:18191`。本机其他应用也能访问该端口。关闭面板后服务可以继续运行，不注册开机自启。
- 保留原有自定义服务时，请确认目标地址。选择云端矢量化服务会将所选图片发给该服务，可能产生费用。换电脑后请重新填写需要使用的云端密钥。
- 下载中断后点「重试」或重新运行 EXE。若组件损坏，在「连接」里点「修复本地服务」。若安装器提示端口占用，请先正常退出使用该端口的程序。
- 安装窗口可点「查看日志」。服务和日志位于 `%LOCALAPPDATA%\IllustratorDesignAssistant\UnlimitedSVG`，升级时旧面板备份位于 `%APPDATA%\Adobe\CEP\IllustratorAssistant-Backup`。
- 只想单独升级面板时，可使用 CEP 安装工具安装[签名 ZXP](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261212.1/IllustratorAssistant-0.1.0-dev.zxp)。ZXP 只含扩展，首次部署或更新本地模型运行时请选择 EXE。已用 EXE 安装无需重复安装 ZXP。

## 包装刀版与矢量图

需要调整四面折叠纸盒的实际尺寸时，请使用「改稿 → 常规改稿」。例如输入 `81mm改69mm、39mm改35mm、70mm改63mm`，核对识别到的折线、刀线、标注和成品尺寸。先在副本上检查，生产前按印厂要求复核。图片矢量化适合图案和图标，可能改变文字和细节。

## 将草图放入画板

1. 打开目标 Illustrator 文档，在「草图转图标」的白色画布上画几笔。抬笔后点选一个候选图标，它会在草图原处等比替换。也可以切换到 Google Material Symbols，按英文图标名或常用中文关键词搜索。
2. 要保留多个独立的手绘对象，画完一个后点「新图形」。切换到「选择」，可以拖动已有对象、拖动角上的控制点等比缩放，或删除选中的对象。点「撤销」可返回上一步。
3. 构图完成后点「插入 Illustrator」，整幅图将作为可编辑矢量组置入当前画板。

## 联网识别与 AI 生成

「联网识别」默认开启。当前图形的笔画坐标、相对时间和草图区域尺寸会发给 Google 进行识别。关闭后仍可使用本地笔画匹配和关键词搜索；Google 图标缩略图和选中的 SVG 按需联网下载。

使用图库时无需模型密钥。要按自己的草图生成图标，在「连接」中填写模型服务地址、API 密钥和支持图片输入、SVG 输出的「矢量与改稿模型」，然后点「保存配置」。返回草图页并点「按草图生成矢量图标」，目标笔迹会以 PNG 发送至配置的服务。生成后先看预览，点「应用到画布」才会替换目标图形。服务费用按所用提供商的规则计算。

## 文件校验

在下载目录打开 PowerShell，运行以下命令，将结果与本页及 [SHA256SUMS.txt](https://github.com/Zeevway/illustrator-gpt-assistant-releases/releases/download/v0.1.0-dev.20261212.1/SHA256SUMS.txt) 对照。若不一致，请勿运行。

```powershell
Get-FileHash .\IllustratorAssistantSetup.exe -Algorithm SHA256
```

EXE 为 11,887,616 字节，SHA-256 为 `7c3986ba84da44b30433bb8637d59f68946adfa2d8b82c7c723647a0ec92353e`。

内置 ZXP 使用未加时间戳的开发自签名证书，预计于 2027 年 12 月 12 日到期。
