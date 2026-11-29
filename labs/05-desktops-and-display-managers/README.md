# Lab 05: Map the desktop and login components

**Status:** Practice exercise — not yet independently completed.

[Linux Administration](../../README.md) · [Related case study](../../case-studies/kali-black-screen/README.md)

## Objective

Identify what is installed, what starts the graphical login, and what desktop a user actually runs. Avoid treating desktop environments, display managers, and graphics drivers as interchangeable components.

## Environment

Use a Kali desktop VM or an existing Linux workstation for read-only inspection. A Debian desktop can also be used, although Kali metapackages will be absent. Do not install additional desktops just to complete the inventory.

| Component | Role | Examples in the case |
|---|---|---|
| Desktop environment | Provides the user's desktop tools and session | XFCE, GNOME, KDE Plasma |
| Display manager | Presents graphical login and launches sessions | LightDM, GDM, SDDM |
| Display server | Coordinates graphical clients and display/input access | Xorg in this investigation |
| Kernel graphics driver | Connects the operating system to GPU hardware | AMDGPU, Nouveau, NVIDIA modules |

## Exercises

### 1. Inventory installed components

Run separately:

```bash
dpkg -l lightdm gdm3 sddm
dpkg -l 'kali-desktop-*'
ls /usr/share/xsessions
ls /usr/share/wayland-sessions
```

Record missing packages or directories. A session directory describes available session entries, not proof that every session launches successfully. A system using only one display protocol may lack the other directory.

### 2. Identify the configured login manager

```bash
systemctl status display-manager --no-pager
readlink -f /etc/systemd/system/display-manager.service
cat /etc/X11/default-display-manager
```

Compare the service alias and the configuration file if both exist. A missing file should be investigated in the context of that distribution and installation. It is not sufficient by itself to diagnose a black screen. Note whether the service is active, failed, or absent, and keep that observation separate from whether a login is visible.

### 3. Inspect the session default

```bash
update-alternatives --query x-session-manager
```

Record the selected value and whether it is in automatic or manual mode. The [alternatives manual](https://manpages.debian.org/trixie/dpkg/update-alternatives.1.en.html) explains how these default command links work. A user's session choice or display-manager configuration can affect which session is launched; the alternatives value alone does not prove the current desktop.

From a terminal inside the graphical desktop, compare:

```bash
echo "$XDG_CURRENT_DESKTOP"
echo "$XDG_SESSION_TYPE"
```

These variables may be empty or describe a text session when run from a console. Label the environment in which you collected them.

### 4. Evaluate the original hypothesis

Explain why having three desktop packages installed did not establish the cause of this incident. Also explain why coexistence should not be treated as universally conflict-free: [Kali's desktop documentation](https://www.kali.org/docs/general-use/switching-desktop-environments/) describes configuration caveats for KDE alongside other desktops. Evidence must connect a particular conflict to the observed failure.

## Evidence to save

Create a small table containing installed desktops, installed login managers, the configured manager, session default, and observed current session. Add one paragraph explaining how each finding was verified.

## Validation and cleanup

All exercises are observational; no services need restarting. Completion means accurately mapping the layers and identifying which facts remain unknown. If you choose to test an already installed alternate session, save work first and record the original selection so you can restore it at the next login.
