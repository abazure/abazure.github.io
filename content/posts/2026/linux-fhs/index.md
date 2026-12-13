---
title: "Understanding the Standard Linux Directory Structure"
date: 2026-05-07
tags: ["linux", "sysadmin"]
cover: "linuxdir.webp"
description: "Linux uses the Filesystem Hierarchy Standard (FHS) as the standard for its directory structure"
aliases: ["/posts/mengenal-struktur-direktori-standar-linux/"]
---

## Introduction
When first using Linux, many people are confused by all the folders such as `/bin`, `/etc`, `/usr`, or `/var`. Unlike other operating systems that look simpler, Linux has a highly organized directory structure with standard rules.

Imagine if everything in a house were placed at random with no dedicated spot. We would surely struggle to find clothes, books, or a particular tool. Linux works on the same principle. Every file and program is placed in a location with a specific purpose so the system stays tidy, manageable, and consistent.

To keep that order, Linux uses a standard called the *Filesystem Hierarchy Standard (FHS)*.

## What Is the Filesystem Hierarchy Standard (FHS)?
The **Filesystem Hierarchy Standard (FHS)** is a standard that defines the main directory structure of Linux and UNIX operating systems.

It was originally maintained by the Free Standards Group, and is now managed by The Linux Foundation.

The main goals of FHS are:

- Making file locations predictable
- Making it easier for system administrators to manage servers
- Helping applications know the correct place to store files
- Keeping Linux distributions consistent with each other

Most Linux distributions such as Ubuntu, Debian, Fedora, Arch Linux, and CentOS follow this standard, although there are sometimes slight differences in implementation.

## Main Linux Directory Structure
Here are the important directories commonly found on a Linux system.

![Linux Directory Structure](image.webp)

| Directory | Purpose |
|---|---|
| `/` | Root, the top directory of the whole filesystem |
| `/bin` | Essential binaries for basic commands such as `ls`, `cp`, `mv`, `rm` |
| `/boot` | Files needed for booting, such as the kernel and GRUB |
| `/dev` | Special files for hardware/devices |
| `/etc` | System configuration files |
| `/home` | Home directories for regular users |
| `/lib` | Essential libraries needed by programs in `/bin` and `/sbin` |
| `/lib64` | 64-bit libraries for systems that support 64-bit applications |
| `/media` | Mount point for removable media such as USB drives or CD/DVD |
| `/mnt` | Temporary mount point for external filesystems |
| `/opt` | Location for isolated third-party software |
| `/proc` | Virtual filesystem with kernel and process information |
| `/run` | Runtime data since the system booted |
| `/sys` | Pseudo-filesystem for devices, drivers, and kernel modules |
| `/root` | Home directory of the superuser/root |
| `/sbin` | Essential binaries for system administration |
| `/srv` | Data served by system services such as web or FTP |
| `/tmp` | Directory for temporary files |
| `/usr` | Multi-user applications, utilities, and additional libraries |
| `/var` | Frequently changing data such as logs, caches, and databases |


## Conclusion

The Linux directory structure exists so the system stays organized, consistent, and easy to manage.

By understanding the standard Linux directory structure:

- Administrators can do maintenance more easily
- Developers can more easily decide where application files belong
- Users can understand a Linux system more easily

The Filesystem Hierarchy Standard (FHS) is an important foundation that keeps Linux distributions consistent, so the system remains easy to understand and use.
