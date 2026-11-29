# Lab 08: Check kernel, headers, and DKMS alignment

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Distinguish the running kernel, installed kernel packages, matching build headers, and a module's DKMS state. Write a verification plan for the next kernel update without performing an unnecessary upgrade.

## Environment

Use an existing Kali or Debian installation for read-only inspection. If DKMS or NVIDIA is absent, record that fact and use the case study for those portions. A VM does not need a physical GPU or an NVIDIA installation to complete the reasoning exercise.

## Exercises

### 1. Compare running and installed kernels

```bash
uname -r
ls /boot
ls /lib/modules
dpkg -l 'linux-image-*'
```

Create separate rows for the running kernel and other installed versions. Installing a new kernel does not switch the kernel already executing. Files in `/boot` and package entries should be interpreted together rather than treating every filename as a currently active version.

### 2. Check the current kernel's build headers

```bash
dpkg -l 'linux-headers-*'
ls -ld /lib/modules/"$(uname -r)"/build
```

If the build link exists, inspect its resolved location:

```bash
readlink -f /lib/modules/"$(uname -r)"/build
```

Explain why installing a headers metapackage is not sufficient proof that headers for the currently running kernel are present. Record exact versions instead of shortening them to the major release. Kali's [driver preparation guidance](https://www.kali.org/docs/general-use/install-nvidia-drivers-on-kali-linux/) calls for appropriate kernel headers before module compilation.

### 3. Inspect DKMS and distinguish runtime state

```bash
dkms status
```

For each entry, identify the module version, target kernel, architecture, and reported state. `added`, `built`, and `installed` represent different stages. An installed entry does not prove that the module has loaded successfully or that a graphical session works. Review the [DKMS project documentation](https://github.com/dkms-project/dkms).

On a system that already uses NVIDIA, compare:

```bash
modinfo -F vermagic nvidia
cat /proc/driver/nvidia/version
nvidia-smi
```

The first inspects module metadata on disk; the latter checks concern the running driver. Record absent commands or files instead of installing software just to obtain output. A successful check on this kernel cannot guarantee compatibility with an unreleased or future kernel.

### 4. Write an update and recovery plan

Describe how you would preserve a known working boot option, review an upgrade's proposed package changes, check a module build for the target kernel, and verify the next boot. Include the initramfs in the plan: it supports early userspace and can contain drivers or configuration needed at startup. See [update-initramfs](https://manpages.debian.org/trixie/initramfs-tools/update-initramfs.8.en.html); no rebuild is required in this exercise.

If `mokutil` is already installed, inspect `mokutil --sb-state`. A VM may lack EFI variable support. Record the actual result; do not change Secure Boot settings as a shortcut.

## Evidence and validation

Save the version matrix and distinguish build, installation, loading, visible output, and reboot validation. Document whether the incident's driver came from APT or a vendor installer because that affects maintenance ownership. Completion requires a plan with observable checks and a recovery path, not merely a successful `dkms status` command. No system changes require cleanup.
