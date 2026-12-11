# Install Copycat on Ubuntu

**You need:** Ubuntu 24.04 LTS or 26.04 LTS on a 64-bit Intel or AMD PC
(amd64), with the standard Ubuntu desktop (GNOME). Copycat works in the default
**Ubuntu** (Wayland) session, and on 24.04 also in **Ubuntu on Xorg**.

> Copycat for Ubuntu is an early preview. Ubuntu 22.04 isn't supported.

## 1. Download

Download **[Copycat-Linux-amd64.deb](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Linux-amd64.deb)**
from the [latest release](https://github.com/thedeceptio/copycat/releases/latest).

## 2. Install

Open a terminal in the folder you downloaded it to (usually **Downloads**) and
run:

```bash
sudo apt install ./Copycat-Linux-amd64.deb
```

## 3. Open it once

Open **Copycat** from the app grid (press **Super** and type "Copycat"). On
this first start it sets itself up:

- it starts automatically every time you log in, and
- **Super+V** opens your history. GNOME's notification list, which Super+V
  used to open, stays on **Super+M**.

**In the default Ubuntu (Wayland) session, log out and back in once.** GNOME
only lets apps watch the clipboard and paste through a small GNOME extension,
which Copycat installs and turns on, and GNOME starts it at your next login.
Until then, Copycat's history tells you it isn't recording yet.

## 4. Use it

- Copy text as usual. It's saved automatically.
- Press **Super+V** to open your history.
- Type to search, or use **↑ ↓** to pick a clip.
- Press **Enter** to paste it into the app you were using. In terminals Copycat
  pastes with **Ctrl+Shift+V** for you.
- Press **→** to see your **Pinned** clips and **←** to go back to **Recent**.
- **Ctrl+P** pins or unpins a clip, **Ctrl+D** deletes it. Each clip also has
  pin and delete buttons.
- **Ctrl+Shift+Delete**, or the clear button at the top, clears your history.
  It asks first and keeps your pinned clips.
- Press **Esc**, or click anywhere else, to close it.

A very large copy keeps only its first 64 KB. The clip says so, for example
**Trimmed: 64 KB of 3.1 MB**, and pasting it pastes those first 64 KB.

Copycat's icon in the top bar has:

- **Open Clipboard Tray**, the same as Super+V;
- **Settings…**, where you can turn off **Start at login** and see which
  version you have. It also has **Add Device…** and **Devices…**, for device
  sync, which isn't ready for general use yet;
- **Quit Copycat**.

Ubuntu shows the icon by default; on other GNOME desktops it needs the
AppIndicator extension.

## Update

Download the newest `.deb` and install it the same way. Then choose **Quit
Copycat** in its top-bar menu and open it again from the app grid, or log out
and back in. Your history is kept.

## Uninstall

1. Undo Copycat's setup: this stops it, stops it starting at login, gives
   Super+V back to GNOME, and turns off its GNOME extension.

   ```bash
   copycat --reset-desktop
   ```

2. Remove the package:

   ```bash
   sudo apt remove copycat
   ```

3. To delete your history too, delete the `~/.local/share/copycat` folder.

## Something not working?

- **Copycat says it isn't recording yet.** Log out and back in once (step 3).
- **Copycat says its GNOME extension is turned off.** Open the **Extensions**
  app and turn on **Copycat**.
- **Super+V does nothing.** Check **Settings → Keyboard → View and Customize
  Shortcuts → Custom Shortcuts** for Copycat's shortcut, or open Copycat from
  the app grid.

[Open an issue](https://github.com/thedeceptio/copycat/issues) if you're stuck.
Please don't include anything you copied.
