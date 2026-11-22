# ATSC 1.0 / 3.0 on Linux with the GTMEDIA HDTV Mate

This wiki describes a complete, open Linux receiver stack for the **GTMEDIA
(Zenview) HDTV Mate** USB tuner: kernel drivers, tuning tools, and two
players. The stack watches unencrypted ATSC 3.0 (NextGen TV) and ATSC 1.0
broadcasts without the vendor's closed Android app.

Everything described here has been run against a live over-the-air ATSC 3.0
multiplex, both locally on the tuner host and remotely over the LAN:

- HEVC 720p60 video with 12-channel Dolby AC-4 audio, A/V in sync.
- ATSC 1.0 (8-VSB) with full PSIP parsing and playback, in updateDVB and
  in atsc3-gui, which keeps one scanned channel list of both standards.

---

## Contents

1. [How it fits together](#1-how-it-fits-together)
2. [Hardware](#2-hardware)
3. [Repositories](#3-repositories)
4. [Kernel driver](#4-kernel-driver)
5. [Tuning](#5-tuning)
6. [Player A: atsc3-gui and atsc3-player (Python)](#6-player-a-atsc3-gui-and-atsc3-player-python)
7. [Player B: libatsc3 listener (C, terminal UI)](#7-player-b-libatsc3-listener-c-terminal-ui)
8. [ATSC 1.0 with updateDVB](#8-atsc-10-with-updatedvb)
9. [AC-4 audio: ffmpeg and mpv](#9-ac-4-audio-ffmpeg-and-mpv)
10. [Watching from another machine](#10-watching-from-another-machine)
11. [How ATSC 3.0 delivery works here](#11-how-atsc-30-delivery-works-here)
12. [What was changed, and why](#12-what-was-changed-and-why)
13. [Troubleshooting](#13-troubleshooting)
14. [Known limitations](#14-known-limitations)
15. [Credits and licensing](#15-credits-and-licensing)

---

## 1. How it fits together

```
 antenna
    │  RF (ATSC 1.0 8-VSB or ATSC 3.0 OFDM)
    ▼
┌───────────────────────────── kernel ─────────────────────────────┐
│ it930x.ko   USB bridge (ITE IT930x), firmware, TS transport      │
│ cxd2878.ko  Sony CXD2878 demod + tuner; unwraps ALP from the TS  │
│ alp.ko      A/330 ALP parser → IPv4 packets on net device alp0   │
│                                                                  │
│ ATSC 1.0 → MPEG-TS on /dev/dvb/adapterN/dvr0                     │
│ ATSC 3.0 → ordinary UDP multicast on alp0 (LLS, ROUTE, MMTP)     │
└──────────────────────────────────────────────────────────────────┘
    │                                   │
    ▼                                   ▼
 updateDVB (ATSC 1.0)          one of:
 PSIP, PID tree, play            • atsc3-gui (tunes, SLT, guide, plays)
                                 • atsc3-zap + atsc3-player.py
                                 • atsc3-zap + libatsc3 listener (TUI)
                                        │
                     local mpv / ffplay │ HTTP streams
                                        ▼
                            mpv on any LAN machine
                            (HEVC + AC-4 via jellyfin-ffmpeg)
```

The key design fact is that the kernel does all of the link-layer work.
Userspace never sees raw ALP. It sees plain IP multicast on `alp0`, just like
any other network interface, so service discovery and media reassembly are
ordinary networking code.

---

## 2. Hardware

| | |
|---|---|
| Device | GTMEDIA HDTV Mate (also sold as Zenview HDTV Mate) |
| USB ID | `048d:9306` (GTMEDIA) or `23e2:2b02` (Zenview) |
| Bridge | ITE IT930x |
| Demodulator / tuner | Sony CXD2878 (same silicon as CXD6801) with internal Ascot3 tuner |
| Standards | ATSC 1.0, ATSC 3.0 (plus DVB-T/T2/C and ISDB-T in the silicon) |
| Secure element | Microchip ATECC608 at I²C `0xc8` (used for A3SA DRM; **not** used by this stack) |

`048d:9306` is also ITE's generic IT9303 ID. The upstream `dvb_usb_af9035`
driver claims it for IT9303 + Si2168 boards; see
[the af9035 hand-off](#the-af9035-hand-off).

Tested hosts: x86-64 desktops (Linux Mint 22, Manjaro/Arch) and a
Raspberry Pi 4 (64-bit kernel, 32-bit Arch Linux ARM userland), each running
the tuner, `atsc3-zap` and the listener. Playback clients were x86-64 Linux
machines on the LAN; the Pi 4 has also played locally.

---

## 3. Repositories

| Repo | What it is | Branch |
|---|---|---|
| [majortom9/cxd28xx](https://github.com/majortom9/cxd28xx) | Out-of-tree driver (it930x, cxd2878, alp) plus `atsc3-zap` and `spectrum-test`. Fork of [koreapyj/cxd28xx](https://github.com/koreapyj/cxd28xx) | `main` |
| [majortom9/media-udl](https://gitlab.com/majortom9/media-udl) | Full kernel tree with the same driver stack **in-tree**, for building a complete kernel | `atsc3-alp-port` |
| [majortom9/atsc3-player](https://github.com/majortom9/atsc3-player) | Standalone Python ATSC 3.0 player and HTTP restreamer; `packaging/` has the Raspberry Pi ffmpeg/mpv recipes and patches 0101/0102 | `master` |
| [majortom9/libatsc3](https://github.com/majortom9/libatsc3) | Fork of [kansonkong/libatsc3](https://github.com/kansonkong/libatsc3) with fixes for this station/stack, audio restreaming, a scrollable TUI | `master` |
| [updatelee/updateDVB](https://gitlab.com/updatelee/updateDVB) | Qt DVB/ATSC GUI: tuning, spectrum scan, PSIP/PID tree, playback | `master` |
| [majortom9/jellyfin-ffmpeg](https://github.com/majortom9/jellyfin-ffmpeg) | ffmpeg with the AC-4 decoder (patch 0054) plus our 0101/0102 fixes, for x86_64. Fork of [jellyfin/jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg) | `atsc3-ac4` |
| [majortom9/rpi-ffmpeg](https://github.com/majortom9/rpi-ffmpeg) | Raspberry Pi ffmpeg (Pi 4 HEVC hardware decode) with the same AC-4 decoder and fix. Fork of [jc-kynesim/rpi-ffmpeg](https://github.com/jc-kynesim/rpi-ffmpeg) | `ac4` |

---

## 4. Kernel driver

There are two ways to get the driver. Both give you the same modules
(`it930x`, `cxd2878`, `alp`) and the same `alp0` interface.

### Option 1: build the whole kernel (in-tree)

The `atsc3-alp-port` branch of media-udl carries the stack in-tree:

- `drivers/media/usb/it930x/`: bridge driver, Kconfig `DVB_USB_IT930X`
- `drivers/media/dvb-frontends/cxd2878.c` and `alp.c`: selected automatically
  (`DVB_USB_IT930X` selects `DVB_CXD2878`, which selects `ALP`)
- `include/uapi/linux/dvb/frontend.h`: defines `SYS_ATSC3`

Enable it in your config:

```
CONFIG_DVB_USB_IT930X=m
```

(It is already set in `arch/x86/configs/x86_64-udl_defconfig`.) Then build as
usual, for example on Debian/Mint:

```sh
git clone -b atsc3-alp-port https://gitlab.com/majortom9/media-udl.git
cd media-udl
cp /boot/config-$(uname -r) .config
scripts/config -m DVB_USB_IT930X
make olddefconfig
make -j$(nproc) bindeb-pkg
sudo dpkg -i ../linux-image-*.deb ../linux-headers-*.deb ../linux-libc-dev_*.deb
```

Install `linux-libc-dev` too. Userspace tools (`atsc3-zap`, updateDVB) must
be compiled against a `frontend.h` that has `SYS_ATSC3`.

### Option 2: out-of-tree modules (cxd28xx)

```sh
git clone https://github.com/majortom9/cxd28xx.git
cd cxd28xx
make
sudo make install && sudo depmod -a
```

Or use DKMS (`dkms add/build/install cxd28xx/1.0`); see the repo README.

> **Note.** This fork uses the kernel's real `SYS_ATSC3` enum value, so it
> must be built against a kernel whose `frontend.h` defines `SYS_ATSC3` (the
> media-udl kernel above). On a stock distribution kernel, use koreapyj's
> upstream repo instead, which carries its own compat value. Build that
> repo's `atsc3-zap` too, so the two agree.
>
> On a kernel that enforces module signatures, sign the `.ko` files with the
> kernel's signing key (`scripts/sign-file sha512 signing_key.pem
> signing_key.x509 it930x.ko`), or they will not load.

### Firmware

Put the firmware in `/lib/firmware/`:

| File | Source |
|---|---|
| `dvb-usb-hdtvmate.fw` | Extracted from the vendor Android app's `liba3_phy_sony.so` with `utils/extract_firmware_hdtvmate.c` (see the cxd28xx README) |
| `dvb-usb-it9303-01.fw` | From `linux-firmware`. Works too, slightly weaker on ATSC 3.0 |

The vendor app, its libraries and extracted firmware are **not** distributed
by these repos.

### The af9035 hand-off

Because `048d:9306` is shared, both `dvb_usb_af9035` and `it930x` match it.
The media-udl kernel resolves this automatically:

1. af9035 probes first. It loads its firmware and looks for an Si2168
   demodulator.
2. When none answers, it logs
   `no Si2168 demodulator found, leaving the device to another driver`
   and returns `-ENODEV`.
3. The USB core then offers the device to `it930x`, which finds the firmware
   already running and registers the frontend and `alp0`.

No blacklist or manual `modprobe` is needed. With the out-of-tree modules on
a stock kernel, af9035 lacks this change and may claim the device first. If
`it930x` doesn't bind, blacklist `dvb_usb_af9035`.

### Checking it worked

```sh
dmesg | grep -iE 'it930x|cxd2878|alp|af9035'
ls /dev/dvb/adapter*/
ip link show alp0
```

You should see a frontend under `/dev/dvb/adapterN/` and an `alp0`
interface. `ethtool -S alp0` shows ALP protocol counters.

---

## 5. Tuning

A tune must lock the demodulator **and** have `alp0` up before any ATSC 3.0
IP traffic reaches userspace.

**atsc3-gui ([section 6](#6-player-a-atsc3-gui-and-atsc3-player-python))
does both by itself**: pick the channel and press Tune. The tools below are
for the command line and the other players.

### atsc3-zap (command line)

```sh
cd cxd28xx/utils
cc -o atsc3-zap atsc3-zap.c
sudo setcap cap_net_admin+ep ./atsc3-zap   # lets it bring alp0 up/down; redo after every rebuild

./atsc3-zap 485000000 --plp 0,1 -a 0
```

```
Usage: atsc3-zap <freq_hz> [--plp <id>[,<id>...]] [-a <adapter>] [-f <frontend>] [-r]
  --plp    PLP IDs 0-63, comma-separated for a bonded set; omit for all PLPs
  -a / -f  adapter / frontend number (default 0)
  -r       record the full TS to stdout
```

- It finds the adapter's real `alp` interface itself and brings it up **only
  after lock**, then down on exit.
- It prints a stats line (signal strength, SNR, bit errors) once when it
  locks, and again after a lock loss. After that, press Enter or Space for a
  fresh one. There's no timer, because each stats read is I²C traffic over
  the same USB link as the stream. `q` or Ctrl+C quits.
- Keep it running. Closing it releases the frontend.

**PLPs.** An ATSC 3.0 channel carries one or more Physical Layer Pipes.
Signalling (LLS) is usually on PLP 0 and the media on another. If you tune
only PLP 0 you see a trickle of LLS packets and nothing plays.

- `--plp 0,1` selects both explicitly.
- Omitting `--plp` selects auto mode. The driver reads the channel's PLP list
  from L1-Detail once locked and selects every PLP the channel carries (up to
  four, LLS PLP first).
- Don't list a PLP the channel doesn't carry. The demod rejects the whole
  selection.

### updateDVB (GUI)

updateDVB lists **ATSC3** as a delivery system for this tuner. Leave the PLP
empty to get auto-PLP, then tune. It does not raise `alp0` itself:

```sh
sudo ip link set alp0 up
```

updateDVB's spectrum scan also works on this tuner, including click-to-tune.

### Check traffic is flowing

```sh
ip link show alp0                               # LOWER_UP, no NO-CARRIER
watch -n1 cat /sys/class/net/alp0/statistics/rx_packets   # thousands per second
```

No IP address on `alp0` is needed for the players below: both capture raw.

---

## 6. Player A: atsc3-gui and atsc3-player (Python)

[majortom9/atsc3-player](https://github.com/majortom9/atsc3-player) is a
complete ATSC 3.0 and ATSC 1.0 receiver in Python with two front ends over
one package (`atsc3player/`):

- **atsc3-gui** (GTK 4): scans for channels of both standards, tunes, shows
  the programme guide, plays in mpv-ac4, serves on the LAN. No atsc3-zap
  needed.
- **atsc3-player.py** (command line): the same receiver for a tuner that is
  already locked; handy over ssh or in scripts.

What it does, beyond capture and playback:

- **Tuning** (`atsc3player/tuner.py`, ported from atsc3-zap): finds the
  ATSC 3.0 tuner by itself, whichever adapter number it has; auto or manual
  PLPs; SNR/signal on lock; brings `alp0` up after lock and down on exit.
- **Service list** from the SLT. On the tested station the SLT sits inside a
  signed LLS multi-table. Protected (DRM), app-based and ESG services are
  shown greyed out.
- **Tracks from the signalling:** each service's S-TSID and MPD say which
  transport session carries the video and each audio language, so every
  broadcast service plays, in the language you choose.
- **Internet-delivered services** (on the tested multiplex: T2 and PBTV).
  The broadcast carries only their manifest, with an https BaseURL and no
  S-TSID. The app downloads the segments from the station's server, at the
  highest quality up to 1080p, and serves them like a broadcast service.
  These are unencrypted; DRM-protected services stay unsupported.
- **Programme guide (ESG, A/332):** collected in the background from the ESG
  service. It gives station logos, now/next per service, a 72-hour guide with
  descriptions, ratings and posters, and the current programme in mpv's
  title.
- **ATSC 1.0** (`atsc1.py`, `psip.py`, `ts.py`): with `alp0` down, the
  8-VSB transport stream comes out of the DVB demux. The app reads it from
  `dvr0`, parses PAT/PMT and PSIP (MGT, TVCT/CVCT, STT, EIT, ETT), and serves
  the chosen virtual channel as one MPEG-TS at `/live.ts`, with the PAT
  rewritten to list only that program. PSIP gives the channel names,
  now/next and the guide; the PMT gives the audio languages.
- **Channel scan** (`scan.py`): every RF channel 2-36, first as ATSC 1.0
  (1.5 s to lock, then up to 4 s for the virtual channel table), then as
  ATSC 3.0 (3 s to lock, then up to 6 s for the SLT). A full scan takes about
  two minutes; on the tested market it found 12 ATSC 1.0 RF channels and one
  ATSC 3.0 multiplex, about 80 channels in all.

### Setup

Needs PyGObject with GTK 4 from the system
(`pacman -S python-gobject gtk4`, or `apt install python3-gi gir1.2-gtk-4.0`)
and an AC-4 capable mpv ([section 9](#9-ac-4-audio-ffmpeg-and-mpv)).

```sh
git clone https://github.com/majortom9/atsc3-player.git ~/atsc3-player
python3 -m venv --copies --system-site-packages ~/atsc3-gui-env
sudo setcap cap_net_raw,cap_net_admin+ep "$(readlink -f ~/atsc3-gui-env/bin/python3)"
```

- `--copies`: the venv gets its own Python binary, so the capabilities don't
  land on the system Python.
- `--system-site-packages`: the venv sees the system's PyGObject/GTK 4.
- `cap_net_raw` for capturing on `alp0`, `cap_net_admin` for bringing it up
  and down. Redo `setcap` after recreating the venv or a Python update.

mpv-ac4 is found automatically, in this order:
1. `/usr/bin/mpv-ac4` (the Raspberry Pi package)
2. `~/local/mpv-ac4/bin/mpv` with `~/local/jellyfin-ffmpeg-dev/lib` (the
   x86_64 build)
3. `mpv` on the PATH

### The GUI

```sh
cd ~/atsc3-player && ~/atsc3-gui-env/bin/python3 atsc3-gui.py
```

Or install the wrapper once and start it as plain `atsc3-gui` from
anywhere. It always runs the venv's Python (the one with the
capabilities) and warns if `setcap` has been lost:

```sh
sudo install -m 755 ~/atsc3-player/packaging/atsc3-gui /usr/local/bin/
```

It looks for the checkout in `~/atsc3-player`, then `~/atsc3-gui`, and the
venv in `~/atsc3-gui-env`; set `ATSC3_GUI_DIR` or `ATSC3_GUI_PYTHON` if
yours are elsewhere.

1. **Scan** once (about two minutes, cancellable). The result is one
   channel list of both standards, sorted by channel number, each row tagged
   ATSC 1.0 or ATSC 3.0 with its RF channel. It is saved, and a new scan
   replaces it. Every scan, even a cancelled one, also writes a report to
   `/tmp/atsc3-scan-DATE-TIME.txt` (the path is shown in the status line):
   one line per RF channel (no lock, ATSC 1.0 or ATSC 3.0, SNR and signal
   level), then what each locked one carries: channels, the ATSC 3.0 BSID
   and service types (DRM flagged), the ATSC 1.0 video and audio streams.
2. **Pick a channel.** Clicking it tunes its RF channel and standard if
   needed (taking `alp0` up for ATSC 3.0, down for ATSC 1.0);
   double-clicking or Enter also plays it. Logos and now/next appear once
   the guide has arrived: a minute or two for the ESG, seconds for PSIP.
3. **Play** opens mpv-ac4 in its own window. **Audio** switches language; on
   ATSC 1.0 mpv changes track without restarting.
4. **Tune by hand:** RF channel, standard (**Auto** uses the scan's answer,
   else tries ATSC 1.0 and then ATSC 3.0), PLPs for ATSC 3.0 (blank = auto,
   or e.g. `0,1`), **Tune**. Channels found this way join the list. When
   locked, the status line shows SNR and signal strength, re-read every two
   seconds while **Live signal** is ticked, so you can watch the effect of
   aiming the antenna. Untick it if playback stutters: each read is a burst
   of I2C traffic over the USB link that carries the stream.
5. **Serve on LAN** shows the command for other machines:
   `mpv http://TUNER-HOST:8080/video.mp4 --audio-file=...audio.mp4` for
   ATSC 3.0, `mpv http://TUNER-HOST:8080/live.ts` for ATSC 1.0.
6. **Guide:** channels, schedule and details: the ATSC 3.0 ESG plus the PSIP
   guide of each ATSC 1.0 RF channel tuned this session (PSIP only covers its
   own multiplex). **Watch**, or double-clicking what's on now, tunes to it
   and plays it.
7. **Stop tuner**, or closing the window, releases everything and takes
   `alp0` down.

Started over ssh (`ssh -X`), the GUI offers *Show video on this machine's own
screen*. Leave it ticked, so mpv opens on the tuner machine's display rather
than through the (far too slow) X forwarding.

Settings, including the scanned channel list, are kept in
`~/.config/atsc3-player/config.json`.

### The command line

```sh
P=~/atsc3-gui-env/bin/python3; cd ~/atsc3-player
$P -m atsc3player.tuner 485000000 --plp 0,1      # tune and bring alp0 up (Ctrl+C stops)
$P atsc3-player.py --list                        # services in the SLT
$P atsc3-player.py --service 5002 --lang spa     # play, Spanish audio
$P atsc3-player.py --service 5001 --serve-only   # serve on the LAN only
$P atsc3-player.py alp0 239.255.29.1 5002        # by SLS address, without the SLT
```

HTTP is on port **8080** (`--http-port`): `/video.mp4` and `/audio.mp4`. The
exact remote `mpv` command is printed at start-up.

The scan and ATSC 1.0 have command-line tools too:

```sh
$P -m atsc3player.scan                                   # scan RF 2-36
$P -m atsc3player.atsc1 581000000                        # 8-VSB: list virtual channels
$P -m atsc3player.atsc1 581000000 --channel 29.1 --lan   # serve 29.1 at /live.ts
```

### Internals

- **One capture thread** splits `alp0` traffic: LLS, the selected service's
  ROUTE session, and the ESG's ROUTE session.
- **Packets are placed by `start_offset`,** ROUTE's byte offset of each
  packet within its object. A lost packet leaves a hole in place and damages
  only the frame it falls in.
- **Objects are finalized** on a carousel restart, the LCT B flag, or a few
  seconds without new packets.
- **Only the tracks being played are stored,** and init segments are known
  by their S-TSID TOI. The cache is per running instance, under
  `$XDG_RUNTIME_DIR`, with the last ~2 minutes of segments.
- **Segment sanitizer:** a segment that doesn't start with a valid MP4 box
  is dropped; a short last `mdat` is zero-padded so a demuxer reading a pipe
  stays aligned.
- **Signalling tests:** `python3 -m tests.test_signalling` checks the SLT and
  SLS parsers against signalling recorded from a live multiplex;
  `python3 -m tests.test_psip` checks the ATSC 1.0 PAT/PMT/PSIP parsers
  against 25 s of PSI packets from a live 8-VSB multiplex.

---

## 7. Player B: libatsc3 listener (C, terminal UI)

`atsc3_listener_metrics_ncurses_httpd_isobmff` is libatsc3's live listener
with an ncurses dashboard. It shows LLS/SLT, ALC/MMTP statistics and
bandwidth, plays video locally with ffplay, and serves:

- video on **HTTP :8889**
- AC-4 audio on **HTTP :8890**

### Build

The listener builds the same way on x86_64 and on a Raspberry Pi (it was
built natively on a Pi 4 with 32-bit Arch Linux ARM). Besides the usual
libraries it needs **Bento4**'s `libap4.a`, which you build yourself.

**1. Build dependencies.**

Arch / Manjaro / Arch Linux ARM (tested):

```sh
sudo pacman -S --needed base-devel git cmake libpcap libmicrohttpd openssl pcre2 ncurses zlib
```

Ubuntu / Debian / Linux Mint (the usual package names for the same
libraries; this exact list hasn't been tested):

```sh
sudo apt install build-essential git cmake libpcap-dev libmicrohttpd-dev \
  libssl-dev libpcre2-dev libncurses-dev zlib1g-dev
```

The system libmicrohttpd and OpenSSL are used. The `libmicrohttpd` and
`openssl` folders inside libatsc3 don't need building.

**2. Get libatsc3.**

```sh
mkdir -p ~/src && cd ~/src
git clone --depth 1 https://github.com/majortom9/libatsc3.git
```

`--depth 1` skips the repository's 1.5 GB history. The submodules aren't
needed for the listener.

**3. Bento4 (`libap4.a`).** Build the Bento4 version that matches the
headers in `libatsc3/bento/include`: **`v1.5.1-628`**. Newer versions differ
(`v1.5.1-629` already changes two of those headers).

```sh
cd ~/src
git clone --depth 1 -b v1.5.1-628 https://github.com/axiomatic-systems/Bento4.git Bento4-1.5.1-628
cd Bento4-1.5.1-628 && mkdir cmakebuild && cd cmakebuild
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_POSITION_INDEPENDENT_CODE=ON \
      -DCMAKE_POLICY_VERSION_MINIMUM=3.5 ..
make -j$(nproc) ap4
cp libap4.a ~/src/libatsc3/bento/lib/
```

`CMAKE_POLICY_VERSION_MINIMUM` is needed with CMake 4, which refuses the
2019 project's old minimum version. The C++20 template warnings during the
build are harmless.

**4. Build the listener.**

```sh
cd ~/src/libatsc3/src
make -j$(nproc) tools/atsc3_listener_metrics_ncurses_httpd_isobmff
make -j$(nproc) tools/atsc3_listener_metrics_ncurses          # stats-only TUI, optional
sudo setcap cap_net_raw+ep tools/atsc3_listener_metrics_ncurses_httpd_isobmff
sudo setcap cap_net_raw+ep tools/atsc3_listener_metrics_ncurses
```

**Re-run `setcap` after every rebuild.** Linking writes a new file, and the
capability doesn't carry over.

### Run

```sh
cd libatsc3/src/tools
ATSC3_AUTOPLAY_SERVICE_ID=5002 ./atsc3_listener_metrics_ncurses_httpd_isobmff alp0
```

| Environment variable | Default | Meaning |
|---|---|---|
| `ATSC3_AUTOPLAY_SERVICE_ID` | `5001` | SLT `service_id` to play |
| `ATSC3_AUTOPLAY_TRACK_PREFIX` | `video-` | File-name prefix of the video Representation |
| `ATSC3_AUTOPLAY_AUDIO_TRACK_PREFIX` | `a0-a02_2-` | Prefix of the audio Representation; empty disables audio |
| `ATSC3_PLAYER_DISABLE` | unset | Set to anything to skip the local player: HTTP only, nothing decoded on this machine |
| `ATSC3_PLAYER_BIN` | `ffplay` | Local player to launch; anything other than `ffplay` gets the stream on stdin (`<bin> -`) |

The prefixes are station-specific. Look at the file names appearing under
`route/<service_id>/` while it runs, and pick the video one and the audio
language you want.

Optional arguments after the interface filter one flow:
`dev [dst_ip] [dst_port] [packet_id]` (`*` or `-` means any).

The status panel shows `VIDEO: READY on port 8889` and `AUDIO (AC4): READY on
port 8890` once each track's init segment has been pushed. From a cold start
this can take a couple of minutes, because it has to wait for the init
segments on the broadcast carousel.

### Keys

| Key | Action |
|---|---|
| ↑ ↓ / `k` `j` | Scroll the SLT service list one line |
| PgUp / PgDn / Space | Scroll a page |
| Home / End | Top / bottom |
| Mouse wheel | Scroll. Hold **Shift** to select text in the terminal |
| `r` | ROUTE capture mode. Then `s` sets the service ID, `a`/`v` set a manual audio/video TSI/TOI, `p` plays, `x` leaves the mode |
| `m` | MMT capture mode (same sub-keys) |
| `d` | Toggle dumping objects to disk |
| `q` / Ctrl+C | Quit |

Scrolling works inside `r`/`m` modes too, so you can browse the service list
while choosing an ID.

---

## 8. ATSC 1.0 with updateDVB

ATSC 1.0 needs no ATSC 3.0 machinery. atsc3-gui plays it too (section 6),
from the same scanned list as the ATSC 3.0 services. For the full PSIP/PID
tree, select **ATSC** (the default for this tuner) in updateDVB and tune a
channel:

- The PSIP/PID tree fills in (VCT, EIT, program PIDs).
- The bitrate readout is correct (about 19.4 Mbit/s for a full 8-VSB mux).
- Play it from updateDVB in VLC or mpv.

The driver streams the **full** TS on single-tuner boards rather than using
the bridge's hardware PID filter. With the filter, low-rate PSIP PIDs took
seconds to fill a USB transfer, and updateDVB's table parsing timed out.

Build updateDVB against the same kernel headers as the driver
(`linux-libc-dev` from the media-udl kernel), so `SYS_ATSC3` matches:

```sh
git clone https://gitlab.com/updatelee/updateDVB.git
cd updateDVB && qmake && make -j$(nproc) && ./updateDVB
```

---

## 9. AC-4 audio: ffmpeg and mpv

US ATSC 3.0 stations commonly use **Dolby AC-4** audio. Stock ffmpeg, and so
stock mpv and VLC, have no AC-4 decoder: you get video with no sound. You need
an ffmpeg with the AC-4 decoder, and an mpv built against it. This section
builds both from nothing, for a normal x86_64 PC and for a Raspberry Pi.

### Where the AC-4 decoder comes from

| Piece | What it is | Where it lives |
|---|---|---|
| Patch `0054-add-ac4-decoder-for-atsc-3-0.patch` | The AC-4 decoder itself, from the Jellyfin project | `debian/patches/` of [jellyfin/jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg), tag `v8.1.2-5` |
| Patches `0101-ac4dec-reject-damaged-frames-instead-of-asserting.patch` and `0102-ac4dec-reset-decoder-on-errors-and-out-of-range-output.patch` | Our fixes, see below | Added to that series in the fork below; also in `packaging/patches/` of [atsc3-player](https://github.com/majortom9/atsc3-player) |
| [majortom9/jellyfin-ffmpeg](https://github.com/majortom9/jellyfin-ffmpeg), branch `atsc3-ac4` | jellyfin-ffmpeg `v8.1.2-5` with 0101 and 0102 appended to `debian/patches/series`: the full patch series, 0054, 0101 and 0102 included, ready to apply | **Use this on x86_64** |
| [majortom9/rpi-ffmpeg](https://github.com/majortom9/rpi-ffmpeg), branch `ac4` | Raspberry Pi's ffmpeg fork (`test/8.1.2/main`, which drives the Pi 4's HEVC hardware decoder) with 0054, 0101 and 0102 already applied as commits | **Use this on a Raspberry Pi** |

Both are ffmpeg 8.1.2. Everything is installed **next to** your system
ffmpeg, never over it. Your distribution's ffmpeg keeps serving everything
else (browsers, other players), and nothing else is affected.

**Patch 0101: don't abort on damaged frames.** The AC-4 decoder uses hard
assertions (`ASSERT_LEVEL 2`) that kill the whole player with SIGABRT when a
frame is damaged. Over-the-air reception always delivers the occasional
damaged frame, so without 0101 mpv crashes sooner or later. With it:

- a reserved `frame_rate_index` → `AVERROR_INVALIDDATA` (that frame is dropped)
- an out-of-range `max_sfb` → that channel is silent for that frame

**Patch 0102: recover instead of buzzing.** A damaged frame that still
parses can leave huge values in the state the decoder carries from frame to
frame. Without 0102, every later frame then decodes to full-scale noise: a
loud, permanent buzz until the player is restarted. With it:

- on any decode error the decoder resets to exactly a freshly opened one and
  resumes at the next AC-4 I-frame (every 2 seconds on the tested station),
  so a damaged frame costs about a second of silence
- a frame that decodes to NaN or to more than 32× full scale is treated as
  an error, never output

mpv then logs `Error decoding audio`, `Invalid audio PTS` and an A/V-desync
warning once, and plays on normally.

### x86_64 (Ubuntu, Linux Mint, Arch, Manjaro)

Everything goes into `~/local`: nothing needs root except installing the
build dependencies. `atsc3-player.py` looks for exactly these two paths:

- `~/local/jellyfin-ffmpeg-dev` (ffmpeg)
- `~/local/mpv-ac4` (mpv)

**1. Build dependencies.**

Ubuntu 24.04 / Linux Mint 22 (Debian uses the same package names, but that list hasn't been tested there):

```sh
sudo apt install build-essential git nasm pkg-config meson ninja-build \
  libplacebo-dev libass-dev libdrm-dev libegl-dev libegl1-mesa-dev libgl-dev \
  libgbm-dev libwayland-dev wayland-protocols libxkbcommon-dev libx11-dev \
  libxext-dev libxinerama-dev libxpresent-dev libxrandr-dev libxss-dev \
  libxv-dev libvulkan-dev libva-dev libvdpau-dev libpulse-dev libasound2-dev \
  libpipewire-0.3-dev liblcms2-dev libjpeg-dev zlib1g-dev libuchardet-dev \
  libarchive-dev libbluray-dev libdvdnav-dev libcdio-paranoia-dev \
  librubberband-dev libzimg-dev libsdl2-dev libsixel-dev libmujs-dev
```

(This is the list from a working Linux Mint 22 build. mpv 0.40 needs meson
1.3 or newer; Mint 22's package is 1.3.2.)

Arch / Manjaro:

```sh
sudo pacman -S --needed base-devel git nasm meson ninja wayland-protocols vulkan-headers mpv
```

Installing the distribution's `mpv` is the easy way to get every library mpv
links against, headers included. The build below doesn't use it or change it.

**2. ffmpeg with AC-4.**

```sh
mkdir -p ~/src && cd ~/src
git clone -b atsc3-ac4 --depth 1 https://github.com/majortom9/jellyfin-ffmpeg.git
cd jellyfin-ffmpeg

# apply the whole jellyfin patch series (0054, 0101 and 0102 included), in order
while read -r p; do
  case "$p" in ''|\#*) continue ;; esac
  patch -Np1 -i "debian/patches/$p" || break
done < debian/patches/series
ls libavcodec/ac4dec.c          # present = the AC-4 decoder is in

./configure --prefix=$HOME/local/jellyfin-ffmpeg-dev \
  --enable-shared --disable-static \
  --enable-gpl --enable-version3 --disable-doc --disable-debug \
  --extra-ldflags="-Wl,-rpath,$HOME/local/jellyfin-ffmpeg-dev/lib"
make -j$(nproc) && make install

~/local/jellyfin-ffmpeg-dev/bin/ffmpeg -hide_banner -decoders | grep ac4
```

The last line should print `A....D ac4  AC-4`. Configure autodetects the
libraries installed in step 1 (VA-API and so on) and skips what's missing.
The `rpath` lets programs find these libraries without `LD_LIBRARY_PATH`.

**3. mpv against it.**

```sh
cd ~/src
git clone -b v0.40.0 --depth 1 https://github.com/mpv-player/mpv.git mpv-ac4
cd mpv-ac4
PKG_CONFIG_PATH=$HOME/local/jellyfin-ffmpeg-dev/lib/pkgconfig \
LDFLAGS="-Wl,-rpath,$HOME/local/jellyfin-ffmpeg-dev/lib" \
  meson setup build --prefix=$HOME/local/mpv-ac4
meson compile -C build && meson install -C build

ldd ~/local/mpv-ac4/bin/mpv | grep avcodec     # must point into ~/local/jellyfin-ffmpeg-dev
```

`PKG_CONFIG_PATH` makes meson pick up this ffmpeg instead of the system's.
If the `ldd` line shows `/usr/lib…`, it built against the wrong one: delete
`build/` and run the `meson setup` line again exactly as shown.

v0.40.0 is the version tested on x86_64 with this ffmpeg.

**4. Try it.** With a player serving on the tuner host
([section 10](#10-watching-from-another-machine)):

```sh
~/local/mpv-ac4/bin/mpv http://TUNER-HOST:8889/ --audio-file=http://TUNER-HOST:8890/
```

The terminal shows `Audio --aid=1 (ac4 …)` and no `Assertion` crash.

### Raspberry Pi (Arch Linux ARM, 32-bit armv7h)

On a Pi 4, use the `rpi-ffmpeg` fork. It decodes the broadcast's HEVC Main 10
video on the Pi's hardware decoder (`rpi-hevc-dec`), and AC-4 in software.
Measured on a Pi 4 with the tested 720p60 channel:

| | Software HEVC | Hardware HEVC (`--hwdec=drm`) |
|---|---|---|
| Decode speed | 77 fps (1.28× real time) | 102 fps (1.7×) |
| CPU | ~3 of 4 cores | ~1 core |

A Pi 3B has no HEVC hardware and can't decode 720p60 HEVC in software. Use a
Pi 3B as a tuner and server only ([section 10](#10-watching-from-another-machine),
*Serve only*).

**Check the userland first.** These packages are for 32-bit (`armv7h`)
userspace. A Pi 4 can run a 64-bit kernel with 32-bit userspace, so check
pacman, not `uname`:

```sh
pacman-conf Architecture        # must list armv7h
```

The recipes are in the atsc3-player repo, under
[`packaging/rpi/`](https://github.com/majortom9/atsc3-player/tree/master/packaging/rpi):

| File | Purpose |
|---|---|
| `rpi-ffmpeg-ac4/PKGBUILD` | rpi-ffmpeg + AC-4 → `/usr/lib/rpi-ffmpeg-ac4` |
| `rpi-ffmpeg-ac4/make-sysroot.sh` | Copies libdrm/libudev from a Pi (cross builds only) |
| `mpv-ac4/PKGBUILD` | mpv 0.41.0 against it → `/usr/lib/mpv-ac4`, command `mpv-ac4` |
| `makepkg-armv7h`, `makepkg-armv7h.conf` | makepkg wrapper for cross-compiling on x86_64 |

**1. rpi-ffmpeg-ac4.** Build it on the Pi itself, or much faster on an x86_64
Arch/Manjaro PC. Both produce the same package.

*On the Pi (nothing else needed, but slow):*

```sh
sudo pacman -S --needed base-devel git pkgconf libdrm systemd-libs
git clone https://github.com/majortom9/atsc3-player.git
cd atsc3-player/packaging/rpi/rpi-ffmpeg-ac4
makepkg -si
```

*Cross-compiling on x86_64 Arch/Manjaro:*

Get the 32-bit ARM Linux toolchain into `/opt`. Its glibc (2.42) must not be
newer than the Pi's; check on the Pi with `ldd --version`.

```sh
cd /tmp
f=arm-gnu-toolchain-15.2.rel1-x86_64-arm-none-linux-gnueabihf.tar.xz
u=https://developer.arm.com/-/media/Files/downloads/gnu/15.2.rel1/binrel
curl -LO $u/$f && curl -LO $u/$f.sha256asc
sha256sum -c $f.sha256asc
sudo tar -xf $f -C /opt
```

A bare-metal `arm-none-eabi` toolchain, like the one used for Pi kernels,
**cannot** build this: it has no glibc.

Then build and copy the package over:

```sh
sudo pacman -S --needed base-devel git pkgconf
git clone https://github.com/majortom9/atsc3-player.git
cd atsc3-player/packaging/rpi/rpi-ffmpeg-ac4
./make-sysroot.sh USER@PI-HOST      # copies libdrm + libudev from the Pi
../makepkg-armv7h -f
scp rpi-ffmpeg-ac4-*-armv7h.pkg.tar.zst USER@PI-HOST:
ssh USER@PI-HOST 'sudo pacman -U ~/rpi-ffmpeg-ac4-*-armv7h.pkg.tar.zst'
```

Check it on the Pi:

```sh
/usr/lib/rpi-ffmpeg-ac4/bin/ffmpeg -hide_banner -decoders | grep -E ' ac4 | hevc '
/usr/lib/rpi-ffmpeg-ac4/bin/ffmpeg -hide_banner -hwaccels      # lists drm
```

**2. mpv-ac4, on the Pi.** mpv needs the Pi's own display, GPU and audio
libraries, so build it on the Pi. Installing the distribution's `mpv` pulls
all of them in:

```sh
sudo pacman -S --needed base-devel git meson ninja python wayland-protocols vulkan-headers mpv
cd atsc3-player/packaging/rpi/mpv-ac4
makepkg -si
```

The PKGBUILD stops with an error if mpv linked the system ffmpeg instead of
`rpi-ffmpeg-ac4`. It also turns off `caca` and `sndio`, which mpv would
otherwise pick up if they happen to be installed.

The package ships its own defaults in `/usr/lib/mpv-ac4/etc/mpv/mpv.conf`.
Only `mpv-ac4` reads that file, and `~/.config/mpv` still overrides it:

```
vo=gpu
hwdec=drm
profile=fast
```

Why each one matters on a Pi 4:

- **`vo=gpu`, not the default `gpu-next`.** With `gpu-next` (libplacebo),
  mpv leaks a GPU fence file descriptor (`anon_inode:sync_file`) for frames
  on this setup (Mesa V3D, X11). After about 75 seconds it hits the 1024
  open-file limit, logs `Failed to duplicate dmabuf fd: Too many open files`,
  and most frames fail to render. `gpu` doesn't leak.
- **`hwdec=drm`** uses `rpi-hevc-dec` via rpi-ffmpeg. The decoder threads
  stay at a few percent of CPU.
- **`profile=fast`** uses bilinear scaling. The default high-quality
  scalers are too heavy for the V3D GPU with 10-bit 720p60.

**3. Try it.** On the Pi's own desktop (X11 forwarding over ssh is far too
slow for 60 fps video):

```sh
mpv-ac4 http://TUNER-HOST:8889/ --audio-file=http://TUNER-HOST:8890/
```

The terminal should say `Using hardware decoding (drm)`, `VO: [gpu]` and
`AO: [pipewire]` (or `[pulse]`). If you get sound but no picture, use
`--hwdec=drm-copy`. It copies each frame back to normal memory, which costs
about one core, but works with any display setup.

**What to expect.** Measured on a Pi 4 (MATE desktop, 1920×1080 monitor at
60 Hz), with 720p59.94 HEVC Main 10:

| Picture size | Compositing on | Compositing off |
|---|---|---|
| 1280×720 window (native size) | ~60 fps, smooth | 60 fps, no drops |
| 1920×1080 fullscreen | ~29 fps | ~52 fps, still visibly uneven |

So:

- **Watch at native size** for smooth playback. Don't set `autofit-smaller`
  in your mpv config: it enlarges the 720p window and brings the drops back.
- **Turn the window manager's compositing off.** On MATE:
  `gsettings set org.mate.Marco.general compositing-manager false`.
- Full screen doesn't reach a steady 60 fps on a Pi 4 under X11. Switching
  the monitor itself to 720p (`xrandr --output HDMI-1 --mode 1280x720`), so
  the monitor does the scaling, may help but hasn't been tested.
- mpv's `I` key (stats overlay) shows dropped frames. `--input-ipc-server`
  plus `--log-file` let you read the counters and logs from another machine.

If sound goes to the headphone jack instead of the monitor, pick the HDMI
output in the desktop's sound settings, or run
`pactl set-default-sink alsa_output.platform-fef00700.hdmi.hdmi-stereo`.

### Notes

- mpv may report the AC-4 output rate as 46034 Hz. That's expected (1920
  samples per frame at 23.976 frames/s), not a bug.
- VLC has no AC-4 decoder. It plays the video with no sound.

---

## 10. Watching from another machine

Start either player on the tuner host, then on any LAN machine with the AC-4
capable mpv:

```sh
# atsc3-player.py / atsc3-gui, ATSC 3.0
mpv http://TUNER-HOST:8080/video.mp4 --audio-file=http://TUNER-HOST:8080/audio.mp4

# atsc3-gui, ATSC 1.0 (one MPEG-TS with every audio track; --alang=spa picks Spanish)
mpv http://TUNER-HOST:8080/live.ts

# libatsc3 listener
mpv http://TUNER-HOST:8889/ --audio-file=http://TUNER-HOST:8890/
```

Open the ports in the tuner host's firewall if it has one. Each stream is a
live fragmented MP4 (or, for ATSC 1.0, a live MPEG-TS), so seeking is not
supported. Joining starts at the
current segment.

**Serve only.** When nobody watches on the tuner host itself (for example a
Raspberry Pi at the antenna), stop it decoding anything:

```sh
python atsc3-player.py --service 5002 --serve-only
ATSC3_PLAYER_DISABLE=1 ATSC3_AUTOPLAY_SERVICE_ID=5002 ./atsc3_listener_metrics_ncurses_httpd_isobmff alp0
```

In atsc3-gui, the same is **Serve on LAN** without pressing Play. The tuner
host then only captures, reassembles and serves. All HEVC and AC-4 decoding
happens in mpv on the viewing machine. For internet-delivered services, the
tuner host also downloads the video (about 7-8 Mbit/s at 1080p) and passes
it on.

---

## 11. How ATSC 3.0 delivery works here

1. **Physical layer → ALP.** The CXD2878 outputs ATSC 3.0 baseband packets
   wrapped in MPEG-TS ("ALP-div-TS", a CXD2878-specific 3-byte header).
   `cxd2878.ko` strips that and passes complete ALP packets to `alp.ko`.
2. **ALP → IP.** `alp.ko` implements A/330: single, segmented and
   concatenated packets, header extensions. It delivers the IPv4 payloads to
   the network stack via `netif_rx` on `alp0` (raw IP, no ARP).
3. **LLS.** Low Level Signalling arrives on `224.0.23.60:4937`. Its **SLT**
   (Service List Table) lists every service: `service_id`, major.minor
   channel, name, category (linear A/V, app-based, ESG), and the multicast
   address of each service's signalling (SLS).
4. **SLS.** For a ROUTE service, the SLS session (TSI 0) carries the USBD,
   S-TSID and DASH MPD. Some stations sign it (A/360
   `multipart/signed`). The S-TSID maps each media component to a ROUTE
   transport session (TSI).
5. **ROUTE/LCT/ALC.** Media objects (init segments and DASH media segments)
   arrive as LCT packets per TSI/TOI. They are reassembled into files. Init
   segments repeat on a carousel.
6. **Playback.** An init segment plus the stream of media segments forms a
   fragmented MP4 that mpv/ffplay play directly, video and audio as separate
   tracks.

Some of the services in the tested multiplex's SLT (485 MHz, 10 services in all):
`5001 WNYO 49.1`, `5002 WUTV 29.1`, `5004 WGRZ 2.1`, `5005 ESG`,
`5006 T2 29.10`, `5007 WIVB 4.1`, `5009 PBTV 29.11`, `5010 GMLOOP 29.20`
(app-based), `5011 ROXi 29.21` (app-based).

---

## 12. What was changed, and why

### Driver (cxd28xx / media-udl)

| Change | Why |
|---|---|
| GTMEDIA USB ID `048d:9306` | The GTMEDIA-branded unit wasn't recognized |
| Dropped the `SYS_ATSC3 35` compat shim | `#ifndef` can't see an enum; the shim always overrode the kernel's real value, and every ATSC 3.0 tune was rejected |
| 6 MHz default bandwidth for ATSC 3.0 | Tools that send no bandwidth (updateDVB) indexed a table with a negative index → kernel oops that also wedged the I²C lock |
| Real auto-PLP | The hardware "auto" mode only works on single-PLP channels, so it delivered PLP 0 (signalling) only. Now the driver reads L1-Detail and selects the carried PLPs |
| Multi-PLP `stream_id` (one PLP ID per byte) | Enables `--plp 0,1` |
| Spectrum scan (`FE_GET_SPECTRUM_SCAN`) | Spectrum plot and click-to-tune in updateDVB |
| Restore the ALP feed when the frontend wakes | Frontend sleep dropped the feed; a GUI that reopens the frontend while `alp0` is up got no data |
| Full TS on single-tuner boards; drain stale FIFO on stream start | Fixed PSIP parse timeouts and inflated bitrate readouts |
| af9035 declines `048d:9306` with no Si2168 (media-udl) | Lets both drivers coexist on the shared ID |
| cxd2878 warning cleanup (media-udl) | Fixed real bugs the warnings hid, e.g. an operator-precedence error in the ATSC 1.0 status check |
| Log each ATSC 3.0 PLP's modulation, code rate and FEC type on lock | See at a glance what the station sends, e.g. `ATSC3 PLP 0: 16QAM-NUC, code rate 9/15, BCH+LDPC 64K` (signalling) and `PLP 1: 256QAM-NUC, code rate 11/15` (the TV services); printed once per lock and again after a relock |
| `alp.c`: count the 5-byte signalling information header of link-layer signalling packets (A/330 §5.3) | Every LMT (several a second) was framed 5 bytes short, so the parser lost sync until the next start-of-packet pointer and sometimes swallowed the IP packet after it: about 9 IP packets a minute across the multiplex (SLT and service media), with clean RF and USB. After the fix: 0 framing errors and no lost packets |

### libatsc3

- LLS/ROUTE crash and object-leak fixes; statistics and endpoint state in the UI.
- Accept signed SLS when signature verification is disabled but no
  CertificationData is available. Previously every SLS, and so every media
  object, was dropped on stations that sign.
- The route file watcher no longer stalls when no HTTP client is connected.
- A second HTTP output for audio (`:8890`), with track prefixes set by
  environment variables.
- Scrollable SLT/service list with a scroll bar in both TUIs.

### jellyfin-ffmpeg

- Patches 0101 and 0102, see [section 9](#9-ac-4-audio-ffmpeg-and-mpv).

### updateDVB

- `SYS_ATSC3` in the delivery-system list and `isATSC()`. The latter fixed
  the RF channel lookup when tuning ATSC 3.0.

---

## 13. Troubleshooting

| Symptom | Check |
|---|---|
| No `alp0`, no adapter | `dmesg`: firmware missing? Another driver bound the device (`lsusb -t` shows the driver)? |
| Real lock but no data at all | Look at USB topology (`lsusb -t`, dmesg) before the driver. A marginal hub or port can deliver lock but no stream |
| Only a few packets per second on `alp0` | Only the signalling PLP is selected. Tune with `--plp 0,1` or leave PLP unset for auto |
| `alp0` shows `NO-CARRIER` | Not locked, or the interface is down. With updateDVB, `sudo ip link set alp0 up` |
| "Raw sockets require root privileges or setcap" | `setcap` missing. It's lost on every rebuild or venv recreate |
| atsc3-gui: "Locked, but can't bring the ALP interface up: [Errno 1] Operation not permitted" | The GUI was started with a Python that lacks `cap_net_admin`: usually plain `python3` instead of `~/atsc3-gui-env/bin/python3`. Use the `atsc3-gui` wrapper. If `getcap` shows the capabilities but it still fails, check for a `nosuid` mount (`findmnt -T ~/atsc3-gui-env`) or `NoNewPrivs: 1` in `/proc/self/status` |
| Listener stuck at "waiting for init" | Init segments come on a carousel; allow a couple of minutes. Check `ATSC3_AUTOPLAY_SERVICE_ID` and the track prefixes match files under `route/<id>/` |
| mpv aborts with `Assertion ... ac4dec.c` | The decoder lacks patch 0101 |
| Audio turns into a loud, constant buzz after some minutes | The decoder lacks patch 0102; restarting mpv clears it until the next damaged frame |
| Video, no audio | The player has no AC-4 decoder (VLC, stock ffmpeg) |
| `rmmod` hangs | A process still holds the frontend (`atsc3-zap`, updateDVB, a player). Close it first |
| ATSC 3.0 tune rejected: "Delivery system N not supported" | The tool and the kernel disagree on `SYS_ATSC3`. Rebuild the tool against the running kernel's headers |

---

## 14. Known limitations

- **DRM-protected (A3SA) channels are not supported.** Use a licensed
  receiver for those. Unencrypted channels play fine.
- Signed SLS is accepted **unverified**. Long ALP packets carrying LLS
  CertificationData arrive truncated, so the signature chain can't be built.
- Until the `alp.c` signalling-header fix (section 12), about one service
  packet a minute was lost inside the driver. With the fix, a 6-minute test
  lost none. If packets are still lost (weak signal, an older driver), both
  players keep going: a damaged audio frame costs about a second of silence
  with patch 0102, and a damaged video frame a brief glitch.
- Only ROUTE/DASH has been exercised live. The tested market is ROUTE-only;
  the MMT code paths exist but are untested here.
- updateDVB: terrestrial spectrum scans use the per-channel path rather than
  the driver's sweep (a leftover point-count check). After TS parsing
  finishes, the displayed bitrate can creep upward; still being
  investigated.
- atsc3-gui: services whose components are on a second ROUTE session, and
  MMT services, aren't supported yet (none on the tested multiplex). With two
  ATSC 3.0 tuners plugged in, the first one is used.
- atsc3-gui, ATSC 1.0: Huffman-compressed PSIP text (A/65 Annex C, rare in
  practice) shows as blank titles. The PSIP guide of an RF channel is only
  known after tuning it, and only for the current session. The scan covers
  US RF channels 2-36.
- Raspberry Pi: the in-tree it930x stack is in the rpi72 kernel packages
  (Pi 4 and Pi 3B). On a Pi 4 it's tested with the tuner (2026-09-29): the
  af9035 → it930x hand-off, `atsc3-zap` and the listener serving to mpv on
  another machine, with 0 ALC parse errors. The Pi 3B kernel is built but
  hasn't been tested with the tuner. Watching on the Pi itself needs an
  AC-4 capable ffmpeg and mpv built for it; the Pi-at-the-antenna,
  serve-only setup needs neither.
- Raspberry Pi 4 local playback works (hardware HEVC + AC-4, confirmed
  2026-09-29), but only native-size 720p is smooth. Fullscreen 1080p under
  X11 tops out around 52 fps with compositing off. mpv's `gpu-next` output
  leaks fence descriptors on this setup, so use `vo=gpu` (the mpv-ac4
  package's default).

---

## 15. Credits and licensing

- **koreapyj** (Yoonji Park): the original cxd28xx driver, `alp.ko` and
  `atsc3-zap`, GPL-2.0. atsc3-player's tuner module ports atsc3-zap's
  tuning logic, so atsc3-player is GPL-2.0-only as well.
- **Jason Justman** and contributors: libatsc3; **kansonkong**: the fork this
  one is based on.
- **Jellyfin** team: jellyfin-ffmpeg and its AC-4 decoder.
- **updatelee**: updateDVB.
- Sony's CXD6801 vendor SDK sources were used as a reference for register
  sequences, such as PLP selection.

Each repository keeps its upstream license. The vendor Android app, its
libraries and the extracted firmware are the vendor's property and are not
redistributed.
