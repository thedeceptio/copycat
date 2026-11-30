<p align="center">
  <img src="assets/copycat-logo.png" alt="Copycat logo" width="160">
</p>

<h1 align="center">Copycat</h1>

<p align="center">
  <b>Everything you copy, one search away.</b><br>
  A private clipboard history for your Mac and Android phone, with more platforms on the way.
</p>

<p align="center">
  <a href="https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-macOS.zip"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Android.apk"><b>Download for Android</b></a>
  &nbsp;·&nbsp;
  <a href="#install">Install guides</a>
</p>

---

## What is Copycat?

Your clipboard only remembers the last thing you copied. Copycat remembers the rest.

Every piece of text you copy goes into a searchable history. When you need
something again (a link from this morning, an address, a code snippet, a
reply you wrote yesterday), open Copycat, type a few letters, and pick it.

On a Mac, press **⌥⌘V**, find the clip, press **Return**, and Copycat pastes it
straight into the app you were using. No copying it again, no second paste.

## Why Copycat?

- **Fast to recall.** One shortcut opens your history with search ready.
  Search is forgiving: type `adr` and it finds "**ad**d**r**ess". The best match
  is at the top.
- **Pastes for you.** On desktop, choosing a clip pastes it into the app you
  were in. You don't have to press ⌘V afterwards.
- **Private by default.** Your history stays on your device. There is no
  account, no cloud, and no Copycat server. Nothing you copy is ever sent to us.
- **Pin what matters.** Keep the clips you use all the time in a separate
  **Pinned** list so they never scroll away.
- **Gets out of the way.** The history closes as soon as you click somewhere
  else, so it's never left open on screen behind your other windows.
- **Native on every platform.** Each app is built for its own system rather
  than being one app squeezed onto every screen.

## Coming next: sync between your own devices

Copycat is building direct sync between your own devices on the same Wi-Fi:
copy on your Mac, find it on your phone. You'll pair each device once, by
scanning a code, and clips will travel only between your paired devices,
encrypted, over your own network. Nothing goes through the internet or a
server.

Sync is still being tested. The Mac preview already has an experimental
**Add Device…** menu, but the Android download doesn't include sync yet, so
your phone can't join for now.

## Platforms

| Platform | Status | Get it |
| --- | --- | --- |
| **macOS** 14 Sonoma or later, Apple silicon | Early preview | [Download](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-macOS.zip) · [Install guide](docs/install-macos.md) |
| **Android** 12 or later | Early preview | [Download APK](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Android.apk) · [Install guide](docs/install-android.md) |
| **Windows** | Coming soon | |
| **iOS** | Coming soon | |
| **Ubuntu Linux** | Coming soon | |

Copycat for Android is coming to Google Play. Until then you can install the
APK from this page.

## Install

- [Install on macOS](docs/install-macos.md)
- [Install on Android](docs/install-android.md)

## How it works on each platform

**Mac.** Copycat lives in the menu bar and saves text as you copy it. Press
**⌥⌘V** to open your history, use the arrow keys or type to search, and press
**Return** to paste. **→** switches to your Pinned clips. **Esc** closes
without changing anything.

**Android.** Android only lets an app read the clipboard while it's open, so
Copycat saves what's on your clipboard each time you open it. You can also send
text to it from any app with **Share → Copycat**. Tap a clip to copy it, then
paste it as usual. Long-press a clip to pin or delete it.

## Privacy

Copycat keeps your clipboard history on your device and never sends it anywhere.
There are no accounts, no analytics and no ads. Read the full
[privacy policy](PRIVACY.md).

Copycat currently saves plain text only. It doesn't filter out passwords yet,
so if you copy passwords from a password manager, they will appear in your
history. You can delete any clip at any time, and on Android you can clear your
whole history.

## Feedback and bugs

Found a bug or have an idea? [Open an issue](https://github.com/thedeceptio/copycat/issues).
Please never paste clipboard contents, passwords or other private text into an
issue.

## About this repository

This repository is Copycat's public home: what it is, how to install it, and
where to download it. Downloads are published under
[Releases](https://github.com/thedeceptio/copycat/releases).
