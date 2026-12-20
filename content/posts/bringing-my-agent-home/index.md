---
title: "Bringing my agent home"
description: "Moving ntran from a free Oracle Cloud VM to an old 2008 Dell tower, and finally onto a quiet €125 Intel NUC running Proxmox."
image: "header.jpg"
imageAltAttribute: "A tiny matte-gray robot figurine sitting on top of a compact black mini PC next to a Wi-Fi router on a sunlit wooden shelf"
tags:
    - ai
    - agents
    - homelab
    - proxmox
date: 2026-12-20T13:18:00+00:00
lastmod: 2026-12-20T13:18:00+00:00
---

A few months ago I wrote about [running my always-on agent on a free Oracle Cloud VM](/posts/my-always-on-agent-setup/). It was cheap, it worked well, and I got a lot of mileage out of it.

It also had limits. Cloud IPs get blocked constantly, it had very little headroom, and then I accidentally deleted its profile while tinkering anyway. Since I was starting from scratch, I figured it was a good excuse to finally move it home.

I've always wanted a proper homelab. My first attempt years ago was tinkering with Samba and [setting up Jellyfin](/posts/installing_jellyfin/) on a home box. The difference this time is I had AI to help. I dug out an old 2008 Dell desktop (Pentium Dual-Core E5200, 4 GB RAM, 500 GB spinning drive), threw a fresh install of Omarchy on it, and let Cursor on my Mac SSH into the Dell to help me set up Hermes and bring ntran 2.0 back to life.

## What moving local actually unlocked

The biggest wins came from simply being on my home network.

Having a residential IP meant websites stopped throwing bot walls at it every ten minutes. Better than that, it had direct access to my LAN and my router. When my outdoor solar inverter kept dropping off the network, ntran could actually log into the router, look at what was going on, and help me debug and fix the Wi-Fi dropouts. Everything stays local inside the house.

Once it was settled in, I started handing it more day-to-day stuff too. These parts could technically still run from a cloud VM, but having them all together on my own box makes it feel nicer to keep around. It keeps watch on my finances in a local SQLite ledger. It also helped me sort out my tax returns, pulling health insurance claim statements, electricity bills, and broadband invoices so I could amend 2025 and prep 2026.

## Why the 2008 box had to go

As fun as it was to revive an 18-year-old tower, the hardware fought us the whole way.

The E5200 is old enough that it lacks SSE4.2 and POPCNT. Modern Python wheels don't care about a CPU from 2008, so when upstream Hermes pinned `numpy==2.5.4`, the gateway crashed on startup with `SIGILL`. ntran actually fixed itself by patching a fork to detect pre-`x86-64-v2` CPUs and pin `numpy==2.3.5`, then opened [PR #171777](https://github.com/NousResearch/hermes-agent/pull/171777) to share the fix upstream with everyone else. Until that landed, we ran a daily 4am cron job rebasing the fork against `main` just to stay up to date.

It also had no VT-x, which ruled out running Home Assistant OS properly in a VM. And on top of all that, it was a massive box humming in my bedroom, pulling way more power than it deserved, all for 4 GB of RAM.

## The €125 upgrade

I asked ntran to hunt for cheap mini PCs on Adverts.ie. After comparing it against a €120 Beelink U59 Mini-S from Facebook Marketplace (more RAM and storage out of the box, slower Celeron chip), I grabbed an Intel NUC8i5BEK off Adverts for €125.

It's a 10-year jump. I went from a 2008 dual-core E5200 (2 cores, 2 threads, 4 GB RAM, spinning HDD) to an i5-8259U (4 cores, 8 threads, 8 GB DDR4, 256 GB SSD). Still modest by modern standards, and I'll probably bump the RAM later, but compared to the old tower it feels like a spaceship.

## Letting the agent build its own house

This was the fun part. ntran planned the migration itself.

I put Proxmox VE 9.3.1 on bare metal (single SSD, ext4/LVM-thin, wired straight into the router). Once the NUC was on the network, ntran SSHed over from the old Dell to prep its new home, spun up an unprivileged Debian 13 LXC container for Hermes, and moved its state, configs, and cron jobs across. It even double-checked its own restore checklist, copied over the notes sync setup, and shut down the old gateway on the Dell so both instances wouldn't fight over Telegram.

The first thing I got to retire was that custom `numpy` fork and its 4am rebase job.

The bit that still feels a little wild is giving ntran an API token for Proxmox. When I want a new service on the network, I don't open tutorials or click through menus anymore. I just ask.

I asked for AdGuard Home. It spun up a new LXC, configured it, and we pointed the router's DHCP DNS at it.

I asked for Home Assistant OS. It spun up a VM for HAOS, got it reachable at `ha.home`, and started helping configure integrations.

## Where it sits now

The NUC sits right next to the router, takes up almost no space, and makes basically no noise. It runs Proxmox, Hermes, AdGuard, and Home Assistant at roughly a fifth of the power the old desktop used, with plenty of room left to add more later.

Turns out the best homelab upgrade wasn't buying more hardware. It was having an agent that could hunt for the box, plan the move, and build out the rack after it booted.
