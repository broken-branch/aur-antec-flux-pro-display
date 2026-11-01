# antec-flux-pro-display for Arch Linux

Arch package for [antec-flux-pro-display](https://github.com/Reikooters/antec-flux-pro-display),
which shows CPU and GPU temperatures on the side-panel display of the Antec Flux Pro
case. Arch Linux and Arch-based distributions only: Arch, Omarchy, CachyOS, EndeavourOS,
Manjaro, etc.

## Install

The package is not on the AUR yet (AUR account registration is paused). Until it is,
build it from this repository:

```sh
git clone https://github.com/broken-branch/aur-antec-flux-pro-display.git
cd aur-antec-flux-pro-display
makepkg -si
```

Once it is on the AUR, `git clone https://aur.archlinux.org/antec-flux-pro-display.git`
or an AUR helper will give you the same files.
If your Rust comes from rustup.rs rather than the `rust` package, use `makepkg -d -f`
and install the result with `sudo pacman -U antec-flux-pro-display-[0-9]*.pkg.tar.zst`
(the pattern skips the debug package makepkg also builds).

The service starts whenever the display is present, so there is nothing to enable,
and installing the package normally starts it on the spot. If `systemctl status
antec-flux-pro-display` says it is inactive, run:

```sh
sudo udevadm trigger --action=add --attr-match=idVendor=2022 --attr-match=idProduct=0522
```

## Configure

`/etc/antec-flux-pro-display/config.conf` names the two sensors. The defaults suit an
AMD CPU and GPU; the comments cover Intel and the case where two devices are both
called `amdgpu`. `antec-flux-pro-display --list-sensors` shows what is available.
Restart the service after editing:

```sh
sudo systemctl restart antec-flux-pro-display
```

## If only one temperature shows

The case has a mode button, the rightmost one on the top I/O strip, labelled "Temp".
It cycles CPU & GPU, CPU, GPU, off.

## Troubleshooting

- `systemctl status antec-flux-pro-display` and `journalctl -u antec-flux-pro-display -b`.
  At start the journal names the chip and label chosen for each sensor; after that it
  only logs changes.
- A configuration error exits with status 2 and the unit stays failed until you
  restart it after fixing the file.
- `lsusb -d 2022:0522` (package `usbutils`) shows whether the display is connected
  at all.
- "connected but cannot be opened" means the USB node does not carry the daemon's
  group yet; run the `udevadm trigger` line above.

## Remove

```sh
sudo systemctl stop antec-flux-pro-display
sudo pacman -Rs antec-flux-pro-display
```

`-Rs` keeps an edited config as `config.conf.pacsave`; `-Rns` deletes it. The
`antec-flux-pro-display` system user stays, as pacman never removes users; `sudo
userdel antec-flux-pro-display` if you want it gone. The display's USB node keeps that
group until the display is replugged. The panel blanks a few seconds after the last
frame.

## Engineering notes

- **No kernel driver.** The display is a HID device with only an OUT endpoint, so it
  never gets a hidraw node; the daemon drives it over libusb.
- **Static user and group.** The [unit](antec-flux-pro-display.service#L21-L24)
  uses the account created by [sysusers.d](antec-flux-pro-display.sysusers#L1-L4).
  The [udev rule](60-antec-flux-pro-display.rules#L6-L9) assigns the USB node to
  that group even while the service is stopped, so the group must persist.
  The rule must stay numbered below 99 so `99-systemd.rules` sees its tag.
- **Device-triggered startup.** The rule requests the service when the display
  appears; [`BindsTo` and `After`](antec-flux-pro-display.service#L4-L10) tie it
  to the device. There is no `[Install]` section and nothing to enable.
- **Bad configuration stops retries.** The daemon exits with status 2 for a
  configuration error. [`RestartPreventExitStatus=2`](antec-flux-pro-display.service#L15-L19)
  prevents restarts that cannot fix the file.
- **Netlink trade-off.** The shipped unit sets
  [`PrivateNetwork=yes`](antec-flux-pro-display.service#L28-L51), isolating the
  netlink socket libusb uses for hotplug, while allowing `AF_NETLINK` sockets.
  Its comments rely on device binding for unplugging and the daemon reopening
  after a failed write. This records the unit's rationale; hardware recovery
  under that setting still needs confirmation.

The [PKGBUILD](PKGBUILD#L13-L40) applies three patches to upstream v1.2:

- [USB errors and digits](0001-usb-errors-and-digits.patch): returns USB errors,
  retains the OUT endpoint, and adds rounding, clamping and non-finite-value tests.
- [Config, CLI and sensor matching](0002-config-cli-and-sensor-matching.patch):
  adds config validation, `--list-sensors`, exact PCI ID matching and parser tests.
- [Rescan and reconnect](0003-rescan-log-once-and-reconnect.patch): rescans missing
  sensors, retries display opens after write failures and logs sensor state changes once.

The recipe identifies these as fixes offered to upstream in
[PR #5](https://github.com/Reikooters/antec-flux-pro-display/pull/5).
The PR is still open: rebase the patches on new upstream releases and drop each
one once it is merged. The [check step](PKGBUILD#L52-L57) runs `cargo test --frozen --release`.

To verify a change on hardware: the service is `active`, the journal shows two
"using" lines and nothing after, `systemd-analyze security` still says "safe",
and unplugging the display stops the service while replugging starts it.

## License

Packaging files: [0BSD](https://spdx.org/licenses/0BSD.html). The daemon is GPL-3.0-only.
