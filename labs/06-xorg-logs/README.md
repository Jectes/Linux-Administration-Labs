# Lab 06: Trace a graphical failure through Xorg logs

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Follow a display-manager failure to its underlying X server evidence. Distinguish a fatal startup error from informational messages and from a running server that has no visible output.

## Environment

Use the case study as the required evidence set. Optional live inspection requires a Linux system actually running Xorg. A Wayland session may not have the same files; absence of an Xorg log does not establish a system failure. This exercise creates no Xorg configuration and restarts no graphical services.

## Exercises

### 1. Identify the correct log source

On a system using LightDM, inspect:

```bash
sudo journalctl -b -u lightdm --no-pager
sudo ls /var/log/lightdm
```

If the listed files exist, read them:

```bash
sudo less /var/log/lightdm/lightdm.log
sudo less /var/log/lightdm/x-0.log
```

Press **Q** to leave the pager. File locations depend on how Xorg was started. Other useful candidates are `/var/log/Xorg.0.log` and the user's `.local/share/xorg` directory. Inspect the actual installation before assuming a path. Confirm that timestamps and boot context match the failure you are analyzing.

### 2. Extract the failure chain

From the case study, write the sequence from LightDM starting the X server to the fatal framebuffer/BusID message. Quote only the short relevant excerpt and add your interpretation below it. The service exit status establishes that startup failed; the X server log provides a more specific reason.

Explain why the last visible boot message is not automatically the failing component. Logs from different processes can interleave, and a console may stop updating while other work continues.

### 3. Interpret the AMD configuration experiment

Review the recorded PCI address `6a:00.0`. Convert only its hexadecimal bus component to decimal:

```bash
printf '%d\n' 0x6a
```

The resulting bus value is 106, explaining the historical `PCI:106:0:0` setting. The [Xorg configuration manual](https://manpages.debian.org/trixie/xserver-xorg-core/xorg.conf.5.en.html) documents device sections and BusID selection. This address belongs to the incident hardware; it is not a value to copy onto another machine.

Explain what changed after that experiment and what did not. A running Xorg process was progress, but a visible login had not yet been demonstrated. Connector observations and the later NVIDIA checks answered different questions.

### 4. Build a diagnostic decision table

Create rows for these observations: display manager failed; Xorg fatal error; Xorg running; connector disconnected; login visible. For each, record the next evidence to collect and one conclusion that would be premature. Include the normal virtual-terminal switch message seen later in the incident, which by itself does not certify graphics health.

## Evidence and validation

Save a concise failure timeline, relevant log excerpts, the BusID calculation, and your decision table. Replace usernames, hostnames, and identifiers unrelated to the diagnosis with explicit redaction labels.

**Completion criterion:** explain the immediate Xorg failure without claiming that the log alone proves a defective GPU, a MUX setting, or a particular driver's underlying bug. No cleanup is required because the exercise changes no system configuration.
