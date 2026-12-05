# Install Copycat on Android

**You need:** a phone or tablet running Android 12 or later.

## 1. Install from Google Play

On your phone, open
**[Copycat on Google Play](https://play.google.com/store/apps/details?id=dev.thedeceptio.copycat)**
and tap **Install**. You can also search for "Copycat" in the Play Store app.

## 2. Use it

Android only lets apps read the clipboard while they're open, so Copycat works
a little differently from the desktop app:

- **Open Copycat after you copy something.** It saves whatever is on your
  clipboard each time you open it.
- **Or share text to it.** Select text in any app, tap **Share**, and choose
  **Copycat**.
- **Search** with the bar at the top. **Recent** and **Pinned** are separate
  tabs.
- **Tap a clip** to copy it, then paste it in any app as usual.
- **Long-press a clip** to pin, unpin or delete it.

## Sync with your Mac

You need Copycat on your Mac (see the [Mac install guide](install-macos.md)),
with both devices on the **same Wi-Fi network**.

1. On the Mac, open Copycat's menu-bar menu and choose **Add Device… → Add a
   Mobile Device**. A QR code appears.
2. On the phone, open Copycat and tap the device-group button at the top of
   the history (it opens **Join a device group**), then scan the code. Allow
   the camera when Android asks.
3. Check that the phone shows your Mac's name, then tap **Join**.
4. On the Mac, when your phone's name appears, click **Add This Device**.

New clips now sync both ways while both devices are on the same Wi-Fi. Open
Copycat on the phone to send what you copied there; clips from the Mac appear
in its history. Nothing copied before pairing is sent.

To stop syncing, tap the same button to open **Device group** on the phone and
tap **Leave group**.

**If pairing says it can't reach your computer,** your Wi-Fi may be keeping
phones and computers apart. Try, in this order:

- connect both devices to exactly the same network name;
- on the phone, open the Wi-Fi network's settings and set **Privacy** (or
  "MAC address type") to **Use device MAC**;
- turn off any VPN on the phone;
- for a quick test, turn on the phone's hotspot and connect the Mac to it.

## Update

Google Play keeps Copycat up to date, like your other apps.

If you installed Copycat earlier from an APK on this site and Google Play says
it can't install or update it, uninstall the APK version first, then install
from Google Play. Uninstalling deletes your Copycat history on that phone, so
pin or copy anything you want to keep somewhere else first.

## Uninstall

Long-press the Copycat icon, tap **App info → Uninstall**. This deletes your
Copycat history on that phone.

## Something not working?

- **Google Play can't install Copycat.** You may have an older Copycat from
  an APK. Uninstall it and try again.
- **A copied item is missing.** Copycat saves the clipboard when you open it.
  If you copied two things before opening Copycat, only the last one is there.
  Use **Share → Copycat** to save text without switching apps.

[Open an issue](https://github.com/thedeceptio/copycat/issues) if you're stuck.
Please don't include anything you copied.
