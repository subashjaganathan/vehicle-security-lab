# Vehicle Security: hacking and defending the computer on wheels

Slides, hands-on lab and beginner's guide from my talk at the **DCG Coimbatore Meetup 2026** (DEF CON Group DCG91422).

![Cover slide](docs/cover.jpg)

## What's in this repo

| Folder | What it is |
|---|---|
| [`lab/`](lab/) | **Vehicle Security Lab**: a browser-based car-hacking simulator. One HTML file, no install, works offline. |
| [`guide/`](guide/) | **Easy guide** (9-page PDF, start here) and the **full guide** (PDF): every attack step by step, each console line explained, and which defence stops it. |
| [`slides/`](slides/) | The talk as **PDF** and **PowerPoint** (with full speaker notes). |

## Run the lab

1. Download [`lab/vehicle-security-lab.html`](lab/vehicle-security-lab.html) (click the file, then the download button).
2. Open it in Chrome, Edge or Firefox. That's it: no internet, no hardware, no install.
3. Choose **Guided demo** and follow the green banner, or switch to **Free play**.

![Lab overview](docs/lab-overview.png)

### What you can do in the lab

- **Sniff** a simulated CAN bus with `candump`-style capture, mark a baseline and find the door-unlock frame.
- **Run 10 real-world attacks:** replay, speedometer spoofing, stealth injection, CAN injection theft (2023 RAV4 style), keyless relay, OBD key programming over UDS, malicious OTA update, remote pivot through infotainment (2015 Jeep style), bus flood and fuzzing.
- **Run a secure software update** (ISO 24089 / UN R156) in the OTA update tab, and try 8 update attacks and faults: tampered image, stolen director key, rollback, freeze, wrong VIN, endless download and power loss.
- **Turn on 6 defences** one at a time: central gateway filtering, SecOC message authentication, an in-vehicle IDS with a vehicle SOC, UWB distance bounding, strong diagnostic access, and signed OTA with secure boot.
- **Respond as a SOC analyst:** triage alerts and contain the attack.
- **Investigate as DFIR:** acquire evidence, read fault codes and build the incident timeline and report.
- **Watch it live:** an animated top view of the car, a live CAN network map where every message travels between ECUs (attacker messages in red, blocked ones end in a ✕), the attack path lighting up and stopping at the defence that blocked it, and a real speedometer dial that shows when the reading is spoofed.

The attacker console shows the commands a real attacker would type (`ip link`, `candump`, `cansend`, `cangen`, Caring Caribou, `nmap`, `openssl`), so you learn the real tools while you play.

## The talk

1. What vehicle security is, why it's the future, which vehicles it covers
2. Dictionary and TARA
3. Inside the vehicle: ECU, CAN, gateway, telematics, infotainment, OBD-II and UDS, keyless entry, sensors, EV, HSM
4. Attack surface: ten doors into a car, each with a real incident
5. Attacks: techniques, ECU attacks, the 2015 Jeep hack and the 2023 CAN injection theft, step by step
6. Defence, vehicle SOC, DFIR, threat intelligence, malware and lessons from real incidents
7. Live demo, tools and learning path

## Learn more

- *The Car Hacker's Handbook*, Craig Smith
- [ICSim](https://github.com/zombieCraig/ICSim), [can-utils](https://github.com/linux-can/can-utils), [SavvyCAN](https://github.com/collin80/SavvyCAN), [Caring Caribou](https://github.com/CaringCaribou/caringcaribou)
- DEF CON Car Hacking Village talks and CTFs

## Rules

This lab is a **simulation for learning**. Everything happens inside your browser. Test real vehicles **only** if you own them or have written permission. Attacking someone else's car is illegal.

## Photo credits

Photos in the slides are from Wikimedia Commons and are used under their licences:

| Slide | Photographer | Licence |
|---|---|---|
| Cover | Shixart1985 | CC BY 2.0 |
| ECU | Mib18 | CC BY-SA 3.0 |
| Infotainment | Tabascogiuseppe1960 | CC BY-SA 4.0 |
| OBD-II port | 0x010C | CC BY-SA 4.0 |
| Keyless entry | Andrew Fogg | CC BY 2.0 |
| Sensors | Timtempleton | CC BY-SA 4.0 |
| EV battery | Mario R. Duran Ortiz | CC BY-SA 3.0 |
| HSM | Alexander Klink | CC BY 3.0 |
| CAN attack | Snewkirk7953 | CC BY-SA 3.0 |

## Author

**Subash J**, DFIR Expert · [subashjaganathan.github.io](https://subashjaganathan.github.io)
Community: [DCG Coimbatore](https://linktr.ee/DCGCoimbatore) · Instagram [@dcgcoimbatore](https://instagram.com/dcgcoimbatore)
