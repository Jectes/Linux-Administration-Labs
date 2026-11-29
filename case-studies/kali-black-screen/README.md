# Kali Linux Screen Recovery

**Troubleshooting case study · From a black screen to working graphics**

[All case studies](../../README.md) · [Problem](#problem) · [Hurdles](#hurdles) · [Solution](#solution) · [Result](#result)

## Problem

A fresh Kali Linux installation booted to a black screen or a blinking cursor instead of a graphical login. The GRUB boot menu was accessible, but the normal desktop and terminal were not. Messages appeared during shutdown, so the machine was still responding even when the display looked stuck.

The goal was to recover the laptop screen and make the installed system usable. The investigation eventually restored graphical output on both the laptop and an external monitor, without reinstalling Kali.

### System involved

| Component | Configuration in this case |
| --- | --- |
| Operating system | Kali Rolling, installed alongside Windows |
| Graphics | AMD Granite Ridge integrated Radeon graphics + NVIDIA GeForce RTX 5070 Ti Laptop GPU |
| Desktop and login manager | XFCE and LightDM; GNOME/KDE and their login managers were also installed |
| Kernel at the successful driver installation | `7.2.15+kali-amd64` |
| Working NVIDIA driver | `620.73.04`, using NVIDIA's MIT/GPL open kernel modules |
| Secure Boot | Already disabled when checked |

This write-up combines the troubleshooting conversation with the original screen photographs. The commands are arranged into a readable recovery sequence; the earlier unsuccessful attempts are recorded below so they do not have to be repeated. Driver versions and PCI addresses belong to this particular system.

To follow the recovery, you need access to GRUB, the credentials for a local account with `sudo`, and an internet connection for the package and driver downloads.

## Hurdles

### Getting a shell was only the first step

Initial attempts with `nomodeset` and text-target boot options did not give us a usable normal login. A temporary GRUB suffix of `ro nomodeset init=/bin/bash` eventually reached an emergency Bash shell. Its root filesystem was read-only, so `mount -o remount,rw /` was used when changes were needed.

That shell bypassed normal systemd startup. Service-control errors, missing D-Bus, and awkward configuration dialogs made it a poor place to finish the repair. The useful turning point was **temporarily blacklisting Nouveau and booting into a normal text login**. The exact steps appear in Solution 1.

### Selecting a desktop did not fix the display

Three desktop environments and three login managers were present. Package checks did not report a partial installation. LightDM was selected, and XFCE was selected as the session, but the screen stayed black. Having all three installed was an early suspicion, not a demonstrated cause.

LightDM then reported `1/FAILURE` and `start-limit-hit`. Its X server log contained the more useful error:

```text
Cannot run in framebuffer mode. Please specify busIDs
for all framebuffer devices
```

![Original Xorg framebuffer initialization error](evidence/xorg-framebuffer-error.jpg)

*The X server could not initialize the selected graphics path. The restart limit was a consequence of repeated failures.*

### A running display service still produced no picture

`lspci -nnk` showed the AMD GPU using `amdgpu`. A temporary Xorg configuration explicitly selected that GPU. Xorg and LightDM then ran, but the screen was still blank. The AMD eDP connector reported `disconnected`, and its modes file was empty.

<details>
<summary>Earlier AMD-only test and its diagnostic commands</summary>

This was an unsuccessful intermediate test, not a prerequisite for the NVIDIA repair. The temporary `/etc/X11/xorg.conf` contained:

```text
Section "Device"
    Identifier "AMD"
    Driver "modesetting"
    BusID "PCI:106:0:0"
EndSection
```

The AMD PCI address was `6a:00.0`; hexadecimal `6a` becomes decimal `106` in that Xorg BusID. Another machine can have a different address.

```bash
sudo systemctl reset-failed lightdm
sudo systemctl restart lightdm
ls /dev/dri
cat /sys/class/drm/card0-eDP-1/status
cat /sys/class/drm/card0-eDP-1/modes
```

The connector name was specific to this machine. The later checks also reported the AMD connector set as disconnected. This justified investigating the other GPU and display routing; it did not establish a particular firmware MUX setting.

</details>

### The available driver did not match the hardware

At the time of the repair, the APT candidate checked was `550.163.01-6`, and the searched open-module package was unavailable. That candidate did not support this Blackwell GPU. The recovery therefore used a compatible driver downloaded from NVIDIA.

**NVIDIA's open kernel modules and Nouveau are different drivers.** Blackwell requires NVIDIA's open module flavor. The installer choice that mattered here was **MIT/GPL**, not NVIDIA Proprietary. [NVIDIA module documentation](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/kernel_open.html).

## Solution

### 1. Reach a normal terminal from GRUB

1. Restart and stop at the **GRUB boot menu**.
2. Highlight the Kali boot entry and press **E** to edit it.
3. Find the line beginning with **`linux`**. Keep its kernel path and `root=…` value.
4. At the end of that line, replace `quiet splash` and earlier experimental options such as `nomodeset` or `init=/bin/bash` so the recovery suffix is:

```text
ro module_blacklist=nouveau 3
```

5. Press **Ctrl + X** to boot the edited entry.
6. At the text login prompt, enter the normal Kali username and password. Password characters are not displayed while typing.

Keep a space between `ro`, `module_blacklist=nouveau`, and `3`. `ro` uses the letter **o**. This is an edit to the GRUB kernel line, not a command to enter at a shell prompt.

![Original GRUB edit showing the temporary Nouveau blacklist](evidence/grub-nouveau-blacklist.jpg)

*The photo captures `ro module_blacklist=nouveau` during editing. The completed text-mode recovery suffix also included the trailing `3` shown above.*

`module_blacklist=nouveau` prevents Nouveau from loading for that boot. `3` selects systemd's multi-user target, giving a normal text session with the service manager running. The edit is temporary; repeat it after a reboot while graphics are still being repaired. [Kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) · [systemd boot options](https://www.freedesktop.org/software/systemd/man/latest/systemd.html).

**Checkpoint:** a normal user login and shell prompt. Continue from that session, rather than the earlier emergency Bash shell.

### 2. Identify the graphics hardware and read the failure

Run these commands separately:

```bash
lspci -nnk
sudo dpkg --audit
dpkg -l 'kali-desktop*'
dpkg -l lightdm gdm3 sddm
sudo systemctl status lightdm --no-pager
sudo cat /var/log/lightdm/x-0.log
```

The PCI output identified the AMD/NVIDIA hardware and showed `amdgpu` bound to the AMD device. `dpkg --audit` returned no output, while LightDM and Xorg exposed the display failure described above. These checks moved the investigation from “Kali will not boot” to the graphics initialization path.

In a text-mode boot with the trailing `3`, LightDM may correctly show `inactive`. The failure and Xorg error in this case came from graphical startup attempts. Check the log's timestamp; it may describe an earlier boot, or may not exist if Xorg has not started yet.

LightDM was the selected login manager in this case. If another manager is in use, its service name and log paths will differ; check that before following the LightDM commands.

### 3. Upgrade and prepare matching kernel headers

Update the package lists, complete the system upgrade, and check package state:

```bash
sudo apt update
sudo apt full-upgrade
sudo dpkg --audit
```

Let the package operations finish. The upgrade installed a newer kernel, but normal boot still did not restore the screen by itself.

Because the AMD-only Xorg file had been created during this investigation, it was backed up before continuing:

```bash
sudo mv -i /etc/X11/xorg.conf /etc/X11/xorg.conf.bak
```

**Only do that if this is the temporary override you created.** Skip it if you did not create an AMD-only configuration. The `-i` flag asks before replacing an existing backup.

Reboot into the newly installed kernel:

```bash
sudo reboot
```

Apply the GRUB edit from Step 1 again to get a normal terminal. Then install the build tools and headers:

```bash
sudo apt install build-essential dkms linux-headers-amd64 mokutil
uname -r
mokutil --sb-state
```

![Original kernel header package configuration](evidence/kernel-headers.jpg)

![Original running kernel verification](evidence/kernel-version.jpg)

*The configured headers and running kernel matched `7.2.15+kali-amd64`.*

Headers must match the **running** kernel. If the metapackage installed headers for a different kernel, boot that kernel first or install the exact available match:

```bash
sudo apt install "linux-headers-$(uname -r)"
```

If that package is no longer available in the rolling repository, use a repository-supported kernel with its matching headers. Secure Boot was already disabled on this system; a system enforcing module signatures needs the signing/enrollment procedure described in [NVIDIA's installation guide](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/installdriver.html).

### 4. Choose a driver that supports the GPU

Check the current repository candidates before choosing an installation method:

```bash
apt-cache policy nvidia-driver
apt-cache policy nvidia-open-kernel-dkms
```

Use a compatible distribution package when available; follow [Kali's NVIDIA driver guide](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/) for that route. If an NVIDIA driver is already package-managed, follow its documented upgrade or removal process before switching to a `.run` installation.

The commands below reproduce the **manual installation used in this case**. Version `620.73.04` was tested with this GPU and kernel; it is not a version to apply blindly to different hardware or a later kernel. Its [supported GPU list](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/supportedchips.html) includes the RTX 5070 Ti Laptop GPU.

From the normal terminal, download the installer:

```bash
wget https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/NVIDIA-Linux-x86_64-620.73.04.run
```

Stop LightDM and run the downloaded file from the same directory:

```bash
sudo systemctl stop lightdm
sudo sh NVIDIA-Linux-x86_64-620.73.04.run
```

The selections used during installation were:

| Installer prompt | Selection in this repair |
| --- | --- |
| Kernel module type | **MIT/GPL** open kernel modules |
| Register with DKMS | **Yes** |
| 32-bit compatibility libraries | **Yes**, optional for this display repair |
| Rebuild initramfs | **Yes**, when prompted |
| Run `nvidia-xconfig` | **No**, avoiding another forced Xorg configuration |

![Original NVIDIA installer module selection screen](evidence/nvidia-module-selection.jpg)

*Select MIT/GPL for this Blackwell GPU. Use the arrow keys or Tab to move between choices, then Enter to confirm.*

![Original NVIDIA installation completion message](evidence/nvidia-installation-complete.jpg)

Wait for the installer to report completion before starting the graphical login manager.

### 5. Verify the driver and restore the login screen

Check the driver and its DKMS registration:

```bash
nvidia-smi
dkms status
```

![Original NVIDIA-SMI driver version](evidence/nvidia-driver-version.jpg)

![Original NVIDIA-SMI responding GPU row](evidence/nvidia-gpu-response.jpg)

*The original output showed driver `620.73.04` and a responding NVIDIA GPU. The utility abbreviates the GPU name in the table.*

![Original DKMS installed status](evidence/dkms-installed.jpg)

The recorded DKMS result was:

```text
nvidia/620.73.04, 7.2.15+kali-amd64, x86_64: installed
```

**Checkpoint:** `nvidia-smi` responds and DKMS lists the driver as installed for the running kernel. Then start the login manager:

```bash
sudo systemctl start lightdm
```

If a previous failure still leaves LightDM blocked by `start-limit-hit`, clear that state and try starting it again:

```bash
sudo systemctl reset-failed lightdm
sudo systemctl start lightdm
```

Clearing the restart limit alone does not repair a driver or Xorg error. If startup still fails, return to the service status and Xorg log from Step 2.

## Result

The graphical login appeared on the laptop and the external monitor. Kali was subsequently reported operational. The original objective was to recover the laptop screen; the external display also became usable.

![Kali graphical login restored, cropped directly from the original photograph](evidence/graphical-login-restored.jpg)

*Original photograph cropped to the screen. The login form is unobscured; the laptop and room are outside the crop.*

The working sequence was **GRUB recovery → normal terminal → system/kernel preparation → compatible NVIDIA open modules → driver verification → LightDM**. The repair narrowed the issue to graphics initialization, but did not isolate a single Nouveau defect or prove that installing several desktops caused the black screen.

A normal reboot without the temporary GRUB edit was not captured in the record. After saving work, that is the next check for someone repeating the repair, followed by a desktop login and a test with the external monitor disconnected. ACPI messages, Cirrus CS35L41 audio firmware errors, and an EGL warning appeared during troubleshooting but were not established as the display failure's cause.

Because this repair used NVIDIA's manual installer, future kernel updates need another `nvidia-smi` and `dkms status` check. DKMS can rebuild the module, but a new kernel can also require a newer compatible driver. Keep the working kernel available until its replacement has been tested. [NVIDIA installation and DKMS guidance](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/installdriver.html).
