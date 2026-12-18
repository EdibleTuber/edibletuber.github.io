---
layout: post
title: "Repurposing Dead Tech: Learning more about hardware reverse engineering."
date: 2026-12-17 20:00:00 -0800
categories: agents reverse-engineering hardware-hacking
description: How I learned more about hardware hacking by breaking down a Scenestek base station to repurpose it.
---

A few months ago I had some time off on my calendar. I wanted to spend the time learning more about hardware hacking, and I had a Scenestek base station I wanted to reverse engineer. It's for an at home surveillance system (I have two of the cameras as well) and the draw for me when I bought it was that I didn't have much money and their main selling point for me was that it recorded locally instead of sending video into the cloud. The recording locally never materialized, at least the part where it records to a USB storage device, and overnight the company shuttered and went out of business.

So, with that background what I wanted to do was take it apart, get some additional info on its software stack, try for a shell, dump the firmware, do some analysis, and otherwise learn a ton while I worked to repurpose the thing as a smart garden device. I had connected to its UART once before so I knew that it was broadcasting an MQTT network, and I've always wanted to dig deeper but never seemed to have the time.

## Disassembly and Initial Recon
The base station was easy to take apart. Four screws under each of the rubber feet and the case comes about into two pieces. The circuit board slides out easily and the only connection after that to the plastic case is one for an LED light.

<figure class="fullwidth">
  <img src="{{ '/assets/img/trace.png' | relative_url }}" alt="..." />
  <figcaption>...</figcaption>
</figure>

There are two antennas, one for wifi and the other for the MQTT network,  and in the lower left hand corner is the UART and SPI debugging interface pins. The pin pads were empty through hole originally but are clearly labelled, and when I took it apart the first time I had soldered pins into place so I could connect a UART to USB bridge to read from the UART console. There's a USB and Ethernet port next to the debugging pins, and a 12v barrel jack which covers the other ports.

So, first things first I connected to the UART interface to take some notes on the software stack.
