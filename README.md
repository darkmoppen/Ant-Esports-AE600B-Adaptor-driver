# AIC8800 Linux Wi-Fi and Bluetooth Driver

Linux kernel driver source and installation helpers for selected USB wireless
adapters built around the **AICSEMI AIC8800 family** of chipsets.

This repository contains the driver source, build files, udev and USB mode-switch
configuration, installation helpers, and distribution-specific notes. It is
intended for Linux users and contributors who need to build, install, diagnose,
or adapt the driver for a supported adapter.

> [!IMPORTANT]
> **This is currently a source-only package. Firmware files are not included.**
> The firmware redistribution terms were not established from the supplied
> source archive, so the firmware binaries were intentionally left out.
> The driver generally needs the matching firmware to initialize the adapter.
> Do not run the installer or attempt a complete installation until you have
> obtained the correct firmware from an authorized source and verified that
> you are permitted to use and redistribute it.

## What is included

- Linux kernel driver source under `drivers/aic8800/`.
- Kernel module build configuration and DKMS configuration.
- Installation and removal scripts (`install.sh` and `uninstall.sh`).
- USB udev rules (`aic.rules`) and USB mode-switch configuration.
- Bluetooth diagnostic and build-diagnostic scripts.
- Notes for Arch-based distributions and OpenWrt builds.
- Tests and investigation notes under `tests/` and `aicrf_test/`.

## Hardware and branch selection

The source supports selected AIC8800 USB Wi-Fi adapters, including devices
reported to use AIC8800D80 and related variants. Adapter branding and model
names alone are not reliable identifiers: different hardware revisions may
use different MCU revisions and require matching driver and firmware builds.

The upstream project notes two maintained hardware branches:

| Branch | Intended hardware |
|---|---|
| `main` | `chip_mcu_id=0` or an unknown MCU revision |
| `legacy-mcu1` | Devices reporting `chip_mcu_id=1` |

For AIC8800D80 or AIC8800DC/DW devices, check the kernel log for `chip_mcu_id`
before selecting a branch. If it reports `1`, use the matching `legacy-mcu1`
driver and firmware. Do not mix firmware or loader profiles between MCU
revisions. If the revision is unknown, collect diagnostic logs before choosing.

The branch guidance above reflects the source project's documented hardware
profiles; it is not a guarantee that every adapter sold under a given model
name is supported.

## Wi-Fi and Bluetooth

- Wi-Fi is provided by the AIC8800 driver modules.
- On Wi-Fi/Bluetooth combo adapters, the firmware loader initializes the
  Bluetooth interface and the standard Linux `btusb` driver handles Bluetooth.
- The retired custom `aic_btusb` module is not part of the current design.
- USB device `368b:8d81` has an additional `aic_zlp_quirk` companion module
  for the device-specific Bluetooth ACL bulk-transfer behavior described in
  [issue #63](https://github.com/shenmintao/aic8800d80/issues/63).

Wi-Fi-only adapters do not expose a Bluetooth controller.

## Before you install

1. Identify the adapter and its USB IDs:
   ```bash
   lsusb
   ```
2. Identify the chipset/MCU revision from the device log where available:
   ```bash
   sudo dmesg | grep -iE 'aic|chip_id|mcu'
   ```
3. Select the matching driver branch.
4. Obtain the matching firmware from an authorized source and check its
   redistribution and installation terms.
5. Install the build tools and kernel headers matching the kernel you are
   currently running.

**Do not delete or overwrite existing `/lib/firmware/aic8800*` directories
until you have confirmed that you have a correct replacement and a recovery
path.** A mismatched firmware/loader combination can prevent device startup
and may cause hangs.

## Build and installation

### Current package limitation

The firmware directory in this source package contains only a README explaining
the omission; it does not contain the firmware binaries. Therefore, the
installer and manual installation instructions are **not ready for a complete
installation from this ZIP as-is**. The scripts may expect firmware files that
are not present.

Once the correct firmware has been obtained and placed in the expected `fw/`
layout, follow the instructions for your distribution:

- [Automated installer notes](INSTALL_SCRIPT.md)
- [Arch Linux / CachyOS installation](INSTALL_ARCH.md)
- [OpenWrt build notes](OPENWRT.md)

For a basic source build, install the compiler/build tools and headers for the
running kernel, then run:

```bash
make -C drivers/aic8800
```

A successful build only confirms that the source compiled against the selected
kernel headers. It does not confirm that the adapter will initialize: the
matching firmware, USB mode-switch setup (where applicable), hardware revision,
and kernel configuration also matter.

Do not install the resulting modules until you have checked the firmware
requirements and the instructions for your distribution.

## Checking whether the driver loaded

After a valid installation with matching firmware, useful checks include:

```bash
lsmod | grep -E 'aic8800_fdrv|aic_load_fw|aic_zlp_quirk|btusb'
iw dev
lsusb -t
sudo journalctl -k -b --no-pager | grep -iE 'aic|firmware|btusb'
```

For Bluetooth combo adapters:

```bash
bluetoothctl list
```

The presence of a module in `lsmod` does not by itself prove that the firmware
loaded or that the wireless interface is operational.

## Troubleshooting

### Find useful diagnostic information

Run the included Bluetooth diagnostic script when investigating Bluetooth
initialization:

```bash
chmod +x diagnose_bt.sh
sudo ./diagnose_bt.sh
```

Collect the current boot's kernel log as well:

```bash
sudo journalctl -k -b --no-pager
```

Review the output before sharing it publicly. Kernel logs can contain device
identifiers, network names, or other system-specific information.

### Device fails after a warm reboot

If the adapter worked before reboot but fails to initialize afterward, fully
unplug it, wait briefly, and reconnect it. Some devices can retain a power
state across a warm reboot. See
[issue #161](https://github.com/shenmintao/aic8800d80/issues/161) and
[issue #180](https://github.com/shenmintao/aic8800d80/issues/180).

### Firmware or MCU mismatch

An initialization failure can be caused by a driver/firmware profile that does
not match the device's MCU revision. Check the detected `chip_mcu_id` and use
the matching branch and firmware set. Do not treat every probe error as a
compilation problem.

For additional known issues and distribution-specific guidance, consult the
linked issue reports and the installation documents in this repository.

## Contributing

Bug reports are most useful when they include:

- Adapter make/model and USB ID (`lsusb` output).
- Linux distribution and kernel version (`uname -a`).
- The selected driver branch and commit.
- Relevant kernel logs from `journalctl -k -b`.
- Whether the adapter exposes Wi-Fi, Bluetooth, or both.

Remove personal information and unrelated system details before posting logs.
Do not submit firmware binaries unless their redistribution permission is
clear.

## Origin and acknowledgements

This driver is based on code sourced from the Tenda U11 driver and subsequent
upstream/community work. This repository includes adaptations for newer Linux
kernel versions and additional device behavior. It is not a claim of original
authorship of the underlying driver.

Please retain the copyright and license notices in individual source files.

## License

The driver source is distributed under **GNU General Public License version 2
(GPL-2.0-only)**. See [LICENSE](LICENSE) and the notices in the individual
source files.

The license file supplied with this repository has been preserved unchanged.
Different components, especially firmware and third-party utilities, may have
their own licensing terms; check their notices before redistributing them.
