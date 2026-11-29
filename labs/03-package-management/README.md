# Lab 03: Audit packages and compare available versions

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Distinguish package state, repository availability, and hardware compatibility. Produce an evidence-based package assessment before proposing an installation or upgrade.

## Environment

Use Kali or Debian with APT and dpkg. The inspection commands are read-only. Kali desktop metapackage names may not exist on Debian; record that difference instead of adding Kali repositories to a Debian system. No graphics driver installation is required for this exercise.

## Exercises

### 1. Audit the package database

Run:

```bash
dpkg --audit
dpkg -l lightdm gdm3 sddm
```

On Kali, also run:

```bash
dpkg -l 'kali-desktop-*'
```

Use the status legend printed by dpkg to interpret each line. For example, `ii` indicates the requested install state and installed package state. An empty audit result means that the audit did not report the package inconsistencies it checks; it does not certify every program, driver, or configuration as healthy. Consult the [dpkg manual](https://manpages.debian.org/trixie/dpkg/dpkg.1.en.html).

### 2. Compare installed and candidate versions

```bash
apt-cache policy lightdm
apt-cache policy nvidia-driver
apt-cache policy nvidia-open-kernel-dkms
apt-cache search nvidia-open
```

Record the installed version, candidate version, and source for each available package. Keep `none`, no matches, and command errors in your notes. These are different observations, and a misspelled package name can imitate a missing package.

APT's cache can be stale. If you are using a disposable VM and need a current comparison, run `sudo apt update`, inspect any errors, and repeat the queries. Updating the package lists does not perform a full system upgrade. The [APT cache manual](https://manpages.debian.org/trixie/apt/apt-cache.8.en.html) explains what these queries inspect.

### 3. Preview a change without installing it

Choose an ordinary package already present in the VM, such as Bash:

```bash
apt-get --simulate install bash
```

List what the simulation proposes to install, upgrade, or remove. An unchanged result is valid. Explain why reviewing a dependency plan is useful before a repair, and why a simulation alone does not prove a later installation will succeed.

### 4. Review the incident's version decision

Read the NVIDIA package section of the case study. Create a table separating the repository candidate observed during that incident from your current candidate. Explain what additional vendor evidence would be necessary before asserting that either version supports a particular GPU. Package availability, successful download, and hardware compatibility are separate questions.

## Evidence to save

- Date, distribution, and package-list refresh outcome.
- Audit result and relevant package states.
- Installed/candidate/source comparison.
- Simulation output and your proposed next diagnostic step.

Remove personal mirror credentials or internal repository URLs from published output. Do not publish a full configuration dump when a small excerpt proves the point.

## Validation and cleanup

Confirm that no packages were installed or removed. If you refreshed package lists, document that metadata change. The exercise passes when your conclusions distinguish what dpkg knows, what APT offers, and what has actually been verified on hardware.
