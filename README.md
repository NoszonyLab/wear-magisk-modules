# Magisk modules for Wear OS

| Module | What it does |
|---|---|
| `adb-wifi-keep` | Keeps Wi-Fi on and ADB on TCP 5555, switched with the Action button |
| `idle-reaper` | Kills apps that have been in the background for 5 minutes |
| `rotation-lock` | Turns auto-rotate off after every boot |
| `vending-trim` | Keeps the Play Store out of the background |

They need a Wear OS watch with Magisk.

## Install

```sh
./build.sh                      # zips in out/
adb push out/<module>.zip /data/local/tmp/
adb shell su -c 'magisk --install-module /data/local/tmp/<module>.zip'
adb reboot
```

## adb-wifi-keep

Wireless debugging on Wear OS changes its port and forgets pairings, and Wi-Fi goes off when the phone
is near. This module gives ADB a fixed port instead. Press **Action** in the Magisk app to switch it on
or off, without a reboot.

- On: Wi-Fi stays on, ADB listens on TCP 5555, key authorizations do not expire.
- Off: the previous settings come back and ADB stops listening. Uninstalling does the same.

Connections still need an authorized key. To authorize your computers without a prompt, put their
`~/.android/adbkey.pub` into `adb-wifi-keep/adb_keys` before building. Do not share a zip built that
way: it authorizes your computers on every watch it is installed on.

Wi-Fi costs battery, and an open ADB connection keeps waking the watch.

## idle-reaper

Once a minute it looks for launcher apps that have stayed cached (not visible, no foreground service)
for 5 minutes and kills them, as `lmkd` would do later. Apps without a launcher icon, such as watch
faces, the home screen and the packages in `KEEP` are left alone.

`KEEP` holds Samsung Health and Google Play services. Add your workout app there. The settings are at
the top of `service.sh`.

## rotation-lock

For watches where auto-rotate keeps turning itself back on. It is turned off once after every boot.

## vending-trim

Removes the Play Store from the power-save whitelist, restricts its background work and disables
components a watch does not need. Installs pushed from the phone can wait until the Play Store is opened
on the watch.

The whitelist is built from the watch's own `/system/etc/sysconfig/clockwork.xml` during installation,
which stops if that file has no Play Store entry. Reinstall the module after a system update.

## License

GPL-3.0-or-later, see [`LICENSE.md`](LICENSE.md).
