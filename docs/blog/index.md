---
title: Blog
description: Practical notes on Linux, development tools, and desktop systems
sidebar: false
aside: false
---

# Blog

## 2026

### [Manjaro Black Screen After an Update - NVIDIA Module Version Mismatch, and an X11 Session That Was Gone Before the Reboot](./2026-11-24-manjaro-update-black-screen-nvidia-mismatch-x11-removed.md)

`2026-11-24` · Manjaro · NVIDIA · KDE · X11

A Plasma X11 desktop went black during a pamac update and an AI assistant fixed it over SSH: the NVIDIA user-space driver and the kernel module had different versions, which a reboot solves; before the reboot the assistant found that the update had removed the X11 session, so Plasma was put back to 6.7.5 and pinned.

### [Installing Manjaro on an Optimus Laptop - Black Screens, a Portable Monitor, Random Freezes, and the Move to Wayland](./2026-10-01-manjaro-install-on-an-optimus-laptop.md)

`2026-10-01` · Manjaro · NVIDIA · AMD · Wayland

A fresh Manjaro KDE install on an AMD iGPU + RTX 5060 laptop whose internal panel sits on the iGPU: GRUB black screen, mismatched NVIDIA modules, a greeter that only lit the external monitor, and X11 AMDGPU fence deadlocks - moving to Wayland fixed the greeter and the fence deadlocks, but later amdgpu pageflip freezes proved it does not fix everything.

### [Manjaro Black Screen Shows Only loadkmap short read, but the NVIDIA Kernel Module Is Missing](./2026-08-11-manjaro-nvidia-black-screen.md)

`2026-08-11` · Manjaro · NVIDIA · System Recovery

A Manjaro black screen showed only `loadkmap: short read`; TTY diagnostics revealed and restored an NVIDIA kernel module removed during orphan-package cleanup.
