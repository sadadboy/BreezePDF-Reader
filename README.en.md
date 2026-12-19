# BreezePDF Reader

[한국어](README.md) | [English](README.en.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

**A light, fast PDF viewer for Windows — ~6MB, first page in ~0.1s, native for Windows 10/11**

> **Independent desktop app — not affiliated with the web service breezepdf.com or the same-name app on Google Play · no ads, no sign-in, no file uploads · 100% local · no subscription**

**[Get it from Microsoft Store](https://apps.microsoft.com/detail/9P5SMP3GXJ5D)** · **[Download free portable v1.3.0](https://github.com/sadadboy/BreezePDF-Reader/releases/tag/v1.3.0)**

## Why BreezePDF

- **Small and fast**: a ~6MB executable whose first page opens in about 0.1 seconds on the developer's PC, with smooth scrolling. No runtime to install.
- **No ads, no sign-in, no uploads — 100% local**: works without an internet connection, and documents you open and text you select never leave your PC. No account, no telemetry.
- **From reading to getting work done, in one app**: save PDF as Markdown (.md) and use Smart copy for AI for free; add offline OCR, annotations and page editing with optional Pro packs. Pro features load only when you need them, so the app stays light.
- **Free, no subscription**: every reading feature is free with no limits in both the free portable build and the Microsoft Store version. Pro packs are optional one-time purchases from the Microsoft Store (not a subscription).

![BreezePDF Reader main window — Modern Light theme](screenshots/screenshot-en.png)

## How is it different from SumatraPDF?

SumatraPDF is a light, fast viewer for many document formats. BreezePDF Reader focuses on PDF: fast reading plus annotations, OCR and Markdown export in one app.

| | SumatraPDF | BreezePDF Reader |
| --- | --- | --- |
| Made for | A light, fast viewer for many formats (PDF, EPUB, MOBI, CHM, DjVu, comics and more) | A PDF-focused native Windows 10/11 viewer · modern Windows 11-style UI · 4 UI languages |
| Size and speed | Light and fast | ~6MB · first page in ~0.1s (developer's PC) |
| Extra PDF tools | Viewer-focused (current versions also offer annotations and OCR) | Free: PDF → Markdown, Smart copy for AI, 16 tabs · Pro: offline OCR, annotations and page editing, permanent redaction |
| Install and price | Free | Microsoft Store (auto-updates) or free portable · optional one-time Pro packs, no subscription |

> This repository is for **distribution only**. Release files and notes are published here; the source code is not public.

## Free portable vs Microsoft Store

Both are the same app, and every reading feature is free with no limits. The only differences are how it is installed and the optional Pro packs.

| | Free portable (GitHub) | Microsoft Store |
| --- | --- | --- |
| Price | Free | Free to install |
| Install | None — unzip and run `lightpdf.exe` | Install from the Store |
| Updates | Download the new version's zip manually | Updated automatically by the Store |
| All reading features (16 tabs, search, print, outline & thumbnails, view modes, night reading, dark mode, inverted page colours, web translation, 4 languages) | Included | Included |
| Save as Markdown (.md) · Smart copy for AI (`Ctrl+Shift+C`) · pinned recent documents | Included | Included |
| Pro add-ons (Annotate & Edit, Offline OCR & Security, Total) | Not included | Optional one-time Pro packs (no subscription) |
| Subscription | None | None |

## Download and run

### Microsoft Store (recommended)

- [Get BreezePDF Reader from Microsoft Store](https://apps.microsoft.com/detail/9P5SMP3GXJ5D) — free to install, and updates are delivered automatically through the Store. Paid Pro packs (annotations, OCR, etc.) can be added as a one-time purchase if you need them.

### Free portable build (no installation)

1. Get `BreezePDF-Reader-Free-v1.3.0-win-x64.zip` from the [v1.3.0 Release](https://github.com/sadadboy/BreezePDF-Reader/releases/tag/v1.3.0).
2. Unzip it and run `lightpdf.exe`. **No installation is needed.**
3. Drop a PDF onto the window or press `Ctrl+O` to open one. You can also right-click a PDF in Explorer and open it with this app.

<!-- GIVEAWAY_CODES (placeholder): add the numbered redemption-code list here after the new codes are issued and verified. Never insert unverified codes. -->

### Requirements

- Windows 10 (1809 or later) or Windows 11, 64-bit (x64)
- No runtime to install (no VC++ redistributable needed)
- Works fully offline

### Notes

- The portable executable is not code-signed, so Windows SmartScreen may warn on first run. Choose **More info** → **Run anyway**. (This does not apply to the Microsoft Store version.)
- It is a portable app: settings and recent documents are stored next to `lightpdf.exe`. To remove it, delete the folder.
- To make it your default PDF app, use the **Set as default PDF app** button on the start screen.

## Features

- **Tiny and fast**: about 6MB; first page in ~0.1s on the developer's PC, smooth scrolling
- **Tabs**: up to 16 open documents; open tabs, page and zoom are restored on the next launch (turn it off under File > Reopen last tabs at startup to start at the start screen)
- **Reading tools**: text search (`Ctrl+F`), print (`Ctrl+P`), zoom, Go to Page (`Ctrl+G`), sidebar with outline, thumbnails and search results
- **Views**: single page, two pages and book mode; fit page / fit width; full screen (`F11`); presentation (`F5`)
- **Comfort**: night reading (flips only the lightness and keeps hues, so header bands, table shading and chart colors survive), dark mode, inverted page colors
- **PDF to Markdown · Smart copy for AI**: File > Save as Markdown (.md), and Edit > Smart copy for AI (`Ctrl+Shift+C`) joins hard line breaks inside sentences.
- **Quick web translation**: right-click selected text to open it in Google Translate
- **4 languages**: English, Korean, Japanese and Simplified Chinese
- **No ads, no sign-in, 100% offline**: no account or payment details are requested, and there is no telemetry or file upload. Documents stay on your PC. (Only the web translation option opens a translation page in your default browser.)
- **Encrypted PDFs**, drag and drop (several files at once), recent documents (pin up to 6 with 📌, remove one with its × button or the Delete key, or all with "Clear list")

## Optional Pro packs (one-time purchase)

Everything you need for reading PDFs is included in the free version. On Microsoft Store you can add only the Pro packs you want as a one-time purchase (no subscription).

| Pack | What's inside |
| --- | --- |
| Annotate & Edit | Highlighter, underline, notes, freehand pen, image stamps, rotate/reorder/merge/split pages, export pages as PNG/JPG |
| Offline OCR & Security | Text recognition for scanned PDFs (Windows built-in OCR), permanent redaction, watermarks, owner password removal |
| Total | Every Pro feature |

Owning any Pro pack (Annotate & Edit, Offline OCR & Security, or Total) also unlocks the 3 Pro themes (Pure Minimal, Dark Pro, Warm Paper).

## Offline operation and security

BreezePDF Reader does all of its work — opening, search, print, annotations, editing, OCR and redaction — on your PC. The app does not send documents to any server or collect usage data.

- **No network requests**: every feature runs locally and keeps working on a PC with no internet connection or with outbound connections blocked by a firewall.
- **No file uploads**: documents you open and text you select never leave your PC. There is no account, sign-in or telemetry. (Only the right-click **Web translation** option opens the selected text in Google Translate in your default browser; the translation request is made by the browser, not by the app.)
- **Permanent redaction removes the text layer too**: redacted areas are not just covered with a black box. Redacted pages are re-rendered as 300 dpi images so the original text layer does not survive, and before saving the app re-extracts the text to confirm that none of the redacted content remains; if any is found, saving is refused. (Offline OCR & Security pack)
- **Check it yourself**: disconnect the network (or block the app's outbound connections in Windows Firewall) and open a PDF — reading, search, OCR and redaction still work.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl+O` | Open |
| `Ctrl+F` | Find in document (`F3` / `Shift+F3`: next / previous match) |
| `Ctrl+P` | Print |
| `Ctrl+G` | Go to page |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom in / zoom out / 100% |
| `Ctrl+1` / `Ctrl+2` | Fit page / fit width |
| `F9` | Sidebar (outline, thumbnails, search results) |
| `Ctrl+Shift+N` | Night reading |
| `Ctrl+Shift+D` | Invert page colors |
| `F11` / `F5` | Full screen / presentation |
| `Ctrl+W` / `Ctrl+Shift+T` | Close tab / reopen closed tab |
| `Ctrl+Tab` / `Alt+1~9` | Next tab / tab at that position or last tab |
| `Alt` | Open / close the menu bar |
| `F1` | Shortcut list |

## Feedback and bug reports

- Please use [GitHub Issues](https://github.com/sadadboy/BreezePDF-Reader/issues) for bug reports and feature requests.
- It helps if you include your Windows version (e.g. Windows 11) and what kind of PDF triggers the problem (scanned, password-protected, etc.).
