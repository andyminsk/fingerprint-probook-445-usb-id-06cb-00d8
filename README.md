# Fingerprint driver for HP ProBook 445 G7 (USB ID 06cb:00d8)

Linux userspace driver for the **Synaptics FS7604** match-on-chip fingerprint
sensor, USB ID **06cb:00d8**, as shipped in the HP ProBook 445 G7. The same
PID is also used on the ProBook 430 G7 and 440 G7. It is a
[libfprint TOD](https://fprint.freedesktop.org/) module, so `fprintd`, the
GNOME login screen, and the lock screen can use the sensor. A standalone
`fpdrv` CLI covers pairing and diagnostics.

This is a fork of
[HansHoogerwerf/synaptics-00e7-fpdrv](https://github.com/HansHoogerwerf/synaptics-00e7-fpdrv).
The `06cb:00e7` path is unchanged (10 enrollment touches). On `06cb:00d8` the
firmware stops after 8 touches, and verification accepts any finger enrolled
for the same Unix account. Hardware notes and the exact diff are in
[FS7604.md](FS7604.md).

The sensor speaks an encrypted, TLS-like protocol with on-chip matching and
per-host pairing. This driver implements that protocol directly; it does **not**
relink any Windows driver and ships no proprietary firmware.

> **Status: works on one machine.** Verified on an HP ProBook 445 G7, Ubuntu
> 24.04, libfprint 1.94.7+tod1, fprintd 1.94.3: enroll, `fprintd-verify`, the
> GNOME login screen, and the lock screen. The upstream `06cb:00e7` driver was
> verified on an HP Envy x360 13-ay0001nd. Use at your own risk on hardware you
> own.

Do not regenerate `/var/lib/fpdrv/pairdata` after it has been installed. That
file is this computer's pairing identity. A new key will not open fingers
already stored on the sensor.

## How it works

`fprintd` (a system D-Bus service) loads libfprint, which loads this driver
(`libfpdrv_00e7_tod.so`) for `06cb:00d8` and `06cb:00e7`. The filename still
says `00e7` because both PIDs share one module. The driver and the `fpdrv`
CLI share one protocol implementation (`src/`):

- **Pairing identity** — an EC keypair + PSK generated once per host
  ("pairdata"). The driver replays a signed pairing request and runs the full
  TLS-like handshake on every session; the sensor validates the signature, so
  no on-sensor enrollment of the host is required.
- **Match on chip** — enrollment and verification happen inside the sensor.
  Fingerprint templates never leave the device; only match results do.

## Requirements

- An `06cb:00d8` or `06cb:00e7` sensor (`lsusb | grep -E '06cb:00(d8|e7)'`).
- libfprint with TOD support (`libfprint-2-tod`), `fprintd`, and `pam_fprintd`
  — standard on most modern desktop distros.
- Build tools and dev headers:

  ```sh
  sudo apt install build-essential pkg-config \
      libusb-1.0-0-dev libssl-dev libfprint-2-tod-dev \
      libgusb-dev libglib2.0-dev libjson-glib-dev
  ```

## Build

```sh
make              # builds the fpdrv CLI
make -C tod       # builds the libfprint TOD driver (libfpdrv_00e7_tod.so)
```

## Install

```sh
sudo systemctl stop fprintd   # the .so is mapped while fprintd is running
sudo make install              # installs fpdrv to /usr/local/bin + the udev rule
sudo make -C tod install       # installs the driver into libfprint's TOD dir
sudo systemctl start fprintd
```

The udev rule (`60-synaptics-fp.rules`) grants the `plugdev` group read/write
access to the sensor so you can run the `fpdrv` CLI without root. Make sure your
user is in `plugdev` (`groups | grep plugdev`), then unplug/replug or reboot for
it to take effect. `fprintd` itself runs as root and does not need the rule.

### Avoid driver conflicts

Only one driver may claim `06cb:00d8` or `06cb:00e7`. If another libfprint TOD
module (for example a `libtudor_tod.so`) is present in the TOD directory, it
will contend for the device — move it aside:

```sh
ls /usr/lib/x86_64-linux-gnu/libfprint-2/tod-1/
# move any other *_tod.so that matches 06cb:00d8 or 06cb:00e7 out of this directory
```

## Set up pairing

Generate this host's pairing identity and deploy it where the root-run
`fprintd` can read it:

```sh
./scripts/setup-pairing.sh
```

That runs `fpdrv pair-init` (writes `~/.local/state/fpdrv/pairdata`), copies it
to `/var/lib/fpdrv/pairdata`, and restarts `fprintd`. To do it by hand:

```sh
./fpdrv pair-init
sudo install -D -m 0600 ~/.local/state/fpdrv/pairdata /var/lib/fpdrv/pairdata
sudo systemctl restart fprintd
```

## Enroll and enable login

```sh
fprintd-enroll                         # enroll a finger (follow the prompts)
fprintd-verify                         # confirm it matches
sudo pam-auth-update --enable fprintd  # enable fingerprint for PAM login
```

Fingerprint auth now works at the login screen and lock screen, with your
password still available as a fallback. To turn it back off:
`sudo pam-auth-update --disable fprintd`.

> Note: on a NOPASSWD `sudo` setup, `sudo` does not exercise the PAM auth stack
> — test with `su <user>` or by locking the screen, not `sudo`.

## Troubleshooting

- **`Device 06cb:00d8 has not been opened` on release, or device seems wedged**
  — restart the service: `sudo systemctl restart fprintd`.
- **Verify fails right after resume from suspend** — the encrypted session does
  not survive an S3 cycle; any in-flight verify is aborted on suspend. Just
  press again after resume; the next session re-handshakes cleanly.
- **Nothing happens / wrong driver** — confirm libfprint picked up this driver
  and not another (see *Avoid driver conflicts*), and that
  `/var/lib/fpdrv/pairdata` exists.
- **Inspect or reset on-chip state** (stop `fprintd` first to free the device):

  ```sh
  sudo systemctl stop fprintd
  ./fpdrv proto-list     # how many templates are stored on the sensor
  ./fpdrv proto-clear    # wipe all on-chip templates
  sudo systemctl start fprintd
  ```

## `fpdrv` CLI

`fpdrv` is primarily a diagnostic and bring-up harness. The commands relevant to
normal use:

| Command | Purpose |
|---|---|
| `pair-init` | Generate a fresh host pairing identity. |
| `pair-show` | Summarize the current pairdata (no secrets revealed). |
| `proto-open` | Bring up a secure session and exit (connectivity check). |
| `proto-enroll [finger]` | Enroll a finger via the shared protocol code. |
| `proto-id` | Capture one frame and match on-chip. |
| `proto-list` | List enrolled templates. |
| `proto-clear` | Delete all enrolled templates. |
| `selftest` | Run crypto self-tests (no device needed). |

Run `fpdrv` with no arguments for the full list. Some additional subcommands are
capture-replay tools used during reverse engineering and require capture files
that are not part of this release.

## Repository layout

```
src/        Shared protocol implementation + the fpdrv CLI (main.c)
tod/        The libfprint TOD driver (.so) — shares src/, adds the gusb transport
scripts/    setup-pairing.sh
protocol-notes.md     Notes on the 06cb:00e7 wire protocol
FS7604.md             What changed for USB ID 06cb:00d8 (ProBook 445 G7)
USB-CAPTURE-GUIDE.md  How to capture the sensor's USB traffic for RE
synaTudor-00e7.patch  Fallback: patches against the synaTudor relinking project
```

## Scope and legality

This is interoperability reverse engineering of a sensor the developer owns, to
make it usable on Linux. The repository contains no proprietary firmware,
captured traffic, or extracted keys; each host generates its own pairing
identity locally.

## License

GPL-3.0. See [LICENSE](LICENSE).

## Credits

Fork of [HansHoogerwerf/synaptics-00e7-fpdrv](https://github.com/HansHoogerwerf/synaptics-00e7-fpdrv).
The `06cb:00d8` support was brought up on an HP ProBook 445 G7.

Built on protocol knowledge from the libfprint project, the
[python-validity](https://github.com/uunicorn/python-validity) reference
implementation, and the [synaTudor](https://github.com/Popax21/synaTudor)
relinking project.
