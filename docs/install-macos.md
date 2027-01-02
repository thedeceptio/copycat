# Install Copycat on macOS

**You need:** a Mac with Apple silicon (M1 or newer), running macOS 14 Sonoma
or later. Intel Macs aren't supported yet.

> Copycat for Mac is an early preview. It isn't signed by Apple yet, so macOS
> asks you to confirm before opening it the first time. The steps below show
> how.

## 1. Download

Download **[Copycat-macOS.zip](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-macOS.zip)**
from the [latest release](https://github.com/thedeceptio/copycat/releases/latest).

## 2. Move it to Applications

1. Open the downloaded zip. You'll get **Copycat.app**.
2. Drag **Copycat.app** into your **Applications** folder.

## 3. Open it the first time

Because this preview isn't notarized by Apple yet, macOS stops it the first
time you open it.

1. Double-click **Copycat** in Applications. macOS says it can't verify the
   app. Click **Done** (not *Move to Trash*).
2. Open **System Settings → Privacy & Security**.
3. Scroll down to **Security**. Next to the message about Copycat, click
   **Open Anyway**.
4. Confirm with your password or Touch ID, then click **Open Anyway** again.

You only need to do this once. After that, Copycat opens normally.

## 4. Allow paste

The first time you choose a clip and press **Return**, macOS asks whether
Copycat may control your computer. Copycat needs this to paste into the app
you were using.

1. Open **System Settings → Privacy & Security → Device Control and Data
   Access**. On older macOS versions this is called **Accessibility**.
2. Turn on **Copycat**.
3. Choose your clip again and press **Return**.

Until you allow this, Copycat still puts the clip on your clipboard, and you can
paste it yourself with **⌘V**.

## 5. Use it

- Copycat appears in the menu bar. Copy some text as usual. It's saved
  automatically.
- Press **⌥⌘V** to open your history.
- Type to search, or use **↑ ↓** to pick a clip.
- Press **Return** to paste it into the app you were using.
- Press **→** to see your **Pinned** clips and **←** to go back to **Recent**.
- Press **Esc**, or click anywhere else, to close it.

Copycat's menu-bar icon has:

- **Open Clipboard Tray**, the same as **⌥⌘V**;
- **Settings…**, where you'll find the version you're running, and device sync.
  You can [pair an Android phone](../README.md#sync-your-android-phone-and-your-mac-early-preview)
  as an early preview; sync with other devices isn't ready for general use yet;
- **Quit Copycat**.

## Update

Download the newest zip, quit Copycat from its menu-bar menu, and replace the
app in Applications. Your history is kept.

If paste stops working after an update, turn Copycat off and on again in
**Privacy & Security → Device Control and Data Access**.

## Uninstall

1. Quit Copycat from its menu-bar menu.
2. Move **Copycat.app** from Applications to the Trash.
3. To delete your history too, also delete the Copycat folder in
   `~/Library/Application Support`.

## Something not working?

- **⌥⌘V does nothing.** Another app may already use that shortcut. Open the
  history from Copycat's menu-bar menu instead, and let us know which app it
  was.
- **macOS says the app is damaged.** Download it again from the link above.
  Don't open copies sent through chat apps or email.

[Open an issue](https://github.com/thedeceptio/copycat/issues) if you're stuck.
Please don't include anything you copied.
