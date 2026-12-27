# LattePanda Mu Ultra — Intel AX201 Linux Support

An experimental Linux compatibility patch and on-demand
maintenance toolkit for the Intel AX201 wireless module
on the LattePanda Mu Ultra.

Developed and tested as part of Parametric Hardware.

## Tested hardware

| Component | Configuration |
|---|---|
| Host | LattePanda Mu Ultra |
| Processor | Intel Core Ultra 5 226V |
| Carrier | LattePanda Mini Carrier |
| Wireless module | Intel AX201 |
| PCI device | 8086:A840 |
| PCI subsystem | 8086:0074 |
| Distribution | Fedora 45 |
| Tested kernels | 7.3.9, 7.3.11 |
| Secure Boot | Disabled |

## Findings

The PCI controller is identified by lspci as an Intel
BE200 Series Wi-Fi 7 controller, while the initialized
iwlwifi driver identifies the radio as an Intel Wi-Fi 6
AX201 160MHz.

The stock driver did not bind to the tested PCI subsystem.
Adding the following entry to the iwlwifi PCI device table
enabled wireless functionality:

    {IWL_PCI_DEVICE(0xA840, 0x0074, iwl_bz_mac_cfg)},

The driver successfully loaded firmware version
100.25f6c331.0 using bz-b0-hr-b0-100.ucode.

Tested firmware package:

    iwlwifi-mld-firmware-20261124-1.fc45.noarch

Wi-Fi connectivity and reboot persistence were verified.

## Installation

These instructions target Fedora on x86_64.

Install the required build dependencies:

    sudo dnf install gcc make git patch cpio \
        rpm-build python3 kernel-devel \
        iwlwifi-mld-firmware

Install the maintenance tools:

    sudo install -m 755 scripts/parametric-ax201-build \
        /usr/local/sbin/
    sudo install -m 755 scripts/parametric-ax201-autobuild \
        /usr/local/sbin/

    sudo install -m 644 systemd/parametric-ax201.service \
        /etc/systemd/system/

    sudo install -m 644 dracut/*.conf \
        /etc/dracut.conf.d/

    sudo install -m 644 modules-load.d/ax201.conf \
        /etc/modules-load.d/

    sudo systemctl daemon-reload

Build the patched driver:

    sudo systemctl start parametric-ax201.service

Inspect the results:

    sudo journalctl -u parametric-ax201.service \
        -n 50 --no-pager

Ensure the patched module is installed for the intended
kernel before rebooting.

## Kernel upgrades

After upgrading Fedora, run:

    sudo dnf upgrade --refresh
    sudo systemctl start parametric-ax201.service

Verify successful compilation for the new kernel before
rebooting.

Matching kernel-devel packages and source RPMs must
be available.

No periodic timer or background polling is required.

## Early boot initialization

On kernel 7.3.11, Wi-Fi initially failed during boot.
Reloading iwlwifi after boot restored connectivity.

Explicit firmware inclusion resolved the firmware loading
error but did not fully resolve early initialization.

Excluding iwlwifi and iwlmvm from the initramfs and
loading iwlwifi after the root filesystem became
available resolved the observed boot issue.

The precise underlying cause remains unknown.

## Uninstallation

Remove the maintenance tools and configuration:

    sudo rm -f /usr/local/sbin/parametric-ax201-build
    sudo rm -f /usr/local/sbin/parametric-ax201-autobuild
    sudo rm -f /etc/systemd/system/parametric-ax201.service
    sudo rm -f /etc/dracut.conf.d/90-ax201-firmware.conf
    sudo rm -f /etc/dracut.conf.d/91-ax201-late-load.conf
    sudo rm -f /etc/modules-load.d/ax201.conf

For each affected kernel, replace KVER with its version:

    sudo rm -f /lib/modules/KVER/updates/iwlwifi.ko
    sudo depmod -a KVER
    sudo dracut --force --kver KVER

    sudo systemctl daemon-reload

Reboot to restore the stock driver.

Removing this patch may disable Wi-Fi on the tested
hardware.

## Limitations

- Experimental hardware-specific compatibility patch.
- Bluetooth remains unavailable due to missing firmware.
- Secure Boot support has not been implemented.
- Future kernel compatibility is not guaranteed.
- Matching Fedora source RPMs must be available.
- The builder executes with root privileges.
- Source RPM signatures are not independently verified
  by the builder.
- Missing kernel-devel packages may cause kernels to
  be skipped.
- Automatic rollback is not implemented.
- The initramfs workaround assumes local-disk booting.
- Additional Fedora packaging patches are not explicitly
  applied by the builder.

Keep a known-working kernel available as a fallback.

## Attribution and license

This project modifies the existing Intel iwlwifi driver.
It is not a new wireless driver.

Original driver copyright belongs to Intel and the
respective upstream contributors.

The original source is licensed under
GPL-2.0 OR BSD-3-Clause.

Parametric contributions are released under GPLv2.
Upstream licensing and copyright notices are preserved.

## Project status

Experimental community contribution.

Provided as-is, without warranty or a commitment to
ongoing kernel maintenance.
