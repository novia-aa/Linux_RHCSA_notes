# Linux Fundamentals — System Architecture & Boot Process

This document summarizes core Linux concepts.
The focus is on **system architecture**, **boot process**, and **foundational components**
required for Linux system administration.

---

## 1. Linux Kernel

The **kernel** is the core of the Linux operating system.

### Responsibilities
- Manages **CPU scheduling**
- Controls **memory management**
- Handles **device drivers**
- Provides **system calls** for applications
- Manages **process lifecycle**

> The kernel acts as the **bridge between hardware and user-space applications**.

Applications **never access hardware directly** — they interact with the kernel instead.

---

## 2. Linux Distribution

A **Linux distribution** (distro) is a complete operating system built around the Linux kernel.

### A distribution includes:
- Linux kernel
- Bootloader
- Init system (e.g., systemd)
- Package manager
- System utilities
- Desktop environment (optional)

Examples:
- Rocky Linux / AlmaLinux (RHEL-compatible)
- Ubuntu
- Debian

> RHCSA focuses on **RHEL-compatible distributions**.

---

## 3. Boot Loader

The **boot loader** is responsible for loading the Linux kernel into memory.

### Common boot loaders
- GRUB2 (used in modern Linux systems)

### Responsibilities
- Presents boot menu
- Loads the kernel
- Loads the initial RAM disk (initramfs)
- Passes kernel parameters

---

## 4. Linux Boot Process (Step-by-Step)

```text
Power On
  ↓
BIOS / UEFI
  ↓
MBR / EFI System Partition
  ↓
Boot Loader (GRUB2)
  ↓
Linux Kernel
  ↓
Initial RAM Disk (initramfs)
  ↓
systemd (PID 1)
  ↓
System Services
  ↓
Login Prompt (getty)
  ↓
Shell or Graphical Environment
