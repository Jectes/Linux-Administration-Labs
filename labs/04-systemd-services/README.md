# Lab 04: Diagnose a failing systemd service

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Reproduce a service failure, identify its exit status, observe restart limiting, and verify a correction. Use a dedicated test service so that the exercise does not interrupt networking or the desktop.

## Environment

Use a disposable Kali or Debian VM with systemd running as PID 1, sudo access, and a snapshot. All modifications below belong to a new practice service. The exercise does not alter LightDM, GDM, SDDM, or any production unit.

## Exercises

### 1. Create an isolated failure

Check the name before creating anything:

```bash
systemctl cat lab-failure.service
```

Continue only if no existing unit has that name. Open the new file:

```bash
sudo nano /etc/systemd/system/lab-failure.service
```

Enter:

```ini
[Unit]
Description=Linux administration practice failure
StartLimitIntervalSec=60
StartLimitBurst=3

[Service]
Type=oneshot
ExecStart=/usr/bin/false
RemainAfterExit=yes
Restart=on-failure
RestartSec=1s
```

The program deliberately returns an unsuccessful exit status. The unit requests retries but limits how many starts can occur in one minute. It has no installation section and is not enabled at boot. See the [service configuration reference](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) and [unit rate-limit settings](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html#StartLimitIntervalSec=interval).

### 2. Read the failure evidence

```bash
sudo systemctl daemon-reload
sudo systemctl start lab-failure.service
```

An error from the start command is intentional. After several seconds, inspect:

```bash
systemctl status lab-failure.service --no-pager
sudo journalctl -b -u lab-failure.service --no-pager
```

Record the first process exit and the later restart-limit result. If the unit is still waiting for a retry, inspect it again after the retries complete. Explain the difference between the original failure and systemd's decision to stop retrying. Resetting the failed state alone cannot make `/usr/bin/false` succeed.

### 3. Correct and verify

Reopen the file and change only this line:

```ini
ExecStart=/usr/bin/true
```

Then run:

```bash
sudo systemctl daemon-reload
sudo systemctl reset-failed lab-failure.service
sudo systemctl start lab-failure.service
systemctl status lab-failure.service --no-pager
```

With this configuration, success should appear as `active (exited)` because the oneshot process finishes and `RemainAfterExit` retains the active state. Record your actual result. Do not describe it as a continuously running background process. The [systemctl manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) explains the management and state-inspection commands.

### 4. Apply the reasoning to LightDM

Compare this controlled result with the incident's `start-limit-hit`. What underlying log was needed there? Why could an active display manager still fail to produce a visible login screen? Separate service state from the function the user needs.

## Evidence and cleanup

Save the unit definition, failure excerpt, corrected line, and final status. Remove only the practice unit:

```bash
sudo systemctl stop lab-failure.service
sudo systemctl reset-failed lab-failure.service
sudo rm /etc/systemd/system/lab-failure.service
sudo systemctl daemon-reload
```

Confirm that `systemctl cat lab-failure.service` no longer finds it. Historical journal entries may remain; they are evidence of the exercise, not a remaining service installation.

**Completion criterion:** document the root failure, retry limit, successful correction, and cleanup.
