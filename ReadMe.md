# Frogpad

**A local-first desktop notebook for quick thoughts, checklists, and notes worth keeping.**

Open a Scratchpad tab to jot something down, or create a named Note when you want to find it again later. Frogpad saves as you type and works offline without an account.

[Download Frogpad for Windows or macOS](https://github.com/Worried504/FrogPad/releases)

## Install Frogpad

Choose a release on the downloads page and look under **Assets** for your platform.

### Windows

1. Download and run `Frogpad-Setup.exe`.
2. Open **Frogpad** from the Start menu.

### macOS

1. Download the Mac disk image. The `macos-arm64-Frogpad.dmg` file is for Apple Silicon Macs.
2. Open the disk image and drag **Frogpad.app** into **Applications**.
3. Open Frogpad from **Applications**. See the [Mac Troubleshooting guide](appleOS.md) if macOS asks you to approve the first launch.

## What you can do

| Feature | How it works |
| --- | --- |
| **Scratchpad tabs** | Click **+** beside Scratchpad to keep separate tabs for quick ideas, drafts, and checklists. Each tab saves automatically. |
| **Formatted notes** | Click **New note** to create a named document. Both editors support headings, nested lists, checkboxes, links, and dividers. |
| **Code blocks** | Tag a block with a language for syntax highlighting. Hover over the block to show the language picker and copy icon. |
| **Import and export** | Paste Markdown or supported rich text. Import and export Markdown, HTML, and plain text. |
| **Search, History, and Trash** | Search notes and Scratchpads by title or text. Restore an earlier version, recover a deleted item, or empty Trash. |
| **Appearance** | Use the sun or moon icon in Settings to switch between light and dark mode. |

Click **?** at the bottom of the sidebar for the quick reference. To check for a newer release, open **Settings → Updates**.

## Send feedback

Send me a message with your feedback. For a bug, include your Frogpad version, your operating system and version, what you did, and what happened. A screenshot or short example helps if you can share it without exposing private notes.

For a feature request, tell me what you were trying to do and where you got stuck.

## Where Frogpad saves your data

Frogpad stores Scratchpads, Notes, Trash, and version history in a local SQLite database named `frogpad.sqlite`.

| Platform | Notebook folder |
| --- | --- |
| Windows | `%LOCALAPPDATA%\app.frogpad.notebook\stable` |
| macOS | `~/Library/Application Support/app.frogpad.notebook/stable` |

On Windows, paste the folder path into File Explorer’s address bar. On macOS, press **Command+Shift+G** in Finder and paste the path. [Electrobun’s app data layout](https://docs.electrobun.dev/electrobun/apis/paths/)
