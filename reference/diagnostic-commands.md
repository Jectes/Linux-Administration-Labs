# Linux diagnostic commands

[Repository home](../README.md) · [Kali recovery case](../case-studies/kali-black-screen/README.md)

These commands collect evidence. They do not install a driver or change a display configuration. Run the commands relevant to the question being investigated and read the result before continuing. Package names, paths, and available services vary by distribution.

## What is running?

```bash
cat /etc/os-release
uname -r
cat /proc/cmdline
ps -p 1 -o comm=
systemctl get-default
```

Record the distribution, running kernel, boot arguments, and PID 1. `systemctl get-default` shows the configured default target; a one-boot GRUB override can make the current boot different. `/proc/cmdline` can contain filesystem identifiers, so review it before publishing.

## Are packages incomplete or unavailable?

```bash
dpkg --audit
dpkg -l 'kali-desktop*'
apt-cache policy nvidia-driver
apt-cache policy nvidia-open-kernel-dkms
```

An empty audit means no issue was reported by that audit. It does not prove every configuration is correct. A candidate version belongs to the configured repository state at the time of the query. No result for a package name does not prove that no compatible driver exists anywhere.

## Which display manager is selected, and does it run?

```bash
cat /etc/X11/default-display-manager
readlink -f /etc/systemd/system/display-manager.service
systemctl status display-manager --no-pager
sudo journalctl -b -u lightdm --no-pager -n 80
```

The first file is distribution-dependent. A missing file is a result to investigate, not proof of a GPU problem. For a different display manager, replace `lightdm` with the actual unit. `enabled` describes startup configuration; `active` describes runtime state. Neither proves that a person can see a login screen.

## Did Xorg initialize?

```bash
sudo tail -n 80 /var/log/lightdm/lightdm.log
sudo tail -n 80 /var/log/lightdm/x-0.log
sudo tail -n 80 /var/log/Xorg.0.log
```

These are paths used in the case, not guaranteed paths on every desktop. Check the timestamp and the relevant server instance. A Wayland session may not produce an equivalent Xorg log. A final virtual-terminal switch message does not erase an earlier failure elsewhere in the log.

## Is a GPU bound to a driver and connected to a display?

```bash
lspci -nnk
ls /dev/dri
ls /sys/class/drm
```

Choose a connector that actually exists in the last command's output. For the connector used in the historical case:

```bash
cat /sys/class/drm/card0-eDP-1/status
cat /sys/class/drm/card0-eDP-1/modes
```

Card numbers can change between boots. A hardware listing, a driver bound to a device, a render node, and a connected display are different observations. Interpret them together. Do not infer a firmware MUX setting from one disconnected connector.

## Does the installed NVIDIA module match the current environment?

```bash
uname -r
ls /lib/modules
dkms status
nvidia-smi
modinfo nvidia
cat /proc/driver/nvidia/version
```

Use the NVIDIA-specific commands only where that driver is installed. `modinfo` inspects an on-disk module; `/proc/driver/nvidia/version` reports the loaded NVIDIA driver when present. DKMS's installed state is kernel-specific. `nvidia-smi` tests management communication and does not validate every graphics application.

## Which warnings merit investigation?

```bash
sudo journalctl -b -k --no-pager -n 100
sudo journalctl -b -p err --no-pager -n 80
mokutil --sb-state
```

Treat a missing `mokutil` command or a non-UEFI error as unavailable evidence, not a Secure Boot state. Group warnings by subsystem and look for a reproducible relationship to the symptom. ACPI and audio messages can coexist with a graphics failure without being its cause.

## References

- [Kali NVIDIA guidance](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/)
- [systemctl](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Kernel command-line parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html)
- [NVIDIA open kernel modules](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/kernel_open.html)
- [NVIDIA-SMI](https://docs.nvidia.com/deploy/nvidia-smi/)
