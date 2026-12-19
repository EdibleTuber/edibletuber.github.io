---
layout: post
title: "Repurposing Dead Tech: Resurrecting a camera base station for a smart garden project"
date: 2026-12-17 20:00:00 -0800
categories: agents reverse-engineering hardware-hacking
description: Taking apart a dead Scenestek camera base station, reading its software stack over UART, dumping the firmware, and planning to repurpose it as a local HaLow-to-MQTT garden gateway.
---

A few months ago I had some time off on my calendar. I wanted to spend the time learning more about hardware hacking, and I had a Scenestek base station I wanted to reverse engineer. It's for an at home surveillance system (I have two of the cameras as well) and the draw for me when I bought it was that I didn't have much money and their main selling point for me was that it recorded locally instead of sending video into the cloud. The recording locally never materialized, at least the part where it records to a USB storage device, and overnight the company shuttered and went out of business.

So, with that background what I wanted to do was take it apart, get some additional info on its software stack, try for a shell, dump the firmware, do some analysis, and otherwise learn a ton while I worked to repurpose the thing as a smart garden device. I had connected to its UART once before so I knew that it was broadcasting an MQTT network, and I've always wanted to dig deeper but never seemed to have the time.

## Disassembly and Initial Recon
The base station was easy to take apart. Four screws under each of the rubber feet and the case comes apart into two pieces. The circuit board slides out easily and the only connection after that to the plastic case is one for an LED light.

<figure>
  <img src="{{ '/assets/IMG_8149.jpg' | relative_url }}" alt="The Scenestek base station circuit board out of its case, with two stubby antennas attached and a soldered debug header in the lower-left corner." />
  <figcaption>The board out of its case. Two antennas up top and the debug header I'd soldered into the lower-left corner on a previous teardown.</figcaption>
</figure>

There are two antennas, one for the 2.4 GHz WiFi and the other for the sub-GHz radio the cameras actually talk over (more on that below), and in the lower left hand corner is the UART and SPI debugging interface pins. The pin pads were empty through hole originally but are clearly labelled, and when I took it apart the first time I had soldered pins into place so I could connect a UART to USB bridge to read from the UART console. There's a USB and Ethernet port next to the debugging pins, and a 12v barrel jack which covers the other ports.

<figure>
  <img src="{{ '/assets/IMG_8150.jpg' | relative_url }}" alt="Close-up of the base station board showing the Hi-Link HLK-7688A module, a smaller shielded radio can, two SMA antenna connectors, and silkscreened debug pads labelled GND DO CLK CS0 DI VCC and RX TX 3.3V." />
  <figcaption>Nicely labelled. The debug pads on the right edge are SPI (<code>GND/DO/CLK/CS0/DI/VCC</code>) and UART (<code>RX/TX/3.3V</code>). The big shielded can is the Hi-Link <strong>HLK-7688A</strong> (the MT7628 module); the smaller can lower-left is the sub-GHz radio.</figcaption>
</figure>

So, first things first I connected to the UART interface to take some notes on the software stack.

## What the boot log told me

The console came up at 115200 8N1 and dumped the whole boot. U-Boot first — a Ralink U-Boot 1.1.3 on a MediaTek/Ralink MT7628 (the log calls it `7628_MP`), 575 MHz, 128 MB of DDR, and a 32 MB Winbond W25Q256FV SPI flash. U-Boot even prints a helpful "Hold on the RESET button to enter the RECOVERY mode" — I filed that away, because a built-in recovery updater is a great safety net when you're about to start poking at firmware.

Then the kernel: Linux 3.10.14, stamped `SCENESTEK LINUX BUILD 1090`. Old, but that's normal for this class of SoC. The interesting part is what happens once the kernel is up: nothing asks me to log in. There's no getty, no login prompt. Instead init launches the vendor application `/usr/sbin/autorun` straight onto the serial console, and as far as the console is concerned that program *is* the whole userspace.

Watching `autorun` run is basically the product's entire reason for existing, narrated in real time. It brings up the sub-GHz radio and starts an access point (`hostapd`, ssid `STK_190039`, `10.10.10.1/24`), queries a secure element (an RJGT102, which reports a device type of `SCCF`), and then starts an AWS S3 client and an MQTT client pointed at `mqtt.scenestek.com:443` over TLS with client certificates.

And then it fails. The company is gone, so that hostname goes nowhere, and `autorun` just loops forever retrying — `mqtt:: Connection refused`, over and over. That loop *is* the device right now: a little computer that boots perfectly and then spends its whole life trying to phone a home that no longer exists.

One note on those logs: the boot output also included live-looking secrets — an AWS access key and secret, MQTT credentials, and the client TLS certs. I'm not reproducing any of that here, and I'm not going to point it at the vendor's abandoned cloud either. The whole plan is to replace that cloud, so the credentials are irrelevant anyway — but it's a good reminder that a serial console will happily read you every secret baked into a device.

## Two radios, and which one the cameras actually use

I'd always assumed that second antenna was "the MQTT one," but the boot log set me straight. There are two completely separate radios on this board. One is the 2.4 GHz WiFi built into the MT7628, standard stuff. The other is a sub-GHz HaLow (802.11ah) radio — a proprietary HUGE-IC "hgic" module sitting on the SDIO bus, with its own binary driver (`hgics.ko` and friends, version 1.2.0-8012, built against this exact 3.10.14 kernel).

That HaLow radio is the actual link to the cameras. The base station runs as the HaLow AP and each camera associates to it down around 900 MHz, where range and wall penetration are a lot better than 2.4 GHz. MQTT isn't a radio at all — it's just the application protocol running over IP on top of whatever link is up. So my starting mental model was wrong in a useful way: the antennas are WiFi and HaLow, and MQTT rides on top.

I cracked one of the cameras open too, since I've got a couple of them.

<figure>
  <img src="{{ '/assets/IMG_8148.jpg' | relative_url }}" alt="A disassembled Scenestek camera showing the lens and sensor module, the SCENES_ONE circuit board, and a cylindrical battery." />
  <figcaption>One of the cameras, opened up — its own little board (<code>SCENES_ONE</code>), a sensor/lens module, and a battery. It's a separate HaLow client; I haven't enumerated it properly yet.</figcaption>
</figure>

Hold onto that binary-driver detail. It decides the whole approach later.

## The boot loop that turned out to be a power problem

Before any of the firmware work, I spent an embarrassing amount of time convinced I'd bricked something. The board kept looping during boot, and my instinct was that it was a software fault — a bad partition, a corrupt image, something I'd touched.

It wasn't. It was browning out. The SoC was dropping below its voltage threshold partway through decompressing the kernel, right where current draw spikes, and resetting. The tell was that the loop always happened at the *same* point in the boot, not the random place a software bug would land.

The fix is the part I'll remember longest. Giving it *more* current headroom on the bench supply made things worse. Setting a *lower* limit — around 0.75 A — got it to boot further and then boot reliably. The current limit was acting as a soft-start, clamping the inrush and letting the power sequencing settle instead of letting the board slam its rails and trip itself. It's held at 0.75 A through full HaLow transmit ever since. So: when a cheap device with touchy power acts weird, don't just crank the amps.

## Dumping the firmware

With it booting reliably, I moved on to pulling the flash.

<figure>
  <img src="{{ '/assets/IMG_8165.jpg' | relative_url }}" alt="The base station board on a workbench with oscilloscope probes on the power rails and a Tigard debugger wired to the flash chip for dumping." />
  <figcaption>Pulling the 32 MB SPI flash — scope probes on the rails to watch for brownouts, and a Tigard doing the reads.</figcaption>
</figure>

The first lesson here was about trusting your reads. My early dumps came back as 1 MB files that looked plausible but were actually truncated garbage from a misidentified chip ID — the reader had guessed the wrong part. The tell was that reading under two different chip profiles gave two different sizes. Once I had the right chip pinned down (a W25Q256FV, JEDEC `ef 40 19`), I read it four times across two profiles and all four came back byte-for-byte identical. *That's* the golden image — the one I keep read-only as my bare-metal restore point. If I ever truly brick it, a chip clip and that file put it back.

With a dump I trusted, I carved it into its partitions:

- **Bootloader** (192 KB) — U-Boot.
- **Factory** (64 KB) — calibration / factory data.
- **Config** (64 KB).
- **Firmware1 / Firmware2** (12 MB each) — an A/B dual-slot layout, each holding an LZMA-compressed kernel and a compressed rootfs.
- **Data1 / Data2** (3 MB each) — JFFS2 filesystems, where the `Scene*.cfg` device/schedule/detection-zone configs live.

The A/B slot layout is a nice confirmation of the recovery updater U-Boot hinted at: the device is *built* to be reflashed safely, one slot at a time. I loaded the firmware into Ghidra and started reading, which is a rabbit hole for its own post.

## The plan from here

Here's where that binary HaLow driver comes back around — in a good way, because it decides everything. The obvious move with an MT7628 is to throw OpenWrt on it and call it a day. But OpenWrt means a newer kernel, and the HaLow driver is a closed-source binary module pinned to this 3.10.14 build. A new kernel means no HaLow, and no HaLow means no cameras. The entire value of this box is that radio.

So the plan is the opposite of a flash-and-replace: **keep the vendor kernel and rootfs, and replace only userspace.** Concretely —

1. Interrupt U-Boot at boot and append `init=/bin/sh` to the kernel `bootargs` to drop into a root shell. I do this *without* `saveenv`, so it's a one-boot change and fully reversible — power-cycle and the device is exactly as it was.
2. From that shell, read `autorun` and `/etc` to find where the cloud MQTT and S3 clients get started, and neuter the part that phones `mqtt.scenestek.com`.
3. Point the MQTT client at a local broker instead — Mosquitto, feeding Home Assistant. Pointing MQTT at a broker I control turns this from dead e-waste into a perfectly good local HaLow-to-MQTT gateway.
4. Keep the HaLow AP up the whole time so the cameras — and eventually other sub-GHz garden sensors — stay connected.
5. Later, add a persistent getty or dropbear so I have a real shell without the U-Boot dance every time.

And the safety net stays in place throughout: the HTTP recovery updater (hold RESET at boot) can reflash both firmware and U-Boot, and worst case the golden image plus a chip clip is a guaranteed restore.

That's as far as I've gotten — booting reliably, a full firmware dump in hand, the software stack understood, and a reversible path to a shell mapped out. The actual userspace surgery is the next session. For a "learn a ton about hardware hacking" project it's already paid for itself: a brownout lesson I won't forget, a flash-dump workflow I trust, and a dead product that's about to become the most interesting node in my garden.
