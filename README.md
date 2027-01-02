<p align="center">
  <img src="assets/copycat-logo.png" alt="Copycat logo" width="160">
</p>

<h1 align="center">Copycat</h1>

<p align="center">
  <b>Everything you copy, one search away.</b><br>
  A private clipboard history for your Mac, Windows PC, Ubuntu PC and Android phone. An iPhone app is on the way.
</p>

<p align="center">
  <a href="https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-macOS.zip"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Windows-x64.zip"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Linux-amd64.deb"><b>Download for Ubuntu</b></a>
  &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/details?id=dev.thedeceptio.copycat"><b>Get it for Android</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install guides</a>
</p>

---

## What is Copycat?

Your clipboard only remembers the last thing you copied. Copycat remembers the rest.

Every piece of text you copy goes into a searchable history. When you need
something again (a link from this morning, an address, a code snippet, a
reply you wrote yesterday), open Copycat, type a few letters, and pick it.

Press one shortcut (**⌥⌘V** on a Mac, **Win+Alt+V** on Windows, **Super+V** on
Ubuntu), find the clip, press **Enter**, and Copycat pastes it straight into
the app you were using. No copying it again, no second paste.

## Why Copycat?

- **Fast to recall.** One shortcut opens your history with search ready.
  Search is forgiving: type `adr` and it finds "**ad**d**r**ess". The best match
  is at the top.
- **Pastes for you.** Choosing a clip pastes it into the app you were in. You
  don't have to paste it again yourself.
- **Private by default.** Your history stays on your device. There is no
  account, no cloud, and no Copycat server. Nothing you copy is ever sent to us.
- **Pin what matters.** Keep the clips you use all the time in a separate
  **Pinned** list so they never scroll away.
- **Gets out of the way.** The history closes as soon as you click somewhere
  else, so it's never left open on screen behind your other windows.
- **Native on every platform.** Each app is built for its own system rather
  than being one app squeezed onto every screen.

## Sync between your own devices (coming soon)

Copy on one computer, find it on another. Sync will send new clips directly
between your own devices over your own network, encrypted. Nothing will go
through the internet or a server, and nothing you copied before pairing will
ever be sent. It isn't ready for general use yet.

## Platforms

| Platform | Status | Get it |
| --- | --- | --- |
| **macOS** 14 Sonoma or later, Apple silicon | Early preview | [Download](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-macOS.zip) · [Install guide](docs/install-macos.md) |
| **Ubuntu** 24.04 or 26.04 LTS, 64-bit PC | Early preview | [Download](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Linux-amd64.deb) · [Install guide](docs/install-linux.md) |
| **Windows** 11, or 10 version 1809 or later, 64-bit PC | Very early preview | [Download](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Windows-x64.zip) · [Install guide](docs/install-windows.md) |
| **Android** 12 or later | Available | [Google Play](https://play.google.com/store/apps/details?id=dev.thedeceptio.copycat) |
| **iOS** | Coming soon | |

## Install

- [Install on macOS](docs/install-macos.md)
- [Install on Windows](docs/install-windows.md)
- [Install on Ubuntu](docs/install-linux.md)
- [Install on Android from Google Play](https://play.google.com/store/apps/details?id=dev.thedeceptio.copycat)

## How it works on each platform

**Mac.** Copycat lives in the menu bar and saves text as you copy it. Press
**⌥⌘V** to open your history, use the arrow keys or type to search, and press
**Return** to paste. **→** switches to your Pinned clips. **Esc** closes
without changing anything.

**Windows.** Copycat sits in the notification area and saves text as you copy
it. Press **Win+Alt+V** to open your history (Windows keeps Win+V for its own
clipboard history), type or use the arrow keys to pick a clip, and press
**Enter** to paste it into the app you were using. **→** switches to your
Pinned clips. **Esc** closes without changing anything. Windows support is a
very early preview: sync isn't available there yet.

**Ubuntu.** Copycat runs in the background and saves text as you copy it.
Press **Super+V** to open your history, type or use the arrow keys to pick a
clip, and press **Enter** to paste it into the app you were using, terminals
included. **→** switches to your Pinned clips. **Esc** closes without changing
anything.

**Android.** Open Copycat after you copy something and it saves what's on your
clipboard, or select text in any app, tap **Share** and choose **Copycat**. Tap
a clip to copy it, then paste it where you need it. Long-press a clip to pin or
delete it. Android only lets apps read the clipboard while they're open, so
Copycat can't save copies made while it's closed.

## Privacy

Copycat keeps your clipboard history on your device and never sends it anywhere.
There are no accounts, no analytics and no ads. Read the full
[privacy policy](PRIVACY.md).

Copycat currently saves plain text only. On Windows and Ubuntu, a very large
copy keeps only its first 64 KB, and the clip is marked **Trimmed**. On Windows
Copycat skips copies that password managers mark as private; elsewhere it
doesn't filter out passwords yet, so if you copy passwords from a password
manager, they will appear in your history. You can delete any clip at any time,
on Windows and Ubuntu you can clear your whole history, and on Android you can
clear everything except your pinned clips.

## Feedback and bugs

Found a bug or have an idea? [Open an issue](https://github.com/thedeceptio/copycat/issues).
Please never paste clipboard contents, passwords or other private text into an
issue.

## About this repository

This repository is Copycat's public home: what it is, how to install it, and
where to download it. Downloads are published under
[Releases](https://github.com/thedeceptio/copycat/releases).
