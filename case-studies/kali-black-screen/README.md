# Kali Linux black-screen recovery

**Case 001 · Personal Linux system · Incident recorded November 29, 2026**

[Repository home](../../README.md) · [Evidence](evidence/README.md) · [Command reference](../../reference/diagnostic-commands.md)

## Outcome

Graphical login output was restored on an AMD/NVIDIA hybrid system without another operating-system reinstall. The NVIDIA management utility responded, the module appeared installed in DKMS for the running kernel, and the graphical greeter became visible. The troubleshooting record reports visible output on both the laptop and an external display.

This closes the **graphical-login recovery milestone**. A successful desktop-session login and a clean, unmodified reboot were not recorded, so full recovery remains pending those checks.

<p align="center">
  <img src="evidence/graphical-login-restored.jpg" width="760" alt="Cropped original photograph of the restored Kali graphical login form; the identifying field is obscured" />
</p>

*Figure 1. Graphical login visible after remediation. This is a cropped and redacted original photograph, not a generated screenshot. It demonstrates visible output on one screen, not a completed login or a reboot test.*

## Problem and scope

A fresh Kali installation presented a black screen or blinking cursor instead of a usable graphical login. Boot and shutdown messages were visible during some attempts, which justified investigating the display stack before treating the installation as unrecoverable.

The objective was to recover a visible login on the internal display while preserving access to the installed system. Work stayed within Kali boot options, packages, services, and graphics configuration. No Windows-partition changes were part of this repair.

The investigation used phone photographs and contemporaneous troubleshooting notes rather than a complete machine-readable log archive. [The evidence ledger](evidence/README.md) distinguishes direct photo verification from details retained only in the notes.

## Environment

| Component | Recorded state |
| --- | --- |
| Operating system | Installed Kali Rolling, dual boot with Windows |
| Integrated graphics | AMD Granite Ridge Radeon Graphics; PCI address `6a:00.0`; `amdgpu` bound |
| Discrete graphics | NVIDIA GeForce RTX 5070 Ti Laptop GPU, as identified during troubleshooting; the later `nvidia-smi` photo abbreviates the model name |
| Desktop environments | GNOME, KDE Plasma, and XFCE were recorded as installed |
| Display managers | GDM3, SDDM, and LightDM were recorded as installed; LightDM was selected |
| Kernel used for final driver validation | `7.2.15+kali-amd64` |
| Matching header packages | `linux-headers-7.2.15+kali-amd64` and associated common headers |
| NVIDIA driver after remediation | `620.73.04`; MIT/GPL open kernel module option selected in the installation workflow |
| Secure Boot | Reported disabled when checked; signed-module operation was not tested |

The earlier kernel and package-candidate versions in the notes are historical observations, not recommended versions for another installation. The final kernel string was checked against the original `uname -r` photograph.

## What the evidence supports

**Best-supported explanation:** the failure lay in the graphics and display initialization path. Excluding Nouveau temporarily enabled a usable text session. An AMD-only Xorg configuration allowed the display services to run, but did not restore visible output. After the system upgrade, removal of that temporary override, and installation of a supported NVIDIA driver using open kernel modules, graphical login output became visible.

**Not established:** a particular Nouveau bug, the laptop's physical MUX setting, a hardware failure, or the three desktop environments as the root cause. Several changes preceded the successful result, so the case does not attribute the entire repair to one isolated change.

## Investigation

### 1. Recover a usable shell

Temporary GRUB edits tested graphics and startup options. `nomodeset` and attempts to use a text target did not initially produce a usable normal login. A later boot using the following suffix reached an emergency Bash shell:

```text
ro nomodeset init=/bin/bash
```

This shell bypassed the normal systemd startup sequence. D-Bus and service-control errors in that environment did not, by themselves, establish damage to the installation. The root filesystem was remounted read-write when configuration changes were needed:

```bash
mount -o remount,rw /
```

This was a recovery step on the affected system, not a normal startup configuration. GRUB edits applied for that boot were kept separate from persistent configuration changes. The [kernel parameter reference](https://docs.kernel.org/admin-guide/kernel-parameters.html) explains the roles of `nomodeset`, `init=`, and module blacklisting; they affect different parts of startup.

### 2. Check packages and the display manager

The initial checks were:

```bash
dpkg --audit
dpkg -l 'kali-desktop*'
dpkg -l lightdm gdm3 sddm
```

The audit returned no output in the captured checks. That meant it did not report a partially installed package state; it did not certify the entire system as healthy. The record showed multiple desktop environments and display managers, so LightDM was selected and its service link was checked.

Selecting a login manager did not restore visible graphics. Later, XFCE was found already selected through the session alternative, and it was explicitly selected in manual mode. That weakened the idea that choosing a desktop session alone would repair the display.

Kali documents some conflicts when KDE is installed with other desktops. However, the mere presence of multiple desktop packages did not establish the cause of this incident. A desktop session, a login manager, and a GPU kernel driver serve different roles. See [Kali's desktop documentation](https://www.kali.org/docs/general-use/switching-desktop-environments/).

### 3. Reach a normal text login and trace the X server failure

Nouveau initialization appeared near the end of visible boot output. The last visible message was a clue, not proof that the named component blocked boot. Testing a temporary module blacklist helped recover a normal terminal. The later working recovery suffix was:

```text
ro module_blacklist=nouveau 3
```

The trailing `3` is systemd's shortcut for the multi-user target. Unlike `init=/bin/bash`, this starts the normal service manager while omitting the graphical target. See the [systemd boot-option documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.html).

From the normal session, LightDM status and its logs showed failed starts. The useful distinction was between the visible service symptom and the originating error:

| Observation | Interpretation |
| --- | --- |
| LightDM was enabled | It was configured for startup; this did not prove that it could start successfully |
| Exit status `1/FAILURE` | Startup failed; the logs were needed to determine why |
| `start-limit-hit` | systemd stopped retrying after repeated failures |
| Xorg reported a framebuffer/BusID error | The display server could not initialize its selected graphics path |

The Xorg excerpt included:

```text
Cannot run in framebuffer mode. Please specify busIDs
for all framebuffer devices
```

This shifted the investigation toward GPU selection and display initialization. `reset-failed` was useful after a configuration change because it cleared the failed state and restart counter; it was not a fix for the underlying Xorg problem. [systemctl reference](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html).

### 4. Test an explicit AMD configuration

`lspci -nnk` showed `amdgpu` bound to the AMD device. DRM nodes also existed. Those observations confirmed enumeration and driver binding, but not a working display output.

A temporary `/etc/X11/xorg.conf` selected the modesetting driver and the AMD PCI device:

```text
Section "Device"
    Identifier "AMD"
    Driver "modesetting"
    BusID "PCI:106:0:0"
EndSection
```

The `6a` bus number from PCI output is hexadecimal; `106` is its decimal equivalent. This address belonged to this system and must not be copied as a generic AMD configuration.

After resetting the failed state and restarting LightDM, Xorg and LightDM were reported running. The graphical screen was still not visible. This was an important partial result: the service-level failure had changed, but the user-visible problem remained.

The AMD eDP connector reported `disconnected`, and its modes file had no displayed entries. A later check of the AMD connector set was recorded as returning disconnected states. That supported investigating display routing, but it did not prove that the firmware MUX was set to a particular mode. Connector state is a driver-reported observation. [Linux DRM documentation](https://docs.kernel.org/gpu/drm-kms.html).

### 5. Update the system and reassess driver support

A system upgrade installed a newer kernel. The temporary AMD-only configuration was preserved by renaming it to `/etc/X11/xorg.conf.bak`, allowing later graphics initialization without that explicit device override.

Normal boot after the upgrade still did not show the expected login. The text recovery method was used again. Build tools, DKMS, and kernel headers were installed. The recorded header packages and `uname -r` output matched `7.2.15+kali-amd64`.

The notes recorded an APT candidate of `550.163.01-6` and no suitable open-module package under the names searched in that repository state. This does not describe every Kali mirror, branch, or future package state.

Driver selection was checked against the actual GPU generation. NVIDIA's 620.73.04 documentation lists the RTX 5070 Ti Laptop GPU, and its open-module documentation states that Blackwell requires the open kernel module flavor. NVIDIA's MIT/GPL modules and Nouveau are separate drivers. [Supported products](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/supportedchips.html) · [Open kernel modules](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/kernel_open.html).

### 6. Install and verify the NVIDIA driver

With LightDM stopped, the official NVIDIA 620.73.04 installer was run. The recorded selections were:

- MIT/GPL open kernel modules.
- DKMS registration.
- Optional 32-bit compatibility libraries.
- Rebuild the initramfs when prompted.
- Decline `nvidia-xconfig`, avoiding another forced graphics configuration during the test.

The installer completed. Two separate checks followed:

```bash
nvidia-smi
dkms status
```

The original photographs showed driver version `620.73.04`, a responding NVIDIA GPU, and the module installed for `7.2.15+kali-amd64`. `nvidia-smi` establishes that the management stack can communicate with the GPU. It does not independently validate an EGL application, a desktop session, or a later reboot. [NVIDIA-SMI reference](https://docs.nvidia.com/deploy/nvidia-smi/).

Starting LightDM then produced visible graphical login output. The user reported that it appeared on both displays. The public image above preserves a screen-only view of the resulting greeter.

The manual installer was a fallback in this case. Both distribution integration and future maintenance matter: prefer a compatible distribution-managed driver where available, and verify each kernel update. DKMS registration permits rebuild attempts; it does not guarantee that an existing driver supports a future kernel API. [Kali driver guidance](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/) · [NVIDIA installation guidance](https://download.nvidia.com/XFree86/Linux-x86_64/620.73.04/README/installdriver.html).

## Validation and outstanding work

| Check | Recorded result |
| --- | --- |
| Recover a normal user terminal | Confirmed during the investigation |
| Identify AMD driver binding | Confirmed in the PCI output |
| Match running kernel and installed headers | Confirmed in the original header/`uname` photograph |
| Communicate with the NVIDIA GPU | Confirmed by the `nvidia-smi` photograph |
| Install the module in DKMS for the tested kernel | Confirmed by the DKMS photograph |
| Display a graphical login | Confirmed by the retained photograph; both displays reported visible in the session |
| Log into an XFCE desktop session | Not recorded |
| Reboot normally without temporary GRUB edits | Not recorded |
| Operate with only the laptop display connected | Not recorded |
| Suspend/resume and reconnect external display | Not recorded |
| Resolve Cirrus CS35L41 audio firmware messages | Not recorded |
| Resolve the libglvnd/EGL installer warning | Not recorded |

ACPI warnings, audio firmware messages, and the EGL warning were observed, but none was established as the original black-screen cause. The remaining checks should be added to this case when actually performed, with fresh evidence.

## Recovery and maintenance notes

The AMD-only configuration was backed up rather than discarded. The earlier kernel was retained during the repair. Both provide context for recovery, but neither is a promise that every future boot will succeed.

If a later update breaks graphics, collect the running kernel, module state, and current service logs before making another change. Verify whether the system is still using a temporary boot argument. Do not mix a manual NVIDIA installation and distribution NVIDIA packages without following their documented migration or removal procedure. Preserve a known-working boot path before that migration.

The recovery suffix and the AMD BusID in this document are historical, system-specific details. The case is an incident record, not an installation script to execute from top to bottom.

## Lessons learned

1. **A black screen does not establish that the whole system failed to boot.** A working terminal changed what could be investigated.
2. **Package presence, driver binding, running services, and visible output are different milestones.** Each needed its own check.
3. **Log order does not establish causality.** The last visible boot line and repeated ACPI warnings were insufficient to name the cause.
4. **A partial repair is still useful evidence.** Getting Xorg to start narrowed the investigation even though the screen remained dark.
5. **Record the limits of the result.** A visible greeter is meaningful, but reboot persistence and a usable desktop still need validation.

## Related practice

Start with [GPU and DRM diagnostics](../../labs/07-gpu-and-drm/README.md), [Xorg log analysis](../../labs/06-xorg-logs/README.md), and [kernel/DKMS verification](../../labs/08-kernels-and-dkms/README.md). The [full nine-lab index](../../README.md#practice-labs) covers the remaining topics.

*This case was developed through AI-assisted troubleshooting and documentation. The technical conclusions were revised against the retained evidence and official documentation; the original defect was not isolated to a single bug.*
