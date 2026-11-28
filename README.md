<p align="center">
  <a href="https://macrowin.org"><img src="images/banner.png" alt="MacroWin: Windows automation you can see, step through and trust" width="820"></a>
</p>

<p align="center">
  <a href="https://github.com/WaveBitZa/macrowin/releases/latest"><img src="https://img.shields.io/github/v/release/WaveBitZa/macrowin?label=latest%20version&color=2f81f7" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20and%2011-2f81f7" alt="Windows 10 and 11">
  <a href="https://macrowin.org/pricing"><img src="https://img.shields.io/badge/free%20to%20use-no%20account%20needed-3fb950" alt="Free to use, no account needed"></a>
</p>

<p align="center">
  <a href="https://github.com/WaveBitZa/macrowin/releases/latest/download/MacroWin-Setup.exe"><b>Download MacroWin</b></a>
  &nbsp;·&nbsp; <a href="https://macrowin.org">Website</a>
  &nbsp;·&nbsp; <a href="https://macrowin.org/docs">Docs</a>
  &nbsp;·&nbsp; <a href="https://macrowin.org/hub">Macro Hub</a>
  &nbsp;·&nbsp; <a href="https://macrowin.org/changelog">Changelog</a>
</p>

MacroWin turns the things you do over and over on Windows into one key press. You pick what starts a macro and
what it does, and MacroWin does the work. No code needed.

A macro is a trigger and a few steps. The trigger can be a hotkey, a short word you type, a time of day, an app
opening, a USB drive, a game controller button or your voice. The steps press keys, type text, click, open apps and
websites, move windows, read the screen, work with files and send email.

![A macro in MacroWin: a hotkey opens Outlook and Excel, waits for Excel, puts them side by side and shows a notification](images/graph.webp)

## What you can do with it

- **Build it your way.** Join steps together on a graph, or read the same macro as a plain list.
- **Or just describe it.** Tell the built-in AI what you want. It builds the macro, checks every step, and nothing
  runs until you say so.
- **Test before you trust it.** Try one step on its own, step through a whole macro, and see why one did or didn't
  run.
- **Make your own control panel.** Buttons, switches and sliders that stay on top of your apps.
- **Keep work and play apart.** Profiles and modes switch your macros by the app in front, so a key can do one
  thing in Excel and another in a game.
- **Work with websites and apps.** Click a button by what it is, not by where it happens to be on the screen.
- **Use what others made.** The [Macro Hub](https://macrowin.org/hub) has ready-made macros. They arrive switched off
  until you approve them.
- **Let your AI apps help.** Claude, ChatGPT, Cursor and other apps that speak MCP can read your macros and propose
  changes that you confirm in MacroWin ([how it works](https://github.com/WaveBitZa/macrowin-mcp)).
- **Coming from MacroWin Classic?** [Bring your macros along](https://macrowin.org/docs/guides/import-from-macrowin-classic).

<table>
  <tr>
    <td width="50%"><img src="images/list.webp" alt="The same macro as a plain list: when Ctrl+Alt+W is pressed, open Outlook and Excel, snap both windows and show a notification"></td>
    <td width="50%"><img src="images/ai-builder.webp" alt="Build a macro with AI: the AI's plan for a macro that types an email signature, checked and waiting for you"></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/controller.webp" alt="A game controller button presses a key in Discord and shows a notification"></td>
    <td width="50%"><img src="images/ai-apps.webp" alt="A macro proposed by Claude, waiting for you to confirm or decline it in MacroWin"></td>
  </tr>
</table>

![Your own control panel on top of a spreadsheet: mode buttons, switches, a volume slider and buttons for meetings](images/panel.png)

## Download

- **[MacroWin-Setup.exe](https://github.com/WaveBitZa/macrowin/releases/latest/download/MacroWin-Setup.exe)**: the
  small installer. It downloads the latest version while it installs.
- **The offline installer** (`MacroWin-<version>-Setup.exe`) has everything inside, for a PC without the internet.
  It's on the [latest release](https://github.com/WaveBitZa/macrowin/releases/latest).
- Or get it from [macrowin.org/download](https://macrowin.org/download). MacroWin is coming to Steam soon.

Windows may check with you before the installer runs, because it hasn't seen it often yet: click **More info**, then
**Run anyway**. Each release lists the SHA-256 of its files, so you can check what you downloaded.

Once installed, MacroWin keeps itself up to date. Updates install when no macro is running.

## System requirements

- Windows 10 or Windows 11, 64-bit
- About 450 MB of disk space
- An internet connection for the small installer, the AI features and the Macro Hub. Your macros run without one.

## Free and Pro

MacroWin is free to use, and you don't need an account. Free gives you 3 macros at a time with up to 15 steps each,
started by a hotkey, a mouse button, a word you type or a schedule, with the basic steps: keys, typing, clicks, waits,
apps and messages.

**Pro** is a license you pay for once. It opens every trigger and nearly 300 steps, the AI builder and assistant,
websites and apps, reading the screen, your own panels, modes, voice and the recorder. You can try all of it free for
14 days, starting whenever you press Start free trial.

**MacroWin Cloud** is an optional subscription on top: your macros synced between PCs, encrypted backups, remote
control from your phone, webhooks and AI included.

Prices are on [macrowin.org/pricing](https://macrowin.org/pricing).

## Help and links

- [Docs and guides](https://macrowin.org/docs): getting started, every trigger and step, and fixes for common problems
- [Report a bug or suggest an idea](https://macrowin.org/issues): issues are switched off here, so everything lands in
  one place
- [Changelog](https://macrowin.org/changelog): what changed in each version
- [Privacy](https://macrowin.org/legal/privacy), [terms](https://macrowin.org/legal/terms) and
  [third-party notices](https://macrowin.org/notices)

## About this repository

This repository holds MacroWin's release files only: the installers, the update packages MacroWin downloads, and the
files it fetches when you turn a feature on (the speech model for voice commands and the database drivers). The source
code is private.

MacroWin © 2026 WaveBit (Pty) Ltd. All rights reserved; see the license terms at
[macrowin.org/legal/terms](https://macrowin.org/legal/terms).
