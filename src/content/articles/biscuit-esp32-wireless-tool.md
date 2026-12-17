---
title: 'I built a €15 WiFi and Bluetooth security tool out of an ESP32 and a power bank'
date: 2026-12-17
summary: How I turned a Seeed XIAO ESP32-C5, a dual-band antenna and a spare power bank into a pocket wireless scanner running the Biscuit firmware, plus a tour of what it can detect and do.
category: hardware
tags: [esp32, wifi, bluetooth, ble, hardware, flipper-zero]
draft: false
---

> **Note:** This is a build log, not an attack guide. Everything shown here was run on my own lab network and my own devices. Transmitting deauthentication frames, spoofed pairing requests or fake captive portals against networks or devices you do not own, or do not have written permission to test, is illegal in France and almost everywhere else. Scan responsibly.

## What it is

I built a pocket-sized wireless security tool for about €15 in parts: a dev board, a dual-band antenna, and a power bank I already had. It runs the open **Biscuit** firmware and is driven from an Android app over Bluetooth, so there is no screen and no cables once it is set up. It covers most of the wireless side of a €170 Flipper Zero, the WiFi and Bluetooth part, which on a Flipper needs a separate add-on board.

![The finished device: a XIAO ESP32-C5 with a dual-band antenna, taped to a power bank, next to the Biscuit Manager app](/images/biscuit/device.jpg)

The interesting part, for me, is not the attacks. It is everything this thing can **detect**: hidden Bluetooth trackers following you, credit-card skimmers, rogue access points, drones, even other hacking gadgets nearby. That is a defender's tool, and it is the angle I care about most.

## Why I built it

I work on the blue-team side and I am preparing for the HTB CPTS on the offensive side. Wireless is a gap in most SOC analysts' hands-on experience: you read about deauth attacks and evil portals, but you rarely see what they actually look like on the air. The cheapest way to close that gap is to build the tool that produces those signals, in a controlled lab, and watch them.

It also turns out to be a genuinely useful little detector to carry around, which I did not expect going in.

## The parts

| Part | What it is | Rough price |
| --- | --- | --- |
| [Seeed Studio XIAO ESP32-C5](https://www.seeedstudio.com/) | Dual-band (2.4 GHz + 5 GHz) WiFi and Bluetooth LE dev board, with an external antenna connector | about €7 |
| Dual-band antenna + U.FL/IPEX cable | Gives it real range on both bands | about €6 |
| Any USB-C power bank | Powers it; no screen needed | already had one |

Total is around €13 to €15 depending on the power bank. The whole thing is held together with a strip of electrical tape, which suits it fine.

The ESP32-C5 matters here: it is the dual-band chip, so the device can see and work on 5 GHz networks, not just 2.4 GHz. A lot of cheaper ESP32 builds are 2.4 GHz only.

## Flashing the firmware

No toolchain, no soldering. The Biscuit firmware is flashed straight from the browser using the web flasher at [espterminator.com](https://espterminator.com/): plug the board into a laptop over USB-C, pick the board, and flash. It takes a couple of minutes.

I followed [this build video](https://youtu.be/4Jmmtj3WN7M) for the wiring and flashing, which is the clearest walkthrough I found.

## Pairing with the app

Everything after flashing happens from the **Biscuit Manager** Android app, which talks to the board over Bluetooth LE. The dashboard shows the device status, firmware version and signal strength, with quick-launch buttons for the common actions and tabs along the bottom: Dashboard, Wardrive, WiFi, Bluetooth, and Misc.

Once it is paired, the board lives in your pocket or bag on its power bank, and you drive the whole thing from your phone.

## What it can do

Here is the tour. I will go deeper on each of these in a follow-up article; this is the map.

### WiFi

![The WiFi sniffers tab: scan APs, scan stations, probe and beacon sniffing](/images/biscuit/wifi-sniffers.jpg)

**Recon (passive):** scan access points and connected stations, capture probe requests and beacons, capture WPA handshakes (EAPOL/PMKID), monitor and count packets, analyze channel usage, and detect other hacking gadgets on the air such as a Pwnagotchi or a WiFi Pineapple.

Here is a real scan from my flat, SSIDs blurred: 79 access points across 2.4 and 5 GHz, with channel, band, security and signal strength for each. This part is just listening, and it is where the defensive value starts: you can see every network and every rogue AP around you.

![A WiFi access point scan showing 79 networks with channel, band, security and signal strength, SSIDs blurred](/images/biscuit/ap-scan.jpg)

**Attacks (active, lab only):** deauthentication with several modes, beacon spam, probe flooding, malformed-frame tests, association "sleep" attacks, channel-switch announcements, and an Evil Portal / Karma captive-portal module. These are the ones that are illegal to point at anyone else.

![The WiFi attacks tab, including deauth, beacon spam and captive portal](/images/biscuit/wifi-attacks.jpg)

**Network scanners:** once you are on a network, it can do a ping sweep, ARP scan, port scan, and look for SSH and Telnet services. Basic recon you would normally reach for nmap to do.

### Bluetooth

![The Bluetooth sniffers tab: Find My trackers, Flipper Zero detection, skimmer detection](/images/biscuit/bluetooth-detection.jpg)

**Detection** is where Bluetooth gets genuinely useful:

- **Hidden trackers:** find AirTags and other Find My / DULT trackers near you. This is the anti-stalking use case.
- **Card skimmers:** detect the Bluetooth modules that card skimmers use.
- **Other gadgets:** spot nearby Flipper Zeros, Meta smart glasses, SmartTags, and (with newer firmware) more.
- **Axon detection:** flag Axon body cameras and other law-enforcement BLE.

**Attacks (lab only):** the BLE "spam" family, which spoofs pairing pop-ups for Apple (Sour Apple), Windows (Swift Pair), Samsung and Google Fast Pair devices, plus Flipper Zero spoofing, AirTag cloning, and a "beeper" that makes nearby Find My devices chime.

### Misc

![The Misc tab: 802.15.4 mesh recon, drone detection, terminal](/images/biscuit/misc.jpg)

The grab-bag tab, and some of the most interesting bits:

- **Drone detection** via WiFi and the BLE Remote ID that drones are now required to broadcast.
- **802.15.4 mesh recon** for Zigbee, Thread and Matter smart-home networks.
- **Flock detection** for the automated license-plate / surveillance cameras.
- **A raw terminal** to send commands to the board and watch its traffic directly.

A few features are greyed out for me because they need a different hardware tier (the "Pro" and "Ultra" boards) or a newer firmware build, for example HID automation and ADS-B aircraft tracking. My build is the plain XIAO version, and I would rather say that than pretend otherwise.

### Wardrive

There is also a Wardrive tab that logs what it sees against GPS, the classic map-the-networks-as-you-move use case, which pairs with the scanning features above.

## What's next

This article is the overview. In a second article I want to go feature by feature: how a deauth actually works at the frame level, what an Evil Portal captures and how to spot one, how tracker detection reads BLE advertisements, and, for each attack, how you would detect and defend against it from the blue-team side. That last part is the whole point of building it.

If you want to try it yourself: a XIAO ESP32-C5, an antenna, the [espterminator](https://espterminator.com/) flasher, and the Biscuit Manager app are the entire shopping list. Just keep it pointed at your own gear.
