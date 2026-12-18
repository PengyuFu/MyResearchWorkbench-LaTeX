# MyResearchWorkbench LaTeX

[English](README.en.md) · [使用许可与隐私](LICENSE) · [第三方声明](NOTICE) · [版本说明](RELEASE_NOTES.md)

**0.2.0 · Windows x64 · 邀请试用**

在同一窗口编辑可视稿和 LaTeX 源码，编译 PDF 并双向定位。可以对选中文本提问，逐项采纳修改，或在返修时核对变更、登记回复并导出清样、标记稿和回复信。

## 下载与安装

1. 从本仓库右侧 **Releases** 打开 **LaTeX 0.2.0**。在 **Assets** 下载 `MRW-LaTeX-0.2.0-win-x64-Setup.exe` 和 `SHA256SUMS.txt`。GitHub 自动生成的 Source code 归档只包含仓库文件，不能用于安装。
2. 核对安装器文件名和 SHA-256。安装器未做 Windows 代码签名。请只从许可方指定的渠道取得，无法确认来源或校验不一致时请停止安装，联系发布者。
3. 关闭旧版 LaTeX 试用程序。如已安装 0.1.0，先备份稿件，在 Windows“已安装的应用”中卸载该独立版。请勿卸载完整版。
4. 双击安装器，阅读使用许可和隐私说明。接受后按当前用户安装，从桌面或开始菜单打开。需要可运行 Windows 桌面应用及 .NET Framework 4.5 或更高版本的 64 位 Windows 环境。无需安装 DeepSeek Harness、VS Code、Node.js 或 Python。

在下载目录中用 PowerShell 核对 SHA-256。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MRW-LaTeX-0.2.0-win-x64-Setup.exe | Format-List
Get-Content -LiteralPath .\SHA256SUMS.txt
```

## 第一次写作

| 目标 | 操作 |
| --- | --- |
| 直接编辑和保存 | 选择“进入写作”。无需 API Key 或 TeX。 |
| 验证 PDF | 先“试排示例”。该操作在临时目录进行，不会改写当前论文。 |
| 尚未安装 TeX | 点击引导中的 [MiKTeX](https://miktex.org/howto/install-miktex) 或 [TeX Live](https://tug.org/texlive/windows.html)，按官方说明安装其中一个，返回点“重新检测”。也可指定含编译器的 bin 目录。 |
| 提示缺包 | 检查工程内的文件，在 [MiKTeX Console](https://miktex.org/howto/miktex-console) 或 TeX Live Manager 中补齐缺少的宏包。首次预查只覆盖示例文档类和宏包，自己的模板可能另有要求。 |
| 打开论文 | 只打开可信工程的主 .tex 文件，每篇论文用单独文件夹保存。备份后再试用。Ctrl+S 保存，Ctrl+Enter 编译。成功后同名 PDF 将被更新。 |
| 使用 AI | 在“设置”中填写自己的 Chat Completions 接口、模型名和密钥。选中正文后发送请求，审核再采纳。未配置时可用本地写作和固定指令。 |

界面为简体中文。打开“设置 → 环境检测与试排”可随时重查。中文论文建议使用 XeLaTeX 及相应中文宏包和字体。参考文献请按工程使用 BibTeX 或 Biber。返修导出的三份 PDF 位于工程的 Revision-Exports 文件夹，提交前逐项核对。更多说明见程序内“帮助”。

## 数据、许可与反馈

AI 可选。使用时，问题、选区、工程相对文件名和至多十条近期非本地指令消息等将发往所选服务商。未识别为本地操作的请求也可能发出。请先确认有权限分享稿件和审稿材料。密钥由 Windows 本地加密保存。会话、草稿和缓存保存在本机，卸载保留用户数据。

© 2026 Pengyu Fu。新增专有部分限获邀用户非商业试用。商业利用须事先获得书面授权。第三方组件及既有合法授权独立有效，详见[授权范围](LICENSE-SCOPE.md)。同一发行页提供第三方原文和对应上游材料。试用反馈请说明版本、Windows 版本、TeX 发行版、最小复现步骤和已脱敏的报错。请勿附上密钥、私有路径、真实稿件或审稿内容。联系 [Pengyu Fu](mailto:fpy19941225@163.com)。
