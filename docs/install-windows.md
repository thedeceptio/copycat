# Install Copycat on Windows

**You need:** Windows 11, or Windows 10 version 1809 or later, on a 64-bit
Intel or AMD PC (x64).

> Copycat for Windows is a very early preview. It has been tested by automated
> checks only, not yet by people on their own PCs. If something doesn't work,
> please [tell us](https://github.com/thedeceptio/copycat/issues).

## 1. Download

Download **[Copycat-Windows-x64.zip](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Windows-x64.zip)**
from the [latest release](https://github.com/thedeceptio/copycat/releases/latest).

## 2. Unzip

Right-click the zip and choose **Extract All…**. Put the **Copycat** folder
somewhere you'll keep it, for example your **Documents** folder. Keep the
whole folder together: `Copycat.exe` needs the other files beside it.

## 3. Open it

Open the **Copycat** folder and double-click **Copycat.exe**.

Windows may say **"Windows protected your PC"**, because this preview isn't
signed yet. Click **More info**, then **Run anyway**. You only need to do this
the first time.

No window opens: Copycat's icon appears in the notification area at the
bottom right of the taskbar. If you don't see it, click the **^** arrow there.

## 4. Use it

- Copy text as usual. It's saved automatically.
- Press **Win+Alt+V** to open your history, or click Copycat's icon. (Windows
  keeps **Win+V** for its own clipboard history.)
- Type to search, or use **↑ ↓** to pick a clip.
- Press **Enter** to paste it into the app you were using. Double-clicking a
  clip does the same.
- Press **→** to see your **Pinned** clips and **←** to go back to **Recent**.
- **Ctrl+P** pins or unpins a clip, **Ctrl+D** deletes it, and
  **Ctrl+Shift+Delete** clears your history (it asks first and keeps pinned
  clips). You can also right-click a clip to pin or delete it.
- Press **Esc**, or click anywhere else, to close it.

Copies that password managers mark as private are not saved. A very large
copy keeps only its first 64 KB, and the clip says so, for example
**Trimmed: 64 KB of 3.1 MB**.

Copycat for Windows can't sync with your other devices yet.

Copycat doesn't start by itself when you sign in yet. Open **Copycat.exe**
again after restarting your PC.

To quit, right-click Copycat's icon and choose **Quit Copycat**.

## Update

Quit Copycat, delete the old **Copycat** folder, and unzip the new download in
its place. Your history is kept.

## Uninstall

1. Right-click Copycat's icon and choose **Quit Copycat**.
2. Delete the **Copycat** folder.
3. To delete your history too, delete the folder `%LOCALAPPDATA%\Copycat`
   (paste that into File Explorer's address bar).

## Something not working?

- **Win+Alt+V does nothing.** Another app may be using that shortcut. Point at
  Copycat's icon: its tooltip says so, and clicking the icon still opens your
  history.
- **Enter doesn't paste.** Copycat leaves the clip on the clipboard and shows a
  notification; press **Ctrl+V** yourself. Apps running as administrator don't
  accept pasting from Copycat.

When reporting a problem, the file `%LOCALAPPDATA%\Copycat\copycat.log` helps.
It records what Copycat did, never what you copied.
[Open an issue](https://github.com/thedeceptio/copycat/issues) and attach it.
Please don't include anything you copied.
