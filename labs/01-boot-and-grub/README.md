# Lab 01: Boot into a text console with GRUB

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Recover a normal login console by changing one boot parameter for one boot. Explain the difference between a GRUB prompt, an emergency shell, and a Linux terminal with systemd running.

## Environment

Use a disposable Kali or Debian VM with GRUB, systemd, a working graphical desktop, and a known local account. Take a powered-off snapshot first. Use the VM's console so a missing graphical session does not remove your only access. This exercise does not change the disk partition layout or saved GRUB configuration.

## Exercises

### 1. Record the normal baseline

Boot normally, open a terminal, and run each command separately:

```bash
uname -r
cat /proc/cmdline
systemctl get-default
systemctl is-active graphical.target
```

Record the running kernel, existing boot parameters, and configured default target. Save the results before the next boot so that you can compare actual observations.

### 2. Make one temporary edit

Restart the VM. In the GRUB menu, highlight the usual Linux entry and press **E**. Find the line beginning with `linux`. Preserve its kernel path, root device, and all required storage arguments. Append a space and:

```text
systemd.unit=multi-user.target
```

Press **Ctrl + X** to boot the edited entry. If you make a typing mistake before booting, **Esc** discards the menu edit. These keys operate in GRUB; they are not shell commands. See the [GNU GRUB manual](https://www.gnu.org/software/grub/manual/grub/grub.html#Menu-entry-editor).

### 3. Verify the running environment

Log in at the text prompt, then run:

```bash
cat /proc/cmdline
ps -p 1 -o comm=
systemctl is-active multi-user.target
systemctl is-active graphical.target
systemctl get-default
```

Explain why the active target and the configured default target can differ. A temporary kernel command-line override does not rewrite the saved default. The [systemd command-line documentation](https://www.freedesktop.org/software/systemd/man/latest/kernel-command-line.html) identifies the boot-time target controls.

### 4. Compare with the incident

Read the case study's recovery sequence. Why was a normal text login more useful for investigating services than `init=/bin/bash`? Why does reaching a console demonstrate more than merely seeing shutdown messages? Write an answer using the evidence each observation actually provides.

## Evidence to save

- A cropped view of the edited Linux line, with filesystem identifiers hidden.
- Baseline and text-mode command output.
- A short explanation of temporary parameters versus persistent configuration.

## Validation and cleanup

Run `sudo reboot`, choose the unchanged GRUB entry, and verify that the desktop returns and the added parameter is absent from `/proc/cmdline`. If it remains, investigate the saved configuration rather than assuming the edit was temporary. Restore the VM snapshot if the exercise does not return to its baseline.

**Completion criterion:** one documented text-mode boot and one documented normal boot. Do not mark the exercise complete from a successful GRUB edit alone.
