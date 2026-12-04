[Apple Installer](appleOS.md)

# 🐸 Frogpad

**A local-first desktop notebook for quick thoughts, checklists, and notes worth keeping.**

Open a Scratchpad tab, start typing, and pick up where you left off. Use named Notes when you want to keep something organized. Frogpad saves as you go and works offline without an account.

![Frogpad on Windows with three Scratchpad tabs and a sample project checklist](frogpad-screenshot.png)

**[Download the Frogpad alpha](https://github.com/Worried504/FrogPad/releases)** · Windows and macOS

## Try Frogpad v0.5.0

This is an early test release for **Windows and macOS**. Open **v0.5.0** on this project’s **Releases** page and download the file for your platform.

### Windows

1. Download and run **`Frogpad-Setup.exe`**.
2. Open **Frogpad** from the Windows Start menu.

### macOS

1. Download the macOS build. If multiple Mac downloads are listed, choose the one for your Mac’s processor.
2. Open the download and move **Frogpad.app** to **Applications**, then launch it.

Click **+** beside Scratchpad to open another tab, or **New note** to create a named note.

Click **?** at the bottom of the sidebar for the quick reference.

## What you can do

| Feature | Try it |
| --- | --- |
| **Scratchpad tabs** | Keep a few ideas open side by side. Each tab saves automatically. |
| **Rich-text editing** | Add headings, nested lists, checkboxes, links, code blocks, and dividers in Scratchpad or Notes. |
| **Paste, import, and export** | Paste Markdown or supported rich-text formatting. Import and export Markdown, HTML, and plain text. |
| **Full-text search** | Search titles and note text across your Scratchpads and Notes. |
| **History and Trash** | Preview and restore an earlier saved version, or recover an item from Trash. |

## Help test Frogpad

Try using Frogpad for something you’d normally put in a scratchpad. Paste from another app, check off a few tasks, or close and reopen Frogpad to see how it fits your workflow.

If something feels off, **open an issue on GitLab or send me a message**. For a bug, include your Frogpad version, your operating system and version, what you did, and what happened. A screenshot or small sample is helpful if you can share it without exposing private notes.

Feature requests are welcome too. Tell me what you were trying to do when you reached for a different app.

## Where your notes live

Frogpad stores your Scratchpads, Notes, Trash, and version history in a local SQLite database named **`frogpad.sqlite`**.

| Platform | Notebook folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\app.frogpad.notebook\stable` |
| macOS | `~/Library/Application Support/app.frogpad.notebook/stable` |

On Windows, paste the folder path into File Explorer’s address bar. On macOS, press **Command+Shift+G** in Finder and paste the Mac path.
