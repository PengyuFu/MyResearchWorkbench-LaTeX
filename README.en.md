# MyResearchWorkbench LaTeX

[简体中文](README.md) · [Licence and privacy](LICENSE) · [Notices](NOTICE) · [Release notes](RELEASE_NOTES.md)

**0.2.0 · Windows x64 · Invitation-only evaluation**

Edit the visual manuscript and LaTeX source, build a PDF, jump between the proof and source, review optional AI edits and prepare a clean manuscript, marked manuscript and response letter. The application interface is in Simplified Chinese.

## Install

1. In this repository, open **Releases → LaTeX 0.2.0 → Assets**. Download `MRW-LaTeX-0.2.0-win-x64-Setup.exe` and `SHA256SUMS.txt`. GitHub’s generated source archives contain the repository documentation only.
2. Confirm the origin and compare the SHA-256 value with the exact filename in the checksum list. The installer has no Windows code signature. Stop if the origin or checksum is uncertain and contact the distributor.
3. Back up your manuscripts. If 0.1.0 is installed, close and uninstall the standalone LaTeX edition first. Keep the full Workbench installation.
4. Open the installer, read the licence and privacy notice and choose whether to accept. Installation is per Windows user. Use the desktop or Start menu shortcut. The installer requires .NET Framework 4.5 or later on Windows x64. No separate installation of DeepSeek Harness, Node.js, Python or VS Code is needed.

Run the following in PowerShell in your download folder.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MRW-LaTeX-0.2.0-win-x64-Setup.exe | Format-List
Get-Content -LiteralPath .\SHA256SUMS.txt
```

## First session

- Select **进入写作** to edit and save locally. TeX and a model account are optional for this step.
- Select **试排示例** to compile the bundled example in a temporary directory. If no engine is detected, install [MiKTeX](https://miktex.org/howto/install-miktex) or [TeX Live](https://tug.org/texlive/windows.html), then use **重新检测**. Use **选择 bin 目录** for a custom installation. Missing packages can be installed using [MiKTeX Console](https://miktex.org/howto/miktex-console) or TeX Live Manager. Detection checks only example requirements. Templates may need more packages.
- Under **设置 → 环境检测与试排** you can repeat the check. Open a trusted project's main .tex file in its own folder. Ctrl+S saves and Ctrl+Enter builds. Success replaces the PDF with the same base name. Use BibTeX or Biber as appropriate. Review the three PDFs in Revision-Exports before submission.
- **配置 AI** opens optional model settings. Supply your own Chat Completions endpoint, model and credentials. Review edits before accepting. Queries, selected text, relative filenames and up to ten recent non-local messages can be sent to the chosen provider, including requests not recognised as local operations. Obtain permission before sending confidential content. Windows protects the saved key. Conversations, drafts and caches remain local. Uninstalling preserves user data.

## Rights and feedback

© 2026 Pengyu Fu. New proprietary portions are for invited noncommercial evaluation. Commercial use requires prior written permission. Third-party terms and prior grants remain in effect. See [scope](LICENSE-SCOPE.md). Third-party notices and matching upstream materials are attached to the same release. Contact [Pengyu Fu](mailto:fpy19941225@163.com) with the app, Windows and TeX versions and minimal sanitised reproduction steps. Do not send credentials, private paths, manuscripts or reviews.
