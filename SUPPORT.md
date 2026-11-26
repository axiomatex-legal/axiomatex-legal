# AxiomaTeX Customer Support & Operations Guide

**Product:** AxiomaTeX 1.21.0 (Commercial Edition for Windows x64)  
**Publisher:** Juan Samuel A. Ordonio  
**Support Email:** `jaordonioaxiomatex@gmail.com`  
**Online Support Portal:** https://axiomatex-legal.github.io/axiomatex-legal/SUPPORT  
**Privacy Policy:** https://axiomatex-legal.github.io/axiomatex-legal/PRIVACY-POLICY

---

## 1. System Requirements

| Requirement | Specification |
| --- | --- |
| **Operating System** | Windows 10 (64-bit x64) or Windows 11 (64-bit x64) |
| **Processor** | 64-bit x86_64 (Intel or AMD, or Windows on ARM with x64 emulation) |
| **Memory (RAM)** | 4 GB minimum (8 GB or more recommended for multi-pane PDF/Beamer workflows) |
| **Disk Space** | ~650 MB installed application footprint + space for local vaults and cached TeX packages |
| **External Software** | **None required** — PDFLaTeX, BibTeX, PDF.js, dictionaries, and 23 font families are built in |
| **Internet Connection** | **Not required** for core editing, typesetting, Beamer, Render, or Figure Studio; needed only for optional extra CTAN package downloads, HTTPS font URL imports, or Mathpix OCR |

---

## 2. Installation, Updating & Storage Behavior

### Microsoft Store Edition (MSIX / APPX)
1. Open the **Microsoft Store** app on Windows 10 or Windows 11 while signed into the Microsoft account used to purchase **AxiomaTeX**.
2. Click **Install** (or **Update**). Packages are automatically signed by Microsoft Store and updates are delivered through the Store.
3. **Local Vault Storage Note (MSIX Sandbox):** Because Microsoft Store apps run inside Windows' MSIX Virtual File System (VFS), app preferences and default profile data live in your per-app MSIX `LocalCache\Roaming\Axiom Notes` folder, while any vault folder you create or open in normal user locations (such as `Documents`) is stored directly on disk.
   - **Switching from the standalone `.exe` installer to Microsoft Store?** Click **Your vaults → Open a folder** and choose your existing vault folder on disk (or restore a portable `.json` backup via **Settings & export → Import notes**).
   - **Before uninstalling the Microsoft Store edition:** Keep vaults in regular user folders (such as `Documents`) and export a portable backup via **Settings & export → Back up all notes**, because Windows clears an MSIX app's private `LocalCache` directory upon uninstall.

### Direct Windows Installer (`AxiomaTeX-Setup-1.21.0-x64.exe`)
1. Extract `AxiomaTeX-Windows-Installer-1.21.0.zip` to a local folder.
2. Close any running AxiomaTeX window.
3. Run `AxiomaTeX-Setup-1.21.0-x64.exe` under your regular Windows user account (no administrator elevation required).
4. Optional integrity check in PowerShell before installing:
   ```powershell
   Get-FileHash .\AxiomaTeX-Setup-1.21.0-x64.exe -Algorithm SHA256
   ```
   Compare the output hash against `SHA256SUMS.txt` included in the installer archive.

### Updating Existing Installations & Data Safety
- Upgrading from an earlier version within the same installation type preserves existing vaults, notes, Beamer presentations, Render projects, custom `.sty` files, imported fonts, and cached TeX packages.
- Uninstalling the standalone `.exe` installer intentionally **retains** your user data and vaults on disk.
- We strongly recommend clicking **Settings & export → Back up all notes** periodically to save a portable `.json` vault backup to an external drive or backup folder.

---

## 3. Frequently Resolved Questions

### Q1: How do packages and custom commands work across notes?
Each note, Annotation Note, and Beamer presentation keeps its own isolated **Packages** list and **Commands** (`\newcommand`, `\renewcommand`, `\newtheorem`, `\DeclareMathOperator`) preamble. Packages or macros added in one note never leak into or break other notes. To reuse a collection of macros or packages across multiple notes or Render documents in a vault, place them in a `.sty` file via **+ Style (.sty)** or **Project files** and load `\usepackage{yourstyle}` in the notes that need it.

### Q2: How do multi-file projects work in Render mode?
Switch to **Render** mode and open **Source** or **Live** view to use the collapsible, resizable **Project files** sidebar on the left (`Ctrl+\` toggles collapse):
- Create folders, `.tex` subfiles, `.sty` styles, `.bib` bibliographies, and upload figures (`figures/...` or `attachments/...`).
- Reference subfiles from your root `.tex` file using `\input{folder/section}` or `\include{folder/chapter}`.
- When you select a subfile (without `\documentclass`) in the file tree, AxiomaTeX edits that subfile while automatically compiling the parent **MAIN** root document in the PDF preview.

### Q3: A LaTeX package is missing when offline. How do I install it?
Connect to the internet and compile the note or document once. AxiomaTeX automatically downloads compatible TeX Live 2023 packages and their dependencies from the verified historical CTAN archive (verifying SHA-512 checksums locally, without downloading or running any executables) and caches them permanently for offline use. (Packages that require XeLaTeX, LuaLaTeX, or external `--shell-escape` binaries are outside PDFLaTeX's scope.)

### Q4: Windows SmartScreen shows "Windows protected your PC" on a direct `.exe` download.
Microsoft Store MSIX builds are signed directly by Microsoft Store certification with zero SmartScreen warnings. For standalone `.exe` builds downloaded directly prior to Authenticode signing, verify the SHA-256 hash against `SHA256SUMS.txt`, then click **More info → Run anyway**.

---

## 4. Contacting Customer Support

For technical support, licensing questions, or third-party open-source compliance requests, contact the publisher directly:

- **Publisher:** Juan Samuel A. Ordonio
- **Support Email:** `jaordonioaxiomatex@gmail.com`
- **Support Portal:** https://axiomatex-legal.github.io/axiomatex-legal/SUPPORT
- **Third-Party Open-Source Compliance Archive:** https://github.com/axiomatex-legal/axiomatex-legal/releases

To help us resolve technical issues quickly, please include:
1. Your AxiomaTeX version (`1.21.0`, shown under **Settings & export → About AxiomaTeX**) and edition (**Microsoft Store** or **Standalone Installer**).
2. Your Windows 10 or Windows 11 build version.
3. The workspace mode (**Note Taking**, **Beamer**, or **Render**) and, if compilation-related, the text shown under **Details** in the compiler banner (you never need to send private notes).
