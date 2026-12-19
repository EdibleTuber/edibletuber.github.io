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
  <img src="{{ '/assets/scenestek-re/scenestek_basestation_disassembly_1.jpg' | relative_url }}" alt="The Scenestek base station circuit board out of its case, with two stubby antennas attached and a soldered debug header in the lower-left corner." />
  <figcaption>The board out of its case. Two antennas up top and the debug header I'd soldered into the lower-left corner on a previous teardown.</figcaption>
</figure>

There are two antennas, one for the 2.4 GHz WiFi and the other for the sub-GHz radio the cameras actually talk over (more on that below), and in the lower left hand corner is the UART and SPI debugging interface pins. The pin pads were empty through hole originally but are clearly labelled, and when I took it apart the first time I had soldered pins into place so I could connect a UART to USB bridge to read from the UART console. There's a USB and Ethernet port next to the debugging pins, and a 12v barrel jack which covers the other ports.

<figure>
  <img src="{{ '/assets/scenestek-re/scenestek_basestation_disassembly_2.jpg' | relative_url }}" alt="Close-up of the base station board showing the Hi-Link HLK-7688A module, a smaller shielded radio can, two SMA antenna connectors, and silkscreened debug pads labelled GND DO CLK CS0 DI VCC and RX TX 3.3V." />
  <figcaption>Nicely labelled. The debug pads on the right edge are SPI (<code>GND/DO/CLK/CS0/DI/VCC</code>) and UART (<code>RX/TX/3.3V</code>). The big shielded can is the Hi-Link <strong>HLK-7688A</strong> (the MT7628 module); the smaller can lower-left is the sub-GHz radio.</figcaption>
</figure>

So, first things first I connected to the UART interface to take some notes on the software stack.

## What the boot log told me

The console came up at 115200 8N1 and dumped the whole boot. U-Boot came first: a Ralink U-Boot 1.1.3 on a MediaTek/Ralink MT7628 (the log calls it `7628_MP`), 575 MHz, 128 MB of DDR, and a 32 MB Winbond W25Q256FV SPI flash. U-Boot also prints "Hold on the RESET button to enter the RECOVERY mode". I noted that a firmware recovery mode was available.

Then the kernel: Linux 3.10.14, stamped `SCENESTEK LINUX BUILD 1090`. Old, but normal for this class of SoC. It boot straight into its program loop, returning no initial login menu.

`autorun` is where the whole product lives. It brings up the sub-GHz radio and starts an access point (`hostapd`, ssid `STK_190039`, `10.10.10.1/24`), queries a secure element (an RJGT102, which reports a device type of `SCCF`), and then starts an AWS S3 client and an MQTT client pointed at `mqtt.scenestek.com:443` over TLS with client certificates.

Then it fails. The company is gone, so that hostname resolves to nothing, and `autorun` loops on the retry: `mqtt:: Connection refused`, over and over. So right now the device boots fine and then does nothing but try to reach a server that isn't there.

One note on those logs. The boot output also included live-looking secrets: an AWS access key and secret, MQTT credentials, and the client TLS certs. The company is out of business so there isn't anyone to report this to, and the device is useless to me unless I repurpose it.

## Two radios, and which one the cameras actually use

There are two separate radios on this board. One is the 2.4 GHz WiFi built into the MT7628. The other is a sub-GHz HaLow (802.11ah) radio: a proprietary HUGE-IC "hgic" module on the SDIO bus, with its own binary driver (`hgics.ko` and friends, version 1.2.0-8012, built against this 3.10.14 kernel).

That HaLow radio is the link to the cameras. The base station is the HaLow AP, and each camera associates to it down around 900 MHz, where range and wall penetration beat 2.4 GHz. MQTT isn't a radio; it's the application protocol running over IP on top of the HaLow link.

I cracked one of the cameras open too, since I've got a couple of them.

<figure>
  <img src="{{ '/assets/scenestek-re/scenestek_camera_disassembly_complete.jpg' | relative_url }}" alt="A disassembled Scenestek camera showing the lens and sensor module, the SCENES_ONE circuit board, and a cylindrical battery." />
  <figcaption>One of the cameras, opened up. Its own little board (<code>SCENES_ONE</code>), a sensor/lens module, and a battery. It's a separate HaLow client, which I haven't enumerated properly yet.</figcaption>
</figure>

## The boot loop that turned out to be a power problem

The board kept looping during boot. My first guess was software: a bad partition, or a corrupt image from something I'd touched.

It wasn't. It was browning out. The loop always hit the same point in the boot, during kernel decompression, which is where current draw spikes. A software bug would tend to fail in a more random spot, so the consistency pointed at power.

Giving it more current headroom on the bench supply made it worse. A lower limit, around 0.75A, got it to boot reliably. The limit acts as a soft-start: it clamps the inrush and lets the power sequencing settle instead of letting the board slam its rails and reset. It's held at 0.75A through full HaLow transmit since.

## Dumping the firmware

With it booting reliably, I moved on to pulling the flash.

<figure>
  <img src="{{ '/assets/scenestek-re/scenestek_basestation_wrong_chip.jpg' | relative_url }}" alt="Test hook clips on all eight legs of a small chip on the base station's carrier board, wired out to a debugger." />
  <figcaption>The first attempt, clipped onto the wrong chip.</figcaption>
</figure>

My first dump was of a completely different chip on the carrier board, so it was useless.

<figure>
  <img src="{{ '/assets/scenestek-re/scenestek_basestation_firmware_dumping.jpg' | relative_url }}" alt="The base station board on a workbench with pogo probes held on the flash chip and a Tigard debugger wired in to dump the firmware." />
  <figcaption>Grounding SPI_CS0, then pulling the firmware through the Tigard with pogo probes.</figcaption>
</figure>

To read the flash I grounded SPI_CS0, using the pinout in the HLK-7688A's FCC user manual, which stopped the CPU. Then I pulled the firmware through the Tigard with pogo probes. That gave me a clean dump of the W25Q256FV (JEDEC `ef 40 19`). I read it more than once and the images matched. That one is the golden image, kept read-only as my bare-metal restore point. If I ever brick the board, I'll be able to re-flash the firmware.

With a dump I trusted, I carved it into its partitions:

- **Bootloader** (192 KB): U-Boot.
- **Factory** (64 KB): calibration / factory data.
- **Config** (64 KB).
- **Firmware1 / Firmware2** (12 MB each): an A/B dual-slot layout, each holding an LZMA-compressed kernel and a compressed rootfs.
- **Data1 / Data2** (3 MB each): JFFS2 filesystems, where the `Scene*.cfg` device/schedule/detection-zone configs live.

The A/B dual-slot layout matches the recovery updater U-Boot mentioned: the device is built to be reflashed one slot at a time. I loaded the firmware into Ghidra and started reading; that's a rabbit hole for its own post.

## The plan from here

One option with an MT7628 is to flash it with OpenWrt, but OpenWrt means a newer kernel, and the HaLow driver is a closed-source binary module pinned to this 3.10.14 build.

So I'm keeping the vendor kernel and rootfs and only changing userspace. I wanted a live shell to do that, but I tried hard to interrupt U-Boot at boot and couldn't break in.

The plan now is to edit a copy of the firmware dump to either point it at my own endpoint, return me a shell, or both, then reflash it. The HTTP recovery updater (hold RESET at boot) can reflash firmware and U-Boot.

That's where it stands: it boots reliably, I have a full firmware dump, and the software stack is understood. Editing and reflashing the dump is next.
