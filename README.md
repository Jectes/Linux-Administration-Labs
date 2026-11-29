<div align="center">

# Linux Case Studies

**Real incidents · Troubleshooting hurdles · Working solutions**

![Linux](https://img.shields.io/badge/Linux-Case_Studies-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Joseph Gonzalez**

</div>

A record of Linux problems I encounter and resolve. Each case documents the symptoms, troubleshooting hurdles, commands, and outcome. New cases will be added as real incidents occur.

## Case studies

| Case | Problem and outcome |
| --- | --- |
| [Kali Linux Screen Recovery](case-studies/kali-black-screen/README.md) | Recovered a Kali installation that booted to a black screen on an AMD/NVIDIA system. The graphical system is now operational on the laptop and external monitor. |

The first investigation followed GRUB edits with **E**, a temporary Nouveau blacklist to recover terminal access, LightDM and Xorg diagnosis, and installation of a compatible NVIDIA driver with open kernel modules and DKMS. The full case includes the unsuccessful attempts and final repair without reinstalling Kali.

**Topics:** GRUB, terminal recovery, package management, systemd, Xorg, hybrid graphics, NVIDIA drivers, kernel headers, and DKMS.

## Related portfolio

[Ethical Hacking Labs](https://github.com/Jectes/Ethical-Hacking-Labs) · [GitHub profile](https://github.com/Jectes)
