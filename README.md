<div align="center">

# Linux Case Studies

**Real problems · Troubleshooting notes · Results and lessons**

![Linux](https://img.shields.io/badge/Linux-Case_Studies-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Joseph Gonzalez**

</div>

These are Linux problems I run into while setting up and using my own systems. Each case records what went wrong, what I checked, what I tried, and what happened. I include the unsuccessful attempts and anything still unresolved so the steps make sense to someone working through a similar problem.

## Case studies

| Case | Problem and current outcome |
| --- | --- |
| [Kali Linux Screen Recovery](case-studies/kali-black-screen/README.md) | Recovered terminal access and a graphical session on an AMD/NVIDIA laptop. Both displays worked during troubleshooting; the black screen returned after a later reboot. The recovery procedure remains documented as the working solution for now. |

The first case covers editing the Kali boot entry with **E** from the GRUB menu, temporarily blocking Nouveau to reach a normal text login, checking LightDM and Xorg, and installing compatible NVIDIA open kernel modules with DKMS.

Each write-up follows the same structure: **problem, environment, investigation, troubleshooting, solution, verification, and lessons learned**. I will add cases as I encounter new problems and update existing ones when I have another confirmed result.

**Topics:** GRUB, terminal recovery, package management, systemd, Xorg, hybrid graphics, NVIDIA drivers, kernel headers, and DKMS.

## Related portfolio

[Ethical Hacking Labs](https://github.com/Jectes/Ethical-Hacking-Labs) · [GitHub profile](https://github.com/Jectes)
