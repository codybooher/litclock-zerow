# Raspberry Pi Zero W (32-bit ARMv6) Port — Changes & Wheel Verification

This document records the changes made to build and flash LitClock for an original **Raspberry Pi Zero W** (32-bit single-core ARMv6 / BCM2835, 512 MB RAM) for personal use, replacing the upstream 64-bit (`arm64` / Pi Zero 2 W) image target.

---

## 1. Python Wheel Verification (`cp311` / `armv6l` on Debian Bookworm)

All non-apt packages in `requirements.txt` (excluding the GPIO/SPI packages provided by apt via `requirements-apt.txt`) were verified directly against the live `piwheels.org` JSON API and `pypi.org` for Raspberry Pi OS Bookworm (Python 3.11, `linux_armv6l`).

### Pure-Python packages (`py3-none-any` on PyPI)
`astral==3.2`, `blinker==1.9.0`, `certifi==2026.10.19`, `charset-normalizer==3.4.7`, `click==8.3.3`, `flask==3.1.3`, `flatbuffers==25.12.19`, `idna==3.15`, `itsdangerous==2.2.0`, `jinja2==3.1.6`, `pycparser==3.0`, `qrcode==8.2`, `requests==2.34.2`, `timezonefinder-data==1.2026.3`, `urllib3==2.8.0`, `waitress==3.0.2`, `werkzeug==3.1.9`.

### Binary / native-extension packages (verified on `piwheels.org` + `pypi.org`)

| Package | `piwheels.org` `cp311` wheel | `armv6l` == `armv7l` SHA256? | PyPI `linux_armv7l` wheel? | `piwheels` runtime `apt_dependencies` |
|---|---|---|---|---|
| `cffi==2.0.0` | `cffi-2.0.0-cp311-cp311-linux_armv6l.whl` | Yes (`004123cb9fc6283f…`) | None | `[]` |
| `freetype-py==2.5.1` | `freetype_py-2.5.1-py3-none-any.whl` | N/A (pure Python wrapper) | None | `[]` (uses system `libfreetype6`) |
| `h3==4.4.2` | `h3-4.4.2-cp311-cp311-linux_armv6l.whl` | Yes (`d34ae6fc1a13af5a…`) | None | `[]` |
| `markupsafe==3.0.3` | `markupsafe-3.0.3-cp311-cp311-linux_armv6l.whl` | Yes (`41e984d07c913c0b…`) | None | `[]` |
| `numpy==2.4.5` | `numpy-2.4.5-cp311-cp311-linux_armv6l.whl` | Yes (`75f007a6edbb902c…`) | None | **`libgfortran5`**, **`libopenblas0-pthread`** |
| `pillow==13.0.0` | `pillow-13.0.0-cp311-cp311-linux_armv6l.whl` | Yes (`49eb06898ec42888…`) | None | `liblcms2-2`, `libopenjp2-7`, `libwebpdemux2`, `libwebpmux3` (already pulled in by `-dev` packages in `00-packages`) |
| `timezonefinder==8.3.0` | `timezonefinder-8.3.0-cp311-cp311-linux_armv6l.whl` | Yes (`589cfe1af972ae56…`) | None | `[]` |

### Key findings from verification
1. **No packages are missing `armv6l` wheels.** Every pinned package in `requirements.txt` installs from pre-built wheels on Bookworm 32-bit without needing `gcc` on the Pi.
2. **QEMU `armv7l` builds are safe from `SIGILL`.** Because PyPI publishes zero `linux_armv7l` wheels for these 7 packages, `pip` inside `pi-gen`'s `qemu-arm-static` chroot always pulls from `piwheels.org`, where every `armv7l` wheel is byte-identical to the `armv6l` wheel (built with Raspbian armhf's `-march=armv6+fp` toolchain).
3. **Missing apt runtime libraries for `numpy` (fixed).** On `arm64`, `numpy==2.4.5` came from PyPI's `manylinux_aarch64` wheel which bundles OpenBLAS/gfortran. On `armv6l`, `piwheels.org`'s `numpy` wheel dynamically links Bookworm's **`libopenblas0-pthread`** and **`libgfortran5`**, which were not installed in `pi-gen/stage3/00-install-deps/`. Without them, `import numpy` / `import timezonefinder` fails at runtime with `libopenblas.so.0: cannot open shared object file`.
4. **`freetype-py` and runtime rendering.** On `armv6l`, `freetype-py==2.5.1` is `py3-none-any` and binds Debian Bookworm's system `libfreetype6` (2.12.1) rather than a bundled FreeType 2.13.2. If `tools/validate_measurement.py check --stamp` fails due to FreeType hinting differences, it is non-fatal by design and LitClock serves the pre-rendered PNG quote corpus instead.

---

## 2. Summary of Changes Made

### 32-bit OS Image Target (`armhf` / ARMv6+VFP2)
- **`pi-gen/build.sh`**: Switched `PI_GEN_TAG` from `2025-05-06-raspios-bookworm-arm64` to `2025-05-06-raspios-bookworm-armhf`.
- **`.github/workflows/build-image.yml`**: Switched `PIGEN_TAG` to `2025-05-06-raspios-bookworm-armhf`, updated `PIGEN_SHA` to `b9f63ee11b79aca73cde356babd2e1139a31c3c6` (verified via `git ls-remote`), and added an upstream `kapoorankush/litclock` fallback to the `litclock-images-vN` pre-flight check so builds run cleanly on a fork.
- **`pi-gen/stage3/01-setup-app/00-run.sh`**: Updated `/etc/pip.conf` comment from `aarch64` to `armv6l/armhf`.

### Piwheels Runtime Shared Libraries & Smoke Test
- **`pi-gen/stage3/00-install-deps/00-packages`** & **`pi-gen/stage3/00-install-deps/01-run.sh`**: Added `libopenblas0-pthread` and `libgfortran5` for `piwheels.org`'s `numpy==2.4.5` wheel.
- **`pi-gen/stage3/04-finalize/00-run.sh`**: Added `libopenblas0-pthread` and `libgfortran5` to `apt-mark manual` so build-dependency purging cannot auto-remove them.
- **`pi-gen/stage3/05-smoke-test/00-run.sh`**: Expanded the in-chroot venv import smoke test to explicitly import `cffi`, `freetype`, `h3`, and `numpy` so any missing shared library fails loudly during the image build.

### Single-Core ARMv6 Paint Timeout Headroom
- **`scripts/boot-splash.sh`**: Widened `eink_display.py` timeout from `20` to `40` seconds for early-boot single-core CPU contention.
- **`systemd/litclock-splash.service`**: Widened `TimeoutStartSec` from `45` to `60`.
- **`scripts/shutdown-splash.sh`**: Widened `eink_display.py` timeout from `20` to `35` seconds (both primary and `--farewell` fallback calls).
- **`systemd/litclock-shutdown.service`**: Widened `TimeoutStopSec` from `30` to `45` (keeps `paint_budget > inner_timeout` and `predecessor_stop_sum <= paint_budget`).
- **`scripts/first-boot.sh`**: Widened all four `eink_display.py` paint timeouts (`status`, `hotspot`, `qr`) from `20` to `40` seconds.
- **`tests/test_splash_scripts.py`**: Updated `TestBootSplash.test_uses_timeout_wrapper` from `timeout 20` to `timeout 40`.

---

## 3. Building, Flashing & Personal-Use Notes

### Build locally with Docker
```bash
./pi-gen/build.sh
```
The built `.img` (and `.zip`) will be placed in `pi-gen/work/pi-gen/deploy/`. Flash it to a microSD card with Raspberry Pi Imager, balenaEtcher, or `dd`.

### Optional tuning on the Pi Zero W
1. **Disable upstream auto-updates (recommended for a personal fork):** `litclock-update.timer` resets `/home/pi/litclock` to upstream `kapoorankush/litclock` release tags, which would overwrite the widened splash timeouts in `scripts/` and `systemd/`. To keep your local modifications:
   ```bash
   sudo systemctl disable --now litclock-update.timer
   sudo systemctl mask litclock-update.service
   ```
2. **Minute-boundary timing:** `litclock.timer` fires at `:56` with `RENDER_LEAD_S=4`. If the single-core Zero W finishes painting slightly after `:00`, you can tune `LITCLOCK_RENDER_LEAD_S` in `/home/pi/litclock/env.sh` (or leave it as-is if a few seconds past `:00` is fine).
