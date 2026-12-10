# Copycat privacy policy

_Last updated: 10 December 2026_

Copycat is a clipboard history app. What you copy can be private, so Copycat
is built to keep it on your device.

## What Copycat stores

- **Your clipboard history.** Text you copy (or share to Copycat on Android) is
  saved in a database on your device so you can search it and use it again.
- **Your settings and pins.** These are also stored only on your device.

You can delete any clip at any time. On Windows, Ubuntu and Android you can
also clear your whole history at once; pinned clips are kept until you unpin or
delete them.
Uninstalling Copycat on Android deletes its history. On a Mac, see
[Uninstall](docs/install-macos.md#uninstall); on Windows, see
[Uninstall](docs/install-windows.md#uninstall); on Ubuntu, see
[Uninstall](docs/install-linux.md#uninstall).

On Windows, Copycat doesn't save copies that the copying app marks as private,
as password managers do.

## What Copycat sends

**Nothing to us, or to anyone else.** Copycat has no accounts, no analytics,
no crash reporting, no ads and no Copycat server. Your clipboard history leaves
your device only if you turn on sync, and then only to your own paired devices
(see below).

## Device sync (optional)

Copycat can sync between your own devices on the same network:

- It's off until you pair your devices yourself, on both devices.
- Clips go directly between your paired devices over your local network,
  encrypted. They don't pass through the internet or any server.
- A device only receives clips copied after it was paired. Your earlier history
  is never sent to it.
- Copycat finds your other devices on the local network using standard device
  discovery (Bonjour/mDNS). This tells devices on your network that Copycat is
  running, but never shares what you copied.

## Diagnostics

Copycat can create a short diagnostics report to help fix sync problems. It
lists recent pairing and sync results with shortened device IDs, and never
includes anything you copied, device names, network addresses or passwords.
You see the full report before it's shared, and it's only sent if you choose
to send it, for example by email. Copycat never sends it automatically.

## Permissions

- **macOS: Device Control and Data Access (Accessibility).** Used only to
  paste the clip you chose into the app you were using.
- **macOS: Local Network.** Used only for device sync.
- **Windows: no special permissions.** Copycat reads the clipboard when it
  changes, and to paste the clip you chose it sends **Ctrl+V** to the app you
  were using. It keeps a small log of what it did (never what you copied) in
  its own folder on your PC.
- **Ubuntu: Copycat's GNOME extension.** In GNOME's Wayland session, a small
  extension that Copycat installs reads each new text copy and hands it to
  Copycat on your computer, brings Copycat's window to the front, and pastes
  the clip you chose. It hands copies only to Copycat on your computer, which
  treats them like any other copy.
- **Ubuntu: keyring and local network.** Used only for device sync, after you
  pair a device. Copycat keeps its sync key in your login keyring and connects
  only to your paired devices on your local network.
- **Android: camera.** Used only while you scan a pairing code. Nothing it
  sees is saved or sent.
- **Android: network.** Used only for direct connections to your paired
  devices on your local network.

## Children

Copycat doesn't collect personal information from anyone, including children.

## Changes

If this policy changes, the new version will be posted here with a new date.

## Contact

For privacy questions or requests, email
[thedeceptio@gmail.com](mailto:thedeceptio@gmail.com). For bugs and other
questions, you can also [open an issue](https://github.com/thedeceptio/copycat/issues).
