# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Buildroot 2026.05.2 plus a custom configuration for the STM32MP157A-DK1 board: systemd, Weston on HDMI, Qt6/QML, and a home automation dashboard reading a BME280 sensor. Nearly everything is unmodified upstream; the project-specific parts are:

- `configs/my_stm32mp157a_dk1_defconfig`
- `board/my_dk1/` (kernel fragments, device tree, rootfs overlay)

Upstream Buildroot was imported in one large commit, so `git log`/`git blame` say nothing useful about upstream files. Prefer changing the two locations above over editing upstream `package/`, `board/stmicroelectronics/`, etc.

## Build commands

```sh
make my_stm32mp157a_dk1_defconfig   # load the config into .config
make                                # full build -> output/images/sdcard.img
utils/brmake                        # same, but only ">>>" lines on stdout, full log in br.log
make menuconfig                     # Buildroot options
make linux-menuconfig               # kernel options (persist changes in a fragment, see below)
make savedefconfig                  # write .config back to the file named by BR2_DEFCONFIG
make help                           # all targets
```

- A build from scratch compiles Qt6, Mesa, the kernel and more, and is long. Do not run `make clean` casually.
- Do not pass `-j` to the top-level `make`: `BR2_PER_PACKAGE_DIRECTORIES` is off, so package order is serial. Parallelism within a package comes from `BR2_JLEVEL`.
- `.config` is git-ignored and `BR2_DEFCONFIG` in it is an absolute path. A `.config` copied from another tree makes `savedefconfig` overwrite the defconfig in *that* tree; run `make my_stm32mp157a_dk1_defconfig` here first.

Buildroot does not detect most changes; rebuild the affected part explicitly:

| Changed | Run |
|---|---|
| `board/my_dk1/overlay/` | `make` (overlay is re-copied each time; files deleted from the overlay remain in `output/target`) |
| `board/my_dk1/*.dts` | `make linux-rebuild all` |
| `board/my_dk1/linux-*.fragment` | `make linux-reconfigure all` |
| One package | `make <pkg>-rebuild all`, or `make <pkg>-dirclean all` to start it over |
| Toolchain/arch options, or deselecting a package | `make clean all` |

Write the image to a microSD card with `sudo dd if=output/images/sdcard.img of=/dev/sdX`. The serial console is on CN11 (`/dev/ttyACM0`).

## Lint and tests

```sh
utils/check-package <files>         # style check; needs python-magic, flake8, shellcheck
make check-package                  # whole tree, as committed in HEAD
utils/docker-run make check-package # same, in the Buildroot CI container (has all dependencies)
python3 -m pytest -v utils/checkpackagelib/ utils/checksymbolslib/

# Runtime tests: build an image and boot it in QEMU (needs nose2, pexpect)
support/testing/run-tests -l
support/testing/run-tests -d dl -o output_test tests.package.test_weston.TestWeston
```

These are upstream's tests. Nothing tests the my_dk1 configuration itself; that is verified by building and booting the board.

## How the board configuration fits together

**Boot chain**: TF-A (`tf-a-stm32mp157a-dk1.stm32`, written twice as fsbl1/fsbl2) → `fip.bin` (contains U-Boot) → `/boot/extlinux/extlinux.conf` in the rootfs → zImage + DTB from `/boot`. The GPT image is assembled by `board/stmicroelectronics/common/stm32mp1xx/post-image.sh`, which derives the TF-A file name from `DTB_FILE_NAME` in the defconfig. The kernel command line hardcodes `root=/dev/mmcblk0p4`, so partition order in `genimage.cfg.template` matters.

**Layering**: the upstream DK1 files come first and `board/my_dk1` goes on top.
- Overlays: `board/stmicroelectronics/stm32mp157a-dk1/overlay/`, then `board/my_dk1/overlay/`, which replaces `extlinux.conf` to select the custom DTB.
- Kernel config: the upstream `linux.config` plus `linux-graphics.fragment` and `linux-sensors.fragment`.
- Device tree: `stm32mp157a-dk1-sensors.dts` includes the in-kernel `st/stm32mp157a-dk1.dts` and enables I2C5 with the BME280 at 0x76. Renaming it means updating both the defconfig and `extlinux.conf`. U-Boot and TF-A use the stock device tree.

**Versions**: `BR2_DOWNLOAD_FORCE_CHECK_HASHES=y`, so changing the kernel or U-Boot version also requires updating the matching `.hash` files under `board/stmicroelectronics/common/stm32mp1xx/patches/`.

**Runtime**: `weston.service` (DRM backend, socket `wayland-1`, runtime dir `/run/user/0`) → app services with `BindsTo=weston.service`. The Wayland/Qt environment is duplicated in each service file and in `etc/profile.d/wayland.sh` (login shells); keep them in sync. The apps' 10 s `ExecStartPre` sleep is deliberate: without it the mouse cursor stays invisible.

**Service enablement**: the image build runs `systemctl preset-all`, which enables every unit with an `[Install]` section unless a preset disables it. Leaving out the `.wants` symlink in the overlay is therefore not enough to keep a unit off: `hello-qml.service` has no symlink but is still enabled in the image, alongside `home-automation.service`. To disable a unit, add a `disable` line in a preset file under the overlay's `etc/systemd/system-preset/`.

**Apps**: `overlay/usr/bin/home_automation` and `hello_qml` are prebuilt ARM binaries, not Buildroot packages. Their sources are not in this repository; on the original development machine they are in `../qt_apps/<app>/`, with notes in `BUILD.txt`. They are cross-compiled with CMake using `output/host/share/buildroot/toolchainfile.cmake` from a completed build, then copied into the overlay by hand. Rebuild them after changing the Qt version or toolchain. `home_automation` finds the sensor through `HA_TEMP_PATH` (a sysfs glob set in its service file) and uses simulated data if that is unset.

**Network**: static address 192.168.189.59/24 on `end0`, set in `overlay/etc/systemd/network/10-end0.network`; SSH is provided by dropbear.

## Buildroot structure

- Each package is `package/<name>/` with `Config.in` (Kconfig options), `<name>.mk` (ends in an `$(eval $(<type>-package))` call) and `<name>.hash`. New packages must also be sourced from `package/Config.in`. The build-system infrastructures are the `package/pkg-*.mk` files.
- `linux/`, `boot/`, `toolchain/` and `fs/` follow the same pattern for the kernel, bootloaders, toolchains and image formats.
- `output/`: `build/` (per-package work directories), `host/` (host tools, toolchain and sysroot), `target/` (rootfs staging, not directly usable as a rootfs), `images/` (final artifacts).
- The reference manual sources are in `docs/manual/`.

## GitHub

`.github/workflows/claude.yml` runs Claude Code when `@claude` is mentioned in issues, PRs or reviews. There is no build CI on GitHub; `.gitlab-ci.yml` is upstream's.
