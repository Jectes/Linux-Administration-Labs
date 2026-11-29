<div align="center">

# Linux Administration Labs

**System recovery · Troubleshooting · Hardware diagnostics**

![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Case studies](https://img.shields.io/badge/Documented_Cases-01-2563EB?style=for-the-badge)
![Practice labs](https://img.shields.io/badge/Practice_Labs-09-475569?style=for-the-badge)

**Joseph Gonzalez**

</div>

Real Linux problems, the evidence collected while investigating them, and the changes that restored functionality. This repository grows as I encounter new issues and turn them into documented case studies and repeatable practice exercises.

The first case started with a black screen on Kali Linux and ended with a visible graphical login. Along the way it became a practical lesson in GRUB, systemd, Xorg, hybrid graphics, kernel modules, and knowing what a diagnostic result actually proves.

## Start here

| Resource | What you will find |
| --- | --- |
| [Kali black-screen recovery](case-studies/kali-black-screen/README.md) | The incident, competing explanations, diagnostic decisions, remediation, and remaining validation |
| [Evidence and verification](case-studies/kali-black-screen/evidence/README.md) | A redacted original photograph and selected technical transcriptions, with limits on what each establishes |
| [Diagnostic command reference](reference/diagnostic-commands.md) | Commands grouped by the question they answer |
| [Practice labs](#practice-labs) | Nine exercises derived from the investigation |
| [Add a future incident](CONTRIBUTING.md) | A repeatable workflow and templates for the next problem |

## Featured case: Kali black-screen recovery

**Problem:** Kali booted without a usable graphical login on an AMD/NVIDIA hybrid system.

**Work performed:** Recovered terminal access, inspected package and service state, traced Xorg initialization errors, checked GPU binding and display connectors, tested and backed up an AMD-only configuration, and installed a compatible NVIDIA driver using open kernel modules.

**Verified outcome:** The NVIDIA management utility responded, DKMS reported the module installed for the tested kernel, and a graphical login became visible. Desktop-session login, normal reboot persistence, suspend/resume, audio, and EGL application behavior remain unverified in the captured record.

**Conclusion:** The investigation isolated a graphics/display initialization problem. It did not prove a particular Nouveau defect or MUX setting, and it did not establish the three installed desktop environments as the cause.

[Read the full case study →](case-studies/kali-black-screen/README.md)

## Practice labs

These are **prepared exercises, not nine independently completed projects**. Each workbook includes objectives, commands or evidence-review tasks, interpretation questions, and completion criteria. Boot and service experiments belong in a disposable VM with a snapshot. Hardware observations use the actual device or the case evidence.

| Lab | Topic | Skill to demonstrate |
| --- | --- | --- |
| [01](labs/01-boot-and-grub/README.md) | Boot and GRUB | Use temporary boot options and verify the resulting target |
| [02](labs/02-emergency-shell/README.md) | Emergency shell | Understand PID 1, root filesystem state, and recovery-shell limitations |
| [03](labs/03-package-management/README.md) | Package management | Interpret package state, available versions, and an upgrade simulation |
| [04](labs/04-systemd-services/README.md) | systemd services | Diagnose a failing test service and validate the repair |
| [05](labs/05-desktops-and-display-managers/README.md) | Desktop stack | Separate desktop sessions, display managers, and graphics drivers |
| [06](labs/06-xorg-logs/README.md) | Xorg logs | Find the originating error and explain a PCI BusID |
| [07](labs/07-gpu-and-drm/README.md) | GPU and DRM | Distinguish hardware detection, driver binding, and connector state |
| [08](labs/08-kernels-and-dkms/README.md) | Kernels and DKMS | Match a running kernel to headers and an installed module |
| [09](labs/09-firmware-triage/README.md) | Firmware triage | Separate observations from causal explanations |

## Topics for future cases

This repository is open to more than graphics repairs: boot failures, package conflicts, storage and mounting, permissions, networking and DNS, service configuration, firmware, backups, and recovery. A new case is added when there is an actual problem and evidence to document; this list does not represent completed work.

## How results are documented

- **Observed:** visible output or behavior captured during the investigation.
- **Inferred:** an explanation supported by the observations, with uncertainty stated.
- **Pending:** a check that has not yet been recorded.
- **Practice:** an exercise prepared for a later run, with no fabricated results.

Published evidence omits private prompts and identifiers. The retained image is a cropped, redacted original photograph. Text excerpts are labeled as transcriptions; they are not reconstructed terminal screenshots.

Commands and driver versions in a case describe that environment at that time. Check the current distribution and vendor documentation before applying a repair to another system.

## Related portfolio

[Ethical Hacking Labs](https://github.com/Jectes/Ethical-Hacking-Labs) · [GitHub profile](https://github.com/Jectes)

*Troubleshooting and documentation were AI-assisted. Commands were executed and outcomes observed on the test system; the write-up preserves unresolved questions and incomplete validation.*
