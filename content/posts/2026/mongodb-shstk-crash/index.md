---
title: "The Story of My MongoDB That Died by Itself After 30 Seconds"
toc: true
date: 2026-07-03
tags: ["mongodb", "podman", "linux", "story"]
description: "How I traced why a MongoDB 8 container always died after 30 seconds, until I found an unexpected cause down at the CPU level. The fix turned out to be a single line."
aliases: ["/posts/cerita-mongodb-ku-yang-mati-sendiri-setelah-30-detik/"]
---

## How It Started

That afternoon I wanted to learn a NoSQL database, MongoDB. I always prefer to run a _service_ for _local development_ in a _container_. I wrote a simple compose.yaml, typed `podman compose up -d`, checked with `podman ps`,
and there it was: **Up**. Relief. I thought I was done.

But when I went to use it, the connection failed. I checked again... the
container had already **Exited**. It had just been alive. I started it again, it
lived for 30 seconds, then died. I tried once more and got exactly the same
result. It always died at the 30-second mark, as if a timer were quietly counting
down.

At this point I got curious. Not just annoyed, curious. How could something die
so neatly and regularly?

## First Clue: The Number After "Exited"

I looked more closely at the container status:

```bash
podman ps -a
# mongo_mongodb_1   Exited (139)   docker.io/library/mongo:8
```

There is a **139** there. It turns out this is not a random number. In Linux, if a
program dies because it was "shot" by a signal, its exit code is
`128 + signal number`. So `139 - 128 = 11`, and signal 11 is **SIGSEGV**: the
program *crashed* because it accessed memory it was not allowed to.

> Program finishes normally → exit code 0-127<br>
> Program killed by a signal → exit code 128 + signal number

This calmed me a little, because it meant it was not a mistyped password or a
mistake in the compose file. MongoDB really was *crashing*. The question now:
why?

## The Logs Looked Perfectly Fine

Usually when something is wrong, I go straight to the logs. This time they only
confused me, because they looked **normal**:

```text
"msg":"mongod startup complete"
"msg":"Waiting for connections","attr":{"port":27017}
```

MongoDB started successfully, was ready to accept connections, and... not a single
error message.

This taught me something: if a service dies but its logs are clean, the process
may be crashing before the application gets a chance to write an error. So I had
to look for clues somewhere else.

## Asking the Operating System

If MongoDB did not have time to write its last will, maybe the operating system
recorded it. Linux has `coredumpctl`, which keeps a list of programs that have
*crashed*. I tried it:

```bash
coredumpctl list
# ... SIGSEGV  /usr/bin/mongod
# ... SIGSEGV  /usr/bin/mongod
# ... SIGSEGV  /usr/bin/mongod
```

That row of `SIGSEGV` entries showed that mongod had crashed again and again, one
entry for every time I tried to restart the container.

Digging further, it turned out that what crashed was not MongoDB's main process
but a background process that starts running about 30 seconds after startup. That
explained why the container consistently stopped shortly after coming up.

## Guess? No. I Tried to Prove It

I began to wonder: could this be specific to MongoDB 8? Rather than guess, I
decided to test it directly. I ran **MongoDB 7** with exactly the same settings
and waited.

```bash
podman run -d --name mongo_test \
  -e MONGO_INITDB_ROOT_USERNAME=roni \
  -e MONGO_INITDB_ROOT_PASSWORD=abazure \
  docker.io/mongo:7
```

I waited 30 seconds... still alive. 50 seconds... still alive. **MongoDB 7 was
fine.** MongoDB 8 always died. So the problem really was specific to MongoDB 8 on
my computer, not the compose file and not the data.

This moment mattered to me: by changing **just one thing** (the version) and
seeing the difference, I knew exactly where the problem was. Far more certain than
guessing.

## The Problem Was in the CPU

This was the most unexpected part. Why would the same program run on other
computers but *crash* on mine? The answer was in the **processor** and the Linux
kernel I use (I use CachyOS, which is very new).

> **Wait, what is CachyOS?** If you have not heard of it, CachyOS is a Linux
> operating system (based on Arch Linux) focused on **speed**. What sets it apart
> is that it ships very recent kernels and programs, often with experimental
> features not yet found in "ordinary" Linux such as Ubuntu. The upside: it is
> fast and always on the leading edge. The downside: sometimes you hit odd
> problems like mine, because a new feature (here, Shadow Stack) does not
> necessarily get along with every older program. So users of more "stable"
> distros may never see this crash.

After more digging, the cause turned out not to be MongoDB itself, but an Intel
processor security feature enabled by the Linux kernel: **Shadow Stack**.

Put simply, **Shadow Stack** works as an extra layer of checking to make sure a
program really returns to the correct execution path after a function finishes. If
there is a mismatch, the processor treats it as suspicious behavior and stops the
program immediately for safety.

In this case, MongoDB 8 uses a certain mechanism that does not fully match what
**Shadow Stack** expects. As a result, the processor considered it suspicious and
stopped the mongod process, which then showed up as a crash. MongoDB 7 does not
trigger this check, so it runs without trouble on the same system.

## The Fix Is Just One Line

The relief: **Shadow Stack** can be turned off **for MongoDB only**, without
touching the kernel or sacrificing the security of other programs. I just added
one line to the compose file:

```yaml
services:
  mongodb:
    image: docker.io/mongo:8
    environment:
      MONGO_INITDB_ROOT_USERNAME: roni
      MONGO_INITDB_ROOT_PASSWORD: abazure
      GLIBC_TUNABLES: glibc.cpu.hwcaps=-SHSTK   # the lifesaver line
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:
```

The line `GLIBC_TUNABLES: glibc.cpu.hwcaps=-SHSTK` basically tells MongoDB:
"never mind, just skip that Shadow Stack check". It is like giving one trusted
guest a special access card while everyone else is still checked as usual.

After restarting, the container stayed up for more than a minute, well past the
usual 30-second limit. I tested the connection:

```bash
podman exec mongo_mongodb_1 mongosh -u roni -p abazure \
  --quiet --eval 'db.runCommand({ping:1}).ok'
# 1
```

A `1` appeared. MongoDB was truly alive and usable. Finally.

## Closing

What I remember most from this experience: **symptoms often mislead.** I suspected
my compose file was wrong, my password was wrong, my data was corrupted, when all
of them were fine. The real problem was somewhere I never expected, far down
between MongoDB and the processor.

The key was not guessing but following the trail one step at a time: from the
number 139, to the *crash* records on the system, then proving it by experiment.
Slow but sure. And in the end, a problem that had been so frustrating could be
solved with one line, as long as I was willing to understand it down to the root.

For me, that is the most enjoyable part of tinkering: not just fixing something,
but truly understanding what happened.
