# Evidence ledger

[Back to the case study](../README.md)

The source material consists of photographs taken during the repair and the contemporaneous troubleshooting conversation. There is no complete exported log bundle. This page makes the distinction explicit so a reader can judge the strength of each conclusion.

## Publication method

One original photograph is included as a previously cropped, redacted image. It shows only screen content, with the identifying login field obscured. The file was reviewed for visible personal information and contains no EXIF metadata.

The other original photographs are not included: several still showed the laptop, surroundings, identifying shell prompts, or a filesystem identifier after the earlier cropping pass. Relevant technical text appears below as selected transcriptions. Prompts, hostnames, timestamps, and unrelated lines are omitted; whitespace and line wrapping may be normalized. These excerpts are not full logs and are not generated screenshots.

## Evidence index

| ID | Evidence | Source strength | What it establishes |
| --- | --- | --- | --- |
| E01 | `dpkg --audit` returned to the prompt without output | Reviewed original crop | No package-audit issue was reported by that command at that moment |
| E02 | LightDM failure and restart limit | Reviewed original crop; excerpt below | The enabled service failed repeatedly |
| E03 | Xorg framebuffer error | Reviewed original crop; excerpt below | X server initialization failed in the selected graphics path |
| E04 | AMD PCI device with `amdgpu` bound | Reviewed original crop; excerpt below | Hardware enumeration and driver binding |
| E05 | eDP connector reported disconnected | Reviewed original crop; excerpt below | That connector's reported state during the test |
| E06 | Matching header packages and running kernel | Reviewed original photograph; excerpt below | Kernel/header alignment for the final driver build |
| E07 | NVIDIA-SMI responded with driver `620.73.04` | Reviewed original photograph; selected fields below | GPU management communication after installation |
| E08 | DKMS entry marked installed | Reviewed original photograph; excerpt below | Module installation for the listed kernel and architecture |
| E09 | Graphical login visible | [Public original crop](graphical-login-restored.jpg) | A visible greeter on one screen |
| E10 | Both displays visible, all AMD connectors disconnected, installer choices, and Secure Boot state | Contemporaneous session record; not independently demonstrated by the public crop | Additional context with a lower independently reviewable evidence level |

## Selected diagnostic transcriptions

### E02 — LightDM failure

Selected status and journal fragments, with identifying fields omitted:

```text
enabled
status=1/FAILURE
Start request repeated too quickly.
start-limit-hit
```

The restart counter shown in the original was 5. Enablement and successful operation are different states. The restart limit was a consequence of repeated failed starts.

### E03 — Xorg initialization

```text
Cannot run in framebuffer mode. Please specify busIDs
for all framebuffer devices
```

The original also reported server termination with error 1 and referenced `/var/log/Xorg.0.log`. This is the originating error investigated after the LightDM status check.

### E04 — AMD device binding

Selected fields from PCI output:

```text
6a:00.0 VGA compatible controller [0300]
Granite Ridge [Radeon Graphics] [1002:13c0]
Kernel driver in use: amdgpu
```

The address and device identifier are hardware-enumeration details, not a unique serial number. A bound driver alone does not prove a working connector or visible image.

### E05 — Internal connector

Recorded command:

```bash
cat /sys/class/drm/card0-eDP-1/status
```

Recorded result:

```text
disconnected
```

The associated modes query had no displayed entries before the next prompt. The crop only shows the eDP query; the later all-connectors observation comes from the session record. Neither observation proves a particular firmware MUX mode.

### E06 — Kernel and headers

The original photograph showed these packages being configured:

```text
linux-headers-7.2.15+kali-common
linux-headers-7.2.15+kali-amd64
```

The subsequent `uname -r` output in that same original photograph was:

```text
7.2.15+kali-amd64
```

The package-version suffix shown was `7.2.15-1kali1`. A package version and the running kernel release string are related but are not the same field.

### E07 — NVIDIA management communication

Selected fields from the `nvidia-smi` photograph:

| Field | Observed value |
| --- | --- |
| NVIDIA-SMI version | `620.73.04` |
| Driver version | `620.73.04` |
| GPU name | Shown in abbreviated form as an NVIDIA GeForce RTX 5070-series device |
| Total GPU memory | `12227 MiB` |

The exact full GPU product name is supplied by the troubleshooting record, not reconstructed from the abbreviated photo field. The command's response does not prove a working desktop or EGL application.

### E08 — DKMS module installation

Selected output, with spacing normalized:

```text
nvidia/620.73.04, 7.2.15+kali-amd64, x86_64: installed
```

This records an installed module for that kernel. It does not guarantee a future rebuild or a successful boot with another kernel.

### E09 — Visible graphical login

![Original cropped photograph of the visible Kali login form with the identifying field obscured](graphical-login-restored.jpg)

The image shows a graphical login form. It does not demonstrate a completed login, both displays simultaneously, or a post-reboot result.

## Details deliberately left unconfirmed

- No specific Nouveau defect was isolated.
- No firmware MUX setting was inspected and documented.
- No completed XFCE session login was captured.
- No normal reboot, suspend/resume, audio, or EGL application validation was captured.

Future evidence should be added as a new dated observation rather than used to retroactively strengthen what was known during the original repair.
