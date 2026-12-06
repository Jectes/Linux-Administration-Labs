# Case Study 1: Kali Linux Screen Recovery

**Troubleshooting case study · Recovering access after a black screen**

[All case studies](../../README.md) · [Case Study 2](../kali-read-only-root/README.md) · [Problem](#problem) · [Environment](#environment) · [Investigation](#investigation) · [Troubleshooting](#troubleshooting) · [Solution](#solution) · [Verification](#verification-and-current-status) · [Lessons learned](#lessons-learned)

**Current status:** Normal graphical boot is restored. After saving `module_blacklist=nouveau` in GRUB's configuration and running `sudo update-grub`, I can start Kali normally without editing the boot entry or going through a recovery terminal each time.

## Problem

I installed Kali alongside Windows to use it for labs. Instead of reaching the graphical login, I got a black screen or a blinking cursor. I could reach GRUB, but I could not get to the normal desktop or a usable terminal. Messages appeared during shutdown, which showed that the laptop was still responding.

My immediate goal was to get the laptop screen working and regain access to the installed system. Once I could reach a normal shell, I had a way to investigate the graphics problem without starting the installation over.

## Environment

| Component | Configuration in this case |
| --- | --- |
| Operating system | Kali Rolling, installed alongside Windows |
| Graphics | AMD Granite Ridge integrated Radeon graphics + NVIDIA GeForce RTX 5070 Ti Laptop GPU |
| Desktop and login manager | XFCE and LightDM; GNOME/KDE and their login managers were also installed |
| Kernel during the successful graphical session | `7.2.15+kali-amd64` |
| NVIDIA driver used in that session | `620.73.04`, with NVIDIA's MIT/GPL open kernel modules |
| Secure Boot | Already disabled when checked |

I put this case together from my troubleshooting notes, conversation, and screen photographs. Readable commands and selected output replace photos that were hard to follow. The recovery steps are grouped in order, with the unsuccessful attempts explained first.

The versions, PCI address, and display connector names below belong to this laptop. Following the recovery steps requires GRUB access, a local account with `sudo`, and an internet connection for the downloads.

## Investigation

I worked through three questions: could I reach a usable shell, was the desktop installation incomplete, and could the graphics driver initialize the displays?

Reaching a normal text login was the turning point. Package checks did not report an incomplete installation. LightDM and Xorg then gave me specific display errors to investigate. I also checked which driver was attached to each GPU and whether the AMD display connector detected a screen.

Those results pointed me toward graphics initialization. They did not establish one confirmed root cause. Selecting another desktop and starting a display service were useful tests, but neither guaranteed that a picture would appear.

## Troubleshooting

### An emergency shell helped, but had limits

My first attempts with `nomodeset` and text-target boot options did not give me a usable normal login. A temporary GRUB suffix of `ro nomodeset init=/bin/bash` eventually opened an emergency Bash shell. Its root filesystem was read-only, so I used `mount -o remount,rw /` when changes were needed.

That shell bypassed normal systemd startup. Service-control errors, missing D-Bus, and configuration dialogs made it difficult to continue there. Temporarily blocking Nouveau and starting in text mode gave me the normal login I needed. The exact GRUB steps are in Solution 1.

### Changing the desktop did not bring the screen back

I found three desktop environments and three login managers installed. I selected LightDM and XFCE, but the screen stayed black. Multiple desktops were an early suspicion; the checks did not prove they caused the problem.

LightDM reported `1/FAILURE` and `start-limit-hit`. Its X server log contained a more useful error:

```text
Cannot run in framebuffer mode. Please specify busIDs
for all framebuffer devices
```

The X server was failing to initialize the graphics path. The restart limit showed that the service had failed repeatedly, so simply restarting it was not enough.

### LightDM could run while the screen stayed blank

`lspci -nnk` showed the AMD GPU using `amdgpu`. I tried an Xorg configuration that explicitly selected that GPU. Xorg and LightDM ran after that change, but I still had no picture. The AMD eDP connector reported `disconnected`, and its modes file was empty.

<details>
<summary>AMD-only test: configuration, commands, and result</summary>

This was an unsuccessful intermediate test. I later backed up and removed this temporary override from the active configuration. It is included here to show what I tried.

My temporary `/etc/X11/xorg.conf` contained:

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

The connector name was specific to this laptop. Later checks also showed the AMD connectors as disconnected. That gave me a reason to investigate the NVIDIA GPU and display routing, but it did not confirm a particular firmware MUX setting.

</details>

### The available driver was another hurdle

The APT candidate I checked at the time was `550.163.01-6`, and the open-module package I searched for was unavailable. That older driver did not support this Blackwell GPU, so I continued with a compatible driver downloaded from NVIDIA.

I also had to distinguish **Nouveau** from **NVIDIA's open kernel modules**. Both relate to NVIDIA graphics, but they are separate drivers. Blackwell requires NVIDIA's open module flavor, which appeared as **MIT/GPL** in the installer. [NVIDIA module documentation](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/kernel_open.html).

## Solution

The first five steps got me back into Kali during troubleshooting. A later reboot brought the black screen back, so I saved the Nouveau blacklist in GRUB's configuration. Step 6 records that final change and the normal boot that followed.

### 1. Reach a normal terminal from GRUB

At the GRUB menu, I selected Kali and pressed **E** to open that entry's boot settings. **E is the shortcut for editing the selected entry once the boot menu is on screen.** It let me change the startup options for that boot. [GRUB boot-entry editing](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_monitoring_and_updating_the_kernel/assembly_making-temporary-changes-to-the-grub-menu_managing-monitoring-and-updating-the-kernel).

1. Restart and stop at the **GRUB boot menu**.
2. Highlight the Kali boot entry and press **E** to edit it.
3. Find the line beginning with **`linux`**. Keep its kernel path and `root=…` value.
4. Keep the existing `ro` once, then replace `quiet splash` and earlier experimental options such as `nomodeset` or `init=/bin/bash` so the end of the line reads:

```text
ro module_blacklist=nouveau 3
```

5. Press **Ctrl + X** to boot the edited entry.
6. At the text login prompt, enter the normal Kali username and password. Password characters are not displayed while typing.

Keep a space between `ro`, `module_blacklist=nouveau`, and `3`. `ro` uses the letter **o**. This is an edit to the GRUB kernel line, not a command to enter at a shell prompt.

`module_blacklist=nouveau` temporarily blocks Nouveau, the community-developed Linux graphics driver for NVIDIA hardware. The `3` starts Kali in text mode with systemd running. Together, these options got me to a normal login prompt. This names the specific driver I disabled during recovery; NVIDIA's own open kernel modules are a separate driver. The GRUB edit applies to that boot only. [Kernel parameters](https://docs.kernel.org/admin-guide/kernel-parameters.html) · [systemd boot options](https://www.freedesktop.org/software/systemd/man/latest/systemd.html) · [Kali's NVIDIA guide](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/).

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

The PCI output showed my AMD/NVIDIA hardware, with `amdgpu` attached to the AMD device. `dpkg --audit` returned no output. The LightDM status and Xorg log gave me the graphics errors described in the troubleshooting section. I could now investigate a display startup problem from a usable shell.

In a text-mode boot with the trailing `3`, LightDM may correctly show `inactive`. The failure and Xorg error in this case came from graphical startup attempts. Check the log's timestamp; it may describe an earlier boot, or may not exist if Xorg has not started yet.

I was using LightDM. Another login manager will have different service names and log paths.

### 3. Upgrade and prepare matching kernel headers

Update the package lists, complete the system upgrade, and check package state:

```bash
sudo apt update
sudo apt full-upgrade
sudo dpkg --audit
```

The upgrade installed a newer kernel, but that alone did not bring the screen back. I let the package operations finish before continuing.

I had created an AMD-only Xorg configuration during the earlier test, so I moved that temporary file out of the way and kept a backup:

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

The header packages installed in my session included:

```text
linux-headers-7.2.15+kali-common
linux-headers-7.2.15+kali-amd64
```

I checked `uname -r` against those headers. It reported:

```text
7.2.15+kali-amd64
```

The headers need to match the **running** kernel. If the metapackage installs a different version, boot the matching kernel first or install the exact available match:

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

The commands below preserve the **manual installation I used in this session**. I used version `620.73.04` with the GPU and kernel listed above. Its [supported GPU list](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/supportedchips.html) includes the RTX 5070 Ti Laptop GPU. Check compatibility for your own hardware and kernel before repeating this part.

From the normal terminal, download the installer:

```bash
wget https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/NVIDIA-Linux-x86_64-620.73.04.run
```

Stop LightDM and run the downloaded file from the same directory:

```bash
sudo systemctl stop lightdm
sudo sh NVIDIA-Linux-x86_64-620.73.04.run
```

These were my selections in the installer:

| Installer prompt | My selection |
| --- | --- |
| Kernel module type | **MIT/GPL** open kernel modules |
| Register with DKMS | **Yes** |
| 32-bit compatibility libraries | **Yes**, optional for this display repair |
| Rebuild initramfs | **Yes**, when prompted |
| Run `nvidia-xconfig` | **No**, avoiding another forced Xorg configuration |

![Original NVIDIA installer module selection screen](evidence/nvidia-module-selection.jpg)

*Select MIT/GPL for this Blackwell GPU. Use the arrow keys or Tab to move between choices, then Enter to confirm.*

The installer reported that version `620.73.04` had finished installing. I then checked the driver before starting the graphical login manager.

### 5. Verify the driver and restore the login screen

Check the driver and its DKMS registration:

```bash
nvidia-smi
dkms status
```

`nvidia-smi` showed that the NVIDIA GPU was responding. These are the version fields from that output:

```text
NVIDIA-SMI 620.73.04
Driver Version: 620.73.04
```

DKMS reported the driver installed for the running kernel:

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

### 6. Save the Nouveau blacklist for normal boots

Getting the desktop back worked during the session, but the black screen returned after a reboot. The GRUB edit made with **E** had only applied to that boot. I needed the Nouveau blacklist in the saved startup configuration so I would not have to repeat the recovery steps.

I added `module_blacklist=nouveau` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub`. The settings used for this change were:

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet module_blacklist=nouveau"
GRUB_CMDLINE_LINUX=""
```

Keep any other boot options your system needs when adding the blacklist. The temporary `3` and earlier `nomodeset` option were left out. The `3` selects a text-mode target; leaving it out allowed normal graphical startup. [GRUB configuration](https://www.gnu.org/software/grub/manual/grub/html_node/Simple-configuration.html) · [systemd boot options](https://www.freedesktop.org/software/systemd/man/latest/systemd.html).

After saving the file, I regenerated the boot configuration:

```bash
sudo update-grub
```

The command found kernels `7.2.15+kali-amd64` and `7.1.5+kali-amd64`, detected Windows Boot Manager, and finished with `done`. This step writes the generated entries to `/boot/grub/grub.cfg`. [Debian update-grub documentation](https://manpages.debian.org/unstable/grub2-common/update-grub.8.en.html).

I checked that the blacklist was present in those entries. My first check without `sudo` returned `Permission denied`, so I repeated it with:

```bash
sudo grep module_blacklist /boot/grub/grub.cfg
```

The output showed the blacklist in entries for both installed kernels. Their startup options included:

```text
ro quiet module_blacklist=nouveau splash
```

That confirmed the option was saved in the generated boot entries. I then checked normal startup. To repeat that check after saving your work:

```bash
sudo reboot
```

**Result:** Kali booted normally into the graphical system. I no longer needed to press **E**, change the boot entry by hand, or go through a recovery terminal. GRUB still handles startup; the saved setting removes the repeated manual intervention.

## Verification and current status

After the driver checks, starting LightDM brought the graphical login back on the laptop and the external monitor. I was able to use Kali during that session without reinstalling it.

![Kali graphical login during the recovered session](evidence/graphical-login-restored.jpg)

*The login screen during the initial recovered session. The later normal-boot result is recorded separately below.*

| Check | What I observed |
| --- | --- |
| Normal text login after the GRUB edit | I could sign in and use a shell with systemd running. |
| `nvidia-smi` | The NVIDIA GPU responded and reported driver `620.73.04`. |
| `dkms status` | The driver was installed for kernel `7.2.15+kali-amd64`. |
| Graphical session | The login screen returned and both displays worked during troubleshooting. |
| Reboot before saving the blacklist | The screen went black again. This led to the persistent GRUB change in Step 6. |
| Generated GRUB configuration | `module_blacklist=nouveau` appeared in the generated entries for the installed kernels. |
| Normal boot after saving the blacklist | Kali started normally into the graphical system without manual boot-entry edits or a recovery terminal. |

Saving the Nouveau blacklist and regenerating GRUB completed the recovery for my current setup. I confirmed that Kali now boots normally into the graphical system. I no longer need to press E, change startup options by hand, or use a recovery terminal each time.

The full sequence was: recover a normal terminal through GRUB, prepare the kernel and headers, install the compatible NVIDIA open modules, verify the driver, restore LightDM, and save the Nouveau blacklist for normal boots. The final change resolved the repeated manual recovery on this system. The investigation did not isolate a specific Nouveau defect or prove that having several desktops installed caused the black screen.

ACPI messages, Cirrus CS35L41 audio firmware errors, and an EGL warning also appeared. I did not establish that any of them caused the black screen.

## Lessons learned

- **Getting access comes first.** A normal text login let me use the service manager and investigate the display failure.
- **The shortcut needs context.** I pressed **E** after selecting Kali in the GRUB menu. That opened the boot-entry editor, and the changes applied to that boot.
- **A service running is only part of the check.** LightDM and Xorg could run while the display stayed blank. I had to check what appeared on the actual screens.
- **Driver names and versions matter.** Nouveau and NVIDIA's open kernel modules are different. I also needed matching kernel headers and a driver that supported this GPU.
- **A recovered session needs a reboot check.** The first successful desktop session did not survive normal startup. Saving the Nouveau blacklist in `/etc/default/grub` and running `sudo update-grub` made the needed setting persist.
- **Keep normal startup graphical.** The temporary `3` option was useful for recovery. I left it out of the saved settings so Kali could start its graphical session normally.

Because I used NVIDIA's manual installer, a future kernel change will need another compatibility check. DKMS can rebuild modules, but it does not guarantee support for every new kernel. The relevant checks remain `nvidia-smi` and `dkms status`. [NVIDIA installation and DKMS guidance](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/installdriver.html).
