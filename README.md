<div align="center">

# Linux Case Studies

**Real problems · Troubleshooting notes · Results and lessons**

![Linux](https://img.shields.io/badge/Linux-Case_Studies-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Joseph Gonzalez**

</div>

These are Linux problems I run into while setting up and using my own systems. Each case records what went wrong, what I checked, what I tried, and what happened. I include the unsuccessful attempts and anything still unresolved so the steps make sense to someone working through a similar problem.

## Case studies

| No. | Case | Problem and recorded outcome |
| --- | --- | --- |
| **1** | [Kali Linux Screen Recovery](case-studies/kali-black-screen/README.md) | Restored graphical boot on an AMD/NVIDIA laptop. After recovering the graphics driver, I saved the Nouveau blacklist in GRUB and verified normal startup. |
| **2** | [Kali Desktop Recovery from a Read-Only Root Filesystem](case-studies/kali-read-only-root/README.md) | Restored a writable root filesystem and the Kali desktop by remounting `/` and restarting LightDM. Windows also booted without a black screen afterward. The original cause and a lasting fix remain unconfirmed. |

The first case covers editing the Kali boot entry with **E** from the GRUB menu, temporarily blocking Nouveau to reach a normal text login, checking LightDM and Xorg, and installing compatible NVIDIA open kernel modules with DKMS. The final step saves `module_blacklist=nouveau` in `/etc/default/grub` and runs `sudo update-grub` so the working setting is applied during normal startup.

The second case covers a later boot into a terminal with a read-only root filesystem, failed services, and journal write errors. It records the successful remount and LightDM restart, the Windows improvement reported afterward, and the checks still needed to establish a lasting fix.

Each write-up follows the same structure: **problem, environment, investigation, troubleshooting, solution, verification, and lessons learned**. I will add cases as I encounter new problems and update existing ones when I have another confirmed result.

**Topics:** GRUB, terminal recovery, ext4 filesystems, mount options, boot logs, systemd, LightDM, package management, Xorg, hybrid graphics, NVIDIA drivers, kernel headers, and DKMS.

## Related portfolio

[Ethical Hacking Labs](https://github.com/Jectes/Ethical-Hacking-Labs) · [GitHub profile](https://github.com/Jectes)
