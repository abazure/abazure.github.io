---
title: "Understanding Processes in Linux"
date: 2026-05-10
tags: ["linux", "sysadmin"]
cover: "linux-process.webp"
description: "Ever heard the term PID? Understand how processes work inside a Linux system!"
aliases: ["/posts/mengenal-apa-itu-proses-di-linux/"]
---

## Introduction

In Linux, every running application or command is called a **Process**.

Put simply, if a program is a recipe written in a book, then a process is the act of cooking it in the kitchen. Without processes, program code is just a pile of lifeless files on a hard disk. Understanding how Linux manages processes is very important, especially if you want to learn system administration or just want to know why a computer can do many things at once.

## What Is a Process?

Technically, **a process is an instance of a program being executed**. In Linux, processes are dynamic; they can be in various *states* such as *running*, *waiting* in a queue, or *sleeping*, depending on how busy the system is.

### A Process's Identity
Every process born in Linux is given a unique identity so the system does not get confused. These are its main identifiers:

*   **PID (Process ID):** A unique number for each process.
*   **PPID (Parent Process ID):** The ID of the "parent" process that gave birth to it.
*   **PGID (Process Group ID):** The ID of the group the process belongs to.

Besides these numbers, a process also carries "supplies": program code, data, variables, and certain access rights.

---

## How Does Linux Manage Processes?

Imagine the CPU is a chef and processes are customer orders. Since chefs are limited but orders are many, Linux has to schedule cleverly.

### 1. Scheduling
Linux uses **preemptive scheduling**. This means only the Kernel (the core of the system) has full authority to interrupt a process that is busy using the CPU in order to give another process its turn. Processes cannot just cut in on each other!

### 2. Context Switching
So that we can browse while listening to music, Linux does a trick called *context switching*. The system takes a "photo" (snapshot) of a process's latest state, saves it, and then runs another process. This happens so fast that everything feels simultaneous.

### 3. Process Isolation
Every process runs in its own space (*user space*). So if one application *crashes* or errors, it will not immediately bring down the others. This is why Linux is known for being very stable.

---

## Permissions and Security: setuid

Normally a process runs with the permissions of the user who started it. However, there is a special feature called **setuid**.

Take changing your password with the `passwd` command. The file that stores passwords is secret and can only be modified by `root`. With the *setuid bit*, the command can temporarily run at "Superuser" level to update the system file, even when started by a regular user.

> **Note:** *setuid* programs must be handled carefully because they can become a security hole if exploited.

---

## Attribute & Command Summary

Here is a quick table of process attributes and the commands you can use:

| Component | Short Explanation |
|---|---|
| **Program** | The raw code being run |
| **Context** | A snapshot of current memory and CPU registers |
| **Permissions** | Access rights (User ID & Group ID) |
| **Syscall** | The bridge a process uses to ask the Kernel for hardware access |

### Useful Commands for Exploring
Want to look at the processes on your own computer? Try these commands in a terminal:

*   `ps aux` : Shows all running processes in detail.
*   `top` or `htop` : Monitors processes in *real time* (similar to Task Manager).
*   `pstree` : Shows the process "family tree".

## Conclusion

Processes are the main foundation of how multitasking works in Linux. With PIDs for identity, a *scheduler* for dividing up work, and process isolation for safety, Linux can run thousands of tasks efficiently without them colliding.
