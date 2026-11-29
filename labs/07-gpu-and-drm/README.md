# Lab 07: Map GPUs, drivers, and display connectors

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Trace a graphics device from PCI enumeration to its bound kernel driver and DRM connectors. Explain why detecting a GPU is different from producing an image on a particular screen.

## Environment

Use read-only inspection on a personal Linux system, or review the incident evidence without executing hardware commands. A normal VM usually exposes virtual graphics rather than the host's physical GPU topology. Do not enable GPU passthrough or change firmware settings merely to reproduce this case.

## Exercises

### 1. Identify each graphics device

```bash
lspci -nnk
```

Find the VGA, 3D, and display-controller entries. Record the PCI address, vendor/device identifiers, and `Kernel driver in use` for each. Distinguish that field from `Kernel modules`, which lists potentially relevant modules and does not by itself establish which driver is bound.

To inspect one known address more clearly, use the following example only after replacing it with an address from your own output:

```bash
lspci -nnk -s 01:00.0
```

### 2. Connect the PCI and DRM views

```bash
ls /dev/dri
ls /sys/class/drm
```

For each actual card entry, inspect its device link. For example, if `card0` exists:

```bash
readlink -f /sys/class/drm/card0/device
```

Match its PCI address to the first step. Do not assume that `card0` always represents AMD or that numbering stays the same after reboot. A render node permits rendering-related access; its presence does not prove that an internal panel is connected. See the [kernel DRM interface documentation](https://docs.kernel.org/gpu/drm-uapi.html).

### 3. Read connector state without changing it

```bash
grep -H . /sys/class/drm/card*-*/status
```

This includes each filename beside its reported status, preserving the connector-to-result mapping. If the shell finds no matching paths, document that limitation. Read the modes for a connector that actually exists; the incident's example was:

```bash
cat /sys/class/drm/card0-eDP-1/modes
```

Record the status, available modes, driver, and whether the screen is visibly working at that moment. An empty modes file and `disconnected` status describe the driver's current view. They do not independently prove a physical wiring fault or a particular MUX setting.

### 4. Compare different validation levels

If NVIDIA tools are already installed, run:

```bash
nvidia-smi
```

In an existing Xorg desktop session, optionally run `xrandr --query` to inspect the display configuration available to that X server. Do not install drivers or force a display-server connection for this exercise.

Build a table separating: GPU enumerated, kernel driver bound, connector detected, visible login, and successful desktop session. Explain which evidence supports each level. The incident demonstrated why a service and GPU can respond before the user has a usable screen.

## Evidence and validation

Save a compact hardware/driver/connector map. Redact hostnames, UUIDs, and other unnecessary identifiers from published output. Complete the exercise when every conclusion is tied to an observation and unsupported routing hypotheses are labeled as hypotheses. No configuration rollback is needed because no state-changing command is used.
