# Install Copycat on Android

**You need:** a phone or tablet running Android 12 or later.

> Copycat is coming to Google Play. Until then, you can install it directly
> from this page. Android calls this installing an app from an "unknown
> source". It's safe as long as you download the APK only from the link below.

## 1. Download

On your phone, open this page and tap
**[Copycat-Android.apk](https://github.com/thedeceptio/copycat/releases/latest/download/Copycat-Android.apk)**.

If your browser warns that the file might be harmful, tap **Download anyway**.

## 2. Install

1. When the download finishes, tap **Open**, or find **Copycat-Android.apk**
   in your **Files** app (in **Downloads**) and tap it.
2. If Android says your browser isn't allowed to install apps, tap
   **Settings**, turn on **Allow from this source**, and go back.
3. Tap **Install**.
4. If **Google Play Protect** says it doesn't recognise the app, tap **More
   details → Install anyway**. Play Protect shows this for apps that aren't
   from Google Play yet.
5. Tap **Open**.

The exact wording depends on your phone's maker. Samsung, OnePlus, Xiaomi and
other phones use slightly different screens, but the steps are the same.

After installing, you can turn **Allow from this source** off again for your
browser.

## 3. Use it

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

Download and install the newest APK the same way. Android installs it over the
old version and keeps your history.

### When Copycat arrives on Google Play

The Google Play version may not install over the APK from this page. If Play
says the app can't be installed or updated, uninstall the APK version first,
then install from Play. Uninstalling deletes your Copycat history on that phone.
Pin anything you want to keep somewhere else first.

## Uninstall

Long-press the Copycat icon, tap **App info → Uninstall**. This deletes your
Copycat history on that phone.

## Something not working?

- **"App not installed".** You may have an older Copycat from a different
  source. Uninstall it and try again.
- **A copied item is missing.** Copycat saves the clipboard when you open it.
  If you copied two things before opening Copycat, only the last one is there.
  Use **Share → Copycat** to save text without switching apps.

[Open an issue](https://github.com/thedeceptio/copycat/issues) if you're stuck.
Please don't include anything you copied.
