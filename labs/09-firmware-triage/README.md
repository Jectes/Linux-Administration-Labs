# Lab 09: Separate firmware warnings from the main incident

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Classify kernel messages by hardware subsystem, identify what evidence is needed to investigate missing firmware, and avoid assigning causality to the most alarming text on the screen.

## Environment

Use the supplied case study and optionally a personal Linux system for read-only log inspection. No firmware update, package installation, BIOS change, or device reset is part of this exercise. Missing log messages are a valid outcome on different hardware.

## Exercises

### 1. Gather messages from the relevant boot

```bash
sudo journalctl -b -k
```

Use the pager's search function to find `firmware`, `cs35l41`, or `ACPI`; press **Q** to exit. For a focused firmware search, use:

```bash
sudo journalctl -b -k -g firmware --no-pager
```

Keep the timestamp, device or driver name, exact requested filename, and error context together. If previous-boot logs are available, `journalctl --list-boots` can help select the correct record. Do not compare messages from different boots without labeling them. The [journalctl reference](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) documents boot and kernel filtering.

### 2. Classify the incident evidence

Create a table with three categories: ACPI messages, Cirrus CS35L41 audio-related firmware messages, and graphics initialization evidence. For each, state the observed message, the subsystem involved, the user's functional symptom, and whether a causal connection was demonstrated.

Explain why an audio-related firmware problem may remain unresolved after a visible graphical login is restored. Also explain why restoring graphics does not prove the audio warning is harmless. Each issue needs its own functional test and follow-up record.

### 3. Investigate a firmware filename

If a log requests a Cirrus firmware file, inspect what is already present:

```bash
ls /lib/firmware/cirrus
dpkg -l firmware-cirrus
apt-cache policy firmware-cirrus
```

Only when that package is installed, list its contents:

```bash
dpkg -L firmware-cirrus
```

Compare the exact requested basename with the installed files, including compressed variants where supported. A package with a plausible name is not proof that it supplies firmware for a particular device revision. A missing directory or package should be recorded rather than automatically repaired.

The [kernel firmware search-path documentation](https://docs.kernel.org/driver-api/firmware/fw_search_path.html) explains where firmware loading looks by default. Distribution layouts may use symlinks between `/lib` and `/usr/lib`; inspect the actual path before claiming a file is absent.

### 4. Propose one justified next step

Write a short investigation note containing the exact missing item, applicable hardware context, candidate package or upstream source, and the test that would establish success. For the original incident, keep audio validation and normal graphical reboot validation separate. Avoid disabling ACPI or installing an unverified firmware bundle merely because warnings are visible.

## Evidence and validation

Save only relevant log excerpts and your classification table. Remove unrelated device serial numbers, usernames, and network identifiers from public evidence. The exercise is complete when your proposed next step tests a specific hypothesis and your report clearly distinguishes an unresolved warning from a confirmed cause. No cleanup is needed because all commands inspect existing state.
