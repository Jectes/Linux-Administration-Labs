# Lab 02: Inspect a minimal recovery shell

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Understand why a shell started as the initial process behaves differently from an ordinary terminal. Inspect filesystem mount state and practice one reversible write in an isolated VM.

## Environment

Use your own disposable Kali or Debian VM, with a powered-off snapshot and direct console access. The VM should have an unencrypted test installation and no important data. Boot-menu access and disk access are prerequisites; this exercise does not bypass disk encryption. Complete [Lab 01](../01-boot-and-grub/README.md) first.

## Exercises

### 1. Start the alternate initial process

At GRUB, edit the usual Linux entry. Preserve its kernel and root-device arguments. Remove the temporary target override from Lab 01 if present. Replace `rw` with `ro` if necessary and append:

```text
init=/bin/bash
```

Boot with **Ctrl + X**. The [Linux kernel parameter reference](https://www.kernel.org/doc/html/latest/admin-guide/kernel-parameters.html) documents `init=`. This changes the initial userspace program; it is not equivalent to a standard recovery menu or a normal root login.

### 2. Inspect before changing anything

At the shell, run:

```bash
id
ps -p 1 -o pid,comm,args
findmnt -no SOURCE,FSTYPE,OPTIONS /
cat /proc/cmdline
```

Determine whether Bash is PID 1 and whether the root mount is read-only or read-write. Do not infer the mount state from the `ro` boot argument alone. Record the actual result. If the VM cannot reach this shell, restore its snapshot and document that limitation rather than modifying its boot files.

### 3. Test one controlled write

If the root filesystem is read-only, remount it:

```bash
mount -o remount,rw /
```

Verify the options again with `findmnt`. Check that the proposed practice file does not already exist:

```bash
ls /root/lab-recovery-note.txt
```

Only if it is absent, create and read it:

```bash
printf 'Recovery exercise only\n' > /root/lab-recovery-note.txt
cat /root/lab-recovery-note.txt
```

Do not change passwords, accounts, display managers, or package configuration. The learning objective is filesystem state, not an unrelated repair.

### 4. Explain the service limitation

Compare PID 1 here with the normal boot from Lab 01. Explain why commands that contact a running systemd manager can fail when Bash is PID 1. Some tools can still edit files offline; that does not mean their normal runtime services exist. Use the case study's D-Bus and interactive configuration problems as examples, without assuming that every warning has the same cause.

## Evidence and cleanup

Save the PID 1 result, mount options before and after, and the practice file's contents. Remove only the file you created:

```bash
rm /root/lab-recovery-note.txt
sync
exec /sbin/init
```

The final command attempts to hand control to the normal init program. If it fails, use the VM's snapshot recovery rather than experimenting on a real workstation. Once normal boot completes, verify systemd as PID 1 and the absence of the practice file; reboot normally to clear the temporary boot parameter.

**Completion criterion:** explain the shell's limitations and demonstrate return to the original VM state.
