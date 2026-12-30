# Awesome Cyberdeck [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome cyberdeck builds, hardware components, enclosures, software, and community resources.

A **cyberdeck** is a custom-built, portable personal computer—often ruggedized, modular, or inspired by cyberpunk aesthetics—combining single-board computers, compact displays, mechanical keyboards, battery packs, and custom enclosures.

## Contents

- [Featured Builds](#featured-builds)
  - [Clamshell and Rugged Case Decks](#clamshell-and-rugged-case-decks)
  - [Handheld and Pocket Decks](#handheld-and-pocket-decks)
  - [Wearable and Modular Decks](#wearable-and-modular-decks)
  - [SBC Camera Rigs and Cinema Cameras](#sbc-camera-rigs-and-cinema-cameras)
  - [DIY Audio, Synth, and Field-Recording Decks](#diy-audio-synth-and-field-recording-decks)
  - [Video Synthesizers and Glitch-Bending Decks](#video-synthesizers-and-glitch-bending-decks)
  - [Thermal Imaging and Field-Sensor Rigs](#thermal-imaging-and-field-sensor-rigs)
  - [VR, XR, and Spatial Computing](#vr-xr-and-spatial-computing)
- [Modular and Open-Hardware Laptops](#modular-and-open-hardware-laptops)
- [Hardware](#hardware)
  - [Single-Board Computers](#single-board-computers)
  - [Displays](#displays)
  - [Keyboards and Input](#keyboards-and-input)
  - [Power and Batteries](#power-and-batteries)
  - [Radio and Connectivity](#radio-and-connectivity)
  - [Panel-Mount Connectors and Bulkheads](#panel-mount-connectors-and-bulkheads)
  - [Camera Sensors and Open-Source Optical Modules](#camera-sensors-and-open-source-optical-modules)
  - [Cooling, Rigging, and Mounting Hardware](#cooling-rigging-and-mounting-hardware)
- [Enclosures and Fabrication](#enclosures-and-fabrication)
- [Software and Operating Systems](#software-and-operating-systems)
- [Design and Manufacturing Projects](#design-and-manufacturing-projects)
  - [2D Drawing, Graphics, and Panel Design](#2d-drawing-graphics-and-panel-design)
  - [3D CAD, Parametric Modeling, and 3D Scanning](#3d-cad-parametric-modeling-and-3d-scanning)
  - [Electronics Design, Schematics, and PCB EDA](#electronics-design-schematics-and-pcb-eda)
  - [Additive Manufacturing](#additive-manufacturing)
  - [Subtractive Manufacturing](#subtractive-manufacturing)
- [Firmware, Field Hardware, and On-Deck Software Projects](#firmware-field-hardware-and-on-deck-software-projects)
  - [Input, Pointing, and Controller Projects](#input-pointing-and-controller-projects)
  - [RF, Mesh, and Field Hardware Projects](#rf-mesh-and-field-hardware-projects)
  - [AI Hardware Debugging and Autonomous Firmware Tools](#ai-hardware-debugging-and-autonomous-firmware-tools)
  - [Portable Kits, Boot Firmware, and Lightweight OSes](#portable-kits-boot-firmware-and-lightweight-oses)
  - [Minimalist Desktops, TUIs, and Offline Field Apps](#minimalist-desktops-tuis-and-offline-field-apps)
  - [Binary Translation and Compatibility Layers](#binary-translation-and-compatibility-layers)
  - [Robotics, Autopilots, and Ground Control](#robotics-autopilots-and-ground-control)
  - [Spatial Mapping, SLAM, and Tactical Mesh](#spatial-mapping-slam-and-tactical-mesh)
- [Project Ideas](#project-ideas)
  - [Combined-Arms RC Battle Simulator Cyberdeck](#combined-arms-rc-battle-simulator-cyberdeck)
  - [Tactical AR HUD and Drone-Fusion Cyberdeck](#tactical-ar-hud-and-drone-fusion-cyberdeck)
- [Guides and Tutorials](#guides-and-tutorials)
- [Glossary and Acronyms](#glossary-and-acronyms)
  - [Input and Peripheral Bus Protocols](#input-and-peripheral-bus-protocols)
  - [Display Interfaces and Video Protocols](#display-interfaces-and-video-protocols)
  - [Camera, Sensor, and Optical Terms](#camera-sensor-and-optical-terms)
  - [USB-C and Power Delivery Protocols](#usb-c-and-power-delivery-protocols)
  - [Hardware, Connectors, and Firmware Terms](#hardware-connectors-and-firmware-terms)
- [Communities](#communities)
  - [Forums](#forums)
  - [Reddit](#reddit)
    - [Cyberdecks, Portable Terminals, and Modular Laptops](#cyberdecks-portable-terminals-and-modular-laptops)
    - [Single-Board Computers, Microcontrollers, and FPGAs](#single-board-computers-microcontrollers-and-fpgas)
    - [Displays, Keyboards, and Input Devices](#displays-keyboards-and-input-devices)
    - [Electronics, PCB Design, Reverse Engineering, and Repair](#electronics-pcb-design-reverse-engineering-and-repair)
    - [Power, Batteries, USB-C, and Off-Grid Energy](#power-batteries-usb-c-and-off-grid-energy)
    - [Radio, Wireless, and Field Hardware](#radio-wireless-and-field-hardware)
    - [CAD, 3D Scanning, and 3D Printing](#cad-3d-scanning-and-3d-printing)
    - [CNC, Machining, Laser Cutting, and Enclosure Fabrication](#cnc-machining-laser-cutting-and-enclosure-fabrication)
    - [Handheld and Console Modding](#handheld-and-console-modding)
    - [Watches, Wearables, and EDC Modding](#watches-wearables-and-edc-modding)
    - [DIY Audio, Synthesizers, and Portable Media Players](#diy-audio-synthesizers-and-portable-media-players)
    - [Retro Computing and Vintage Hardware](#retro-computing-and-vintage-hardware)
    - [Linux, Firmware, CLI, and Open-Source Software](#linux-firmware-cli-and-open-source-software)
    - [Self-Hosting, Homelabs, Storage, and Local AI](#self-hosting-homelabs-storage-and-local-ai)
  - [YouTube and Video Channels](#youtube-and-video-channels)
- [License](#license)

<details>
<summary><h2 id="featured-builds">Featured Builds</h2></summary>

_Complete DIY cyberdeck projects with build logs, schematics, bills of materials, or CAD files._

_Status tags: **Completed build** / **Printed & completed build** (physically built and documented), **Working prototype** (functional hardware, active iteration), **Active WIP** (ongoing development), **CAD only** (3D files published, not yet printed/tested), **3D files listed; print status unverified**, **Open platform / SDK** (reusable kit, firmware, or software stack), and **Archived** (read-only repository)._

<details>
<summary><h3 id="clamshell-and-rugged-case-decks">Clamshell and Rugged Case Decks</h3></summary>

_Hinged laptops, palmtops, and waterproof hard-case cyberdeck builds._

- [Chonky Palmtop](https://github.com/a8ksh4/chonky-palmtop) - **[Completed build]** Compact 3D-printed clamshell palmtop combining a Raspberry Pi 4, a 7-inch touchscreen, a high-capacity battery pack, and a vertically folding split `crkbd` (`Corne`) Miryoku-layout mechanical keyboard, with `STL` enclosure files.
- [CM Deck](https://github.com/sb-ocr/cmdeck) - **[Completed build]** Clamshell cyberdeck powered by a Raspberry Pi Compute Module 5 (`CM5`) featuring a custom carrier PCB, a low-profile mechanical keyboard, BOMs, firmware, PCB files, and a 3D-printable enclosure.
- [Cyberdeck - Triskel_mk1](https://www.thingiverse.com/thing:7010296) - **[Printed & completed build (+1 community make)]** 3D-printed Raspberry Pi 4 cyberdeck by `yvan-stl` on Thingiverse featuring a touchscreen, speaker with integrated sound card, voltmeter, and 4-cell `18650` battery pack with external protection board, printed on an Ender 3 V2 with BOM and build video.
- [Cyberdeck 1.1.0](https://www.thingiverse.com/thing:7038518) - **[Printed & completed build]** Custom Raspberry Pi 4 cyberdeck by `rawkout1337` on Thingiverse featuring a 7-inch touchscreen, trackball, 68-key mechanical keyboard, dual USB 3.0 ports, stereo speakers, Wi-Fi antenna, USB-C power, and front microSD slot (photos and build log provided; no full assembly/wiring guide).
- [cyberDeck_2022](https://github.com/wdbm/cyberDeck_2022) - **[Completed build]** Raspberry Pi cyberdeck housed in a classic ThinkPad 380E shell pairing a ThinkPad USB keyboard with middle-button TrackPoint scrolling, an HDMI LCD, an `SPI` e-ink secondary display, and an `OV2643` camera (`GPL-3.0`).
- [CyberPi](https://www.printables.com/model/1162290-cyberpi-raspberry-pi-5-powered-cyberdeck) - **[Printed & completed build]** Articulating-arm Raspberry Pi 5 cyberdeck by `TheGrahamReaper` (also on [Thingiverse](https://www.thingiverse.com/thing:6917694)) with an M.2 NVMe HAT, USB 3.0 hub, and `QMK` keyboard with toggleable mouse layer, printed in PETG as a laptop replacement.
- [CyZooNiC Cyberdeck](https://github.com/CyZooNiC/cyberdeck) - **[Completed build]** Rugged `Pelican 1450` hard-case cyberdeck built around a Raspberry Pi 3B with a custom SDR controller PCB, `ESP32` auxiliary controller, `INA226` voltage/current monitor, guarded toggle switches, 3S2P battery/BMS, BOM, and 3D-printable lid/base plates.
- [DSpi3](https://github.com/borpendy/Dspi3) - **[Working prototype / Experimental]** Open-source dual-720p-screen Raspberry Pi `CM5` clamshell handheld (3rd-generation successor to [DSpi](https://github.com/borpendy/DSpi)) with redesigned cooling, custom electronics, firmware, build guide, Blender CAD, and 3D print files.
- [Ducktop2](https://github.com/EwoudVV/ducktop2) - **[Working prototype]** From-scratch open-source 16-inch clamshell cyberdeck laptop built on a `LattePanda Mu` compute module with full `KiCad` schematics (carrier board, EC MCU, power/battery, audio, and external radio daughterboard interface) and flush-case CAD models.
- [Field Terminal V2](https://www.thingiverse.com/thing:7218522) - **[Printed & completed build]** Rugged Kali Linux field cyberdeck by `MadMax5151` on Thingiverse built around a desoldered Raspberry Pi 3B+, 4.3-inch `Waveshare` DSI LCD, `Rii mini X1` keyboard, mSATA/M.2 SSD, `RTL8812AU` Wi-Fi adapter with SMA antenna, active cooling, and 4×`18650` (`14,000 mAh`) battery pack with `NTC 5D-9` inrush limiter.
- [FrameDeck](https://github.com/brickbots/framedeck) - **[Completed build]** Open-source x86 cyberdeck by `brickbots` built around a standalone Framework Laptop mainboard in a hinged acrylic and 3D-printed enclosure, including `Fusion 360` (`F3Z`) CAD, printable parts, `KiCad` files, and PCB `Gerbers`.
- [Framework Cyberdeck](https://github.com/BenMakesEverything/cyberdeck) - **[Completed build]** Custom rugged portable PC by `BenMakesEverything` combining a Framework Laptop mainboard, Expansion Cards, battery, and speakers with laser-cut or machined plates, a segmented 3D-printed frame (`STEP`/`STL`/`F3Z`), and Arduino trackball firmware.
- [Lambda Cyberdeck 910](https://github.com/CodyTolene/Lambda-Cyberdeck-910) - **[Completed build]** Step-by-step `Nanuk 910` hard-case SDR cyberdeck featuring a Raspberry Pi 4, `RTL-SDR`, 7-inch display, panel-mounted I/O ports, setup scripts, and custom 3D-printed `STL`/`3MF` mounting hardware.
- [Little Luggable](https://github.com/jbmorley/little-luggable) - **[Completed build]** Rugged Raspberry Pi 5 cyberdeck housed in a `Pelican 1150` Protector Case featuring a fully custom mechanical keyboard engineered to fit the case lid, with open documentation and manufacturing files ([project page](https://little-luggable.jbmorley.co.uk/)).
- [Micro Journal](https://github.com/unkyulee/micro-journal) - **[Completed build]** Open-source distraction-free writing cyberdeck series (including Raspberry Pi Zero 2 W revisions) combining a compact mechanical keyboard and widescreen display.
- [Pelican-Deck](https://github.com/Jake-Simek/Pelican-Deck) - **[Completed build]** Self-contained `Pelican 1150` Raspberry Pi 4 cyberdeck featuring a 7-inch display, integrated keyboard, dual-pack battery power, active cooling fans, water-resistant external ports (`USB`, Ethernet, `HDMI`, `USB-C`), charging schematic, and `STEP`/`STL`/`3MF` enclosure files.
- [PiDeck (V2 / V3)](https://makerworld.com/en/models/3002561-pideck-v2-7-inch-cyberdeck-with-raspberry-pi-5) - **[Printed & completed builds]** Bolted 7-inch Raspberry Pi 5 cyberdeck series by `Screase3D` on MakerWorld (with [V3](https://makerworld.com/en/models/3856577-pideck-v3-7-inch-cyberdeck-with-raspberry-pi-5) and [original V1](https://makerworld.com/en/models/2619704-pideck-7-inch-cyberdeck-with-raspberry-pi-5)) featuring a `Waveshare` IO board/NVMe HAT, `Geekworm` PD power module, camera mount, quick-access magnetic flap, and editable `.step` CAD files.
- [PiMech Deck](https://github.com/brickbots/pimech_deck) - **[Completed build]** Lightweight Raspberry Pi Zero cyberdeck with an adjustable hinged 7-inch LCD, a 36-key low-profile `QMK` mechanical keyboard, an integrated 3-port USB hub, a 4500 mAh battery, and segmented 3D-printed + metal-plate `F3D` CAD files.
- [PinkPad](https://crafty.moe/pinkpad.htm) - **[Completed build]** Compact ~11-inch 3D-printed DIY clamshell laptop by `az4521` combining a Dell Vostro 5481/5485 motherboard, a ThinkPad X61 keyboard with TrackPoint ([custom USB controller](https://github.com/az4521/Pinkpad_Keyboard_Controller) / [OSH Park PCB](https://oshpark.com/shared_projects/3l395XbG)), a 10.4-inch LVDS display via a `PTN3460` eDP-to-LVDS bridge, and open `.stl`/`.skp` chassis files ([Hackaday feature](https://hackaday.com/2024/04/01/pinkpad-a-diy-laptop-you-must-print-in-pink/), [ThinkPads Forum thread](https://forum.thinkpads.com/viewtopic.php?t=133237)).
- [PUC (Personal Utility Cyberdeck)](https://www.thingiverse.com/thing:5877289) - **[Printed & completed build]** 3D-printed Raspberry Pi cyberdeck by `Cheat_Steve10` on Thingiverse using heat-set inserts, a 7-inch display plus secondary status screen, mechanical keyboard, XLR digital audio output, Ethernet, speaker/volume knob, and rear `I2C`/`SPI`/`UART`/PWM expansion ports.
- [Raspberry Pi 400 Cyberdeck Case](https://www.thingiverse.com/thing:6335715) - **[Printed & completed build]** Clamshell laptop-style 3D-printable enclosure by `thebjtfellow` on Thingiverse pairing a `Raspberry Pi 400` keyboard computer with a `Magedok` 9-inch `1280×720` HDMI touch monitor.
- [Raspberry Pi 7" Cyberdeck & SDR Terminal (Apache 2800)](https://makerworld.com/en/models/2573809-raspberry-pi-7-cyberdeck-sdr-terminal-case) - **[Printed & completed build]** Drop-in 3D-printable frame on MakerWorld for a Harbor Freight `Apache 2800` case housing a Raspberry Pi 4 or 5, official 7-inch touchscreen, internal USB hub, GPIO breakout, 30 mm cooling fan and speaker, `Arducam` PiCam, and panel-mount USB-C/Ethernet/audio/SMA ports.
- [RPI DEV](https://github.com/sector07-dev/RPI_DEV) - **[Active WIP / Working prototype]** Dual-screen cyberstation/cyberdeck by `sector07-dev` pairing a Raspberry Pi 4 or 5 with two swiveling 9-inch touchscreens, exposed 40-pin `GPIO`/`I2C` breakout ports, programmable buttons/encoder/slider, `KiCad` PCBs, `STEP`/`STL` files, BOM, and assembly instructions.
- [Sebastian](https://github.com/veebch/sebastian) - **[Completed build]** Minimalist open-source Raspberry Pi `CM5` touchscreen cyberdeck/desktop combining a `CM5`, a Waveshare PoE carrier board, a 10-inch Raspberry Pi Touch 2 display, an NVMe drive, and `FreeCAD`/`STL` enclosure and stand files.
- [The Recovery Kit 3 (Jay Doscher)](https://www.doscher.com/the-recovery-kit-3/) - **[Completed build; CAD subscriber-gated]** Rugged `Pelican Storm iM2200` cyberdeck with a 13.3-inch `Waveshare` AMOLED touchscreen, modular Raspberry Pi 4/5 compute bay, no-solder wiring, and dual 99 Wh `SmallRig` V-Mount batteries (one per rail; not hot-swappable without a buffer circuit; also covered on [Hackster.io](https://www.hackster.io/news/jay-doscher-s-recovery-kit-3-scales-things-up-and-gains-dual-batteries-for-field-use-ccecec7bdbf4)).
- [ThinkPad Keyboard Mod (Framework Laptop)](https://framework.wiki/docs/community-projects/hardware/thinkpad-keyboard-mod/) - **[Working prototype]** Collaborative community mod adapting ThinkPad `T480s` (Framework 13) and `X1 Carbon Gen 10` (Framework 16) keyboards with working `PS/2` TrackPoints for Framework laptops.

</details>

<details>
<summary><h3 id="handheld-and-pocket-decks">Handheld and Pocket Decks</h3></summary>

_Thumb-keyboard terminals, pocket Linux handhelds, and microcontroller palmtops._

- [Aegis (7" CM4 Handheld)](https://github.com/juckettd/RaspberryPiCM4Handheld7Inch) - **[Completed build / Docs WIP]** Open-source 7-inch Raspberry Pi Compute Module 4 (`CM4`) handheld with v1/v2 CAD and hardware files plus assembly documentation (author notes design finalized, instructions still WIP).
- [Beepy (Beepberry)](https://github.com/sqfmi/beepy-hardware) - **[Completed & commercially produced]** Open-hardware pocket Linux handheld pairing a Raspberry Pi Zero W/2 W with a sunlight-readable monochrome `Sharp Memory LCD` and a BlackBerry-style physical keyboard/touchpad, including `KiCad` schematics, 3D enclosure files, and [companion software repository](https://github.com/beeper/beepy).
- [Bumble Berry Pi](https://github.com/samcervantes/bumble-berry-pi) - **[Completed build]** Low-cost, quick-assembly pocket cyberdeck built around a standard Raspberry Pi (such as a `3B+`), a 4.3-inch touchscreen, a mini QWERTY keypad, a 37 Wh battery, and a 2-piece 3D-printed `STL` enclosure.
- [CutiePi Tablet](https://github.com/cutiepi-io/cutiepi-board) - **[Completed & commercially produced]** Open-source Raspberry Pi `CM4` Linux tablet featuring custom carrier board schematics, PCB layout, and BOM alongside a [3D enclosure repository](https://github.com/cutiepi-io/cutiepi-enclosure), MCU firmware, and custom mobile shell.
- [Cyberboy v1.0](https://www.thingiverse.com/thing:6921480) - **[Printed & completed build]** Compact 3D-printed handheld cyberdeck by `rauven` (also on [MakerWorld](https://makerworld.com/en/models/2878412-cyberboy-v1-0-another-raspberry-pi-cyberdeck)) built around a Raspberry Pi 5 with active cooler and a 4.3-inch touchscreen.
- [Cyberdore](https://www.printables.com/model/369948-cyberdore-rpi-powered-cyberdeck) - **[Printed & completed build]** Compact 3D-printed cyberdeck shell by `Tommi L.` on Printables supporting a Raspberry Pi (`1`/`2`/`3`/`4`/Zero), 3.5-inch LCD (e.g., `Waveshare`), front-mounted `Rii X1` mini wireless keyboard, `18650` battery shield, and optional 1.5-inch OLED slot.
- [CyberPlug 3.0](https://www.printables.com/model/1583012-handheld-foldable-cyberdeck-cyberplug-30) - **[Printed & completed build (+1 community make)]** Foldable handheld Raspberry Pi 4 cyberdeck by `PickentCode` (also on [Thingiverse](https://www.thingiverse.com/thing:7287373) and [MakerWorld](https://makerworld.com/en/models/2347393-handheld-foldable-cyberdeck-cyberplug-3-0)) with a 4-inch IPS touchscreen, removable `Rii K06` keyboard and 5000 mAh power bank, magnetic hinged frame, and an internal GPIO-wired breadboard accessible from the back panel.
- [GameTiger](https://github.com/codetiger/GameTiger) - **[Completed build]** Open-source `RP2040` handheld console built on a custom PCB designed from scratch (`MIT`).
- [Hackberry-Pi Zero](https://github.com/ZitaoTech/Hackberry-Pi_Zero) - **[Completed & commercially produced]** Pocket Raspberry Pi Zero 2 W Linux terminal combining a 4-inch `720×720` TFT display, salvaged BlackBerry keyboard, and `I2C` expansion port, with schematics, mechanical drawings, and 3D-printable enclosure files.
- [HackberryPi CM5](https://github.com/ZitaoTech/HackberryPiCM5) - **[Completed & commercially produced]** Ultra-portable handheld Linux computer powered by a Raspberry Pi `CM5` compute module with a 4-inch `720×720` TFT touchscreen, NVMe slot, salvaged BlackBerry keyboard, mechanical drawings, 3D models, and hardware setup guides.
- [Modem Thing](https://github.com/bkovac/modem-thing) - **[Completed build]** Pocket Linux texting cyberdeck converting an inexpensive `MSM8916` 4G LTE hotspot into a standalone handheld with a `Clicks` physical keyboard and `Sharp Memory LCD`, including `STEP` enclosure files, helper PCB files, and kernel driver patches ([build write-up](https://bkovac.github.io/modem-thing/)).
- [Mu Cyberdeck](https://github.com/BenMakesEverything/Mu_Cyberdeck) - **[Completed build]** Tablet-style x86 cyberdeck built around a `LattePanda Mu` compute module, an 11.6-inch touchscreen, dual `M.2` slots, and a custom slide-out 62-key `QMK` mechanical keyboard, with `KiCad` carrier/keyboard PCBs and 3D CAD files.
- [N-O-D-E Handheld Linux Terminal (v1 / v2 / v3)](https://n-o-d-e.net/terminal_3.html) - **[Completed builds]** Classic clamshell/handheld Linux terminal series built around Raspberry Pi / Pi 2 / Pi 3 boards and off-the-shelf displays, keyboards, and batteries (also [v1 build guide](https://n-o-d-e.net/terminal.html) and [v2 overview](https://n-o-d-e.net/terminal_2_overview.html)).
- [N-O-D-E Zero Terminal (v2 / v3)](https://n-o-d-e.net/zeroterminal3.html) - **[Working prototypes]** Portable Raspberry Pi Zero W handheld Linux terminals; [v2](https://n-o-d-e.net/zeroterminal2.html) pairs a 3.5-inch `480×272` display, Bluetooth keyboard, and 4000 mAh LiPo, while v3 introduces a custom main PCB and modular slide-out keyboard backpack.
- [Nyx-CYberDeck](https://makerworld.com/en/models/3071924-pi-5-cyberdeck-terminal-nyx-cyberdeck) - **[Printed & completed build]** Night-vision-inspired Raspberry Pi 5 handheld terminal on MakerWorld featuring a 4.4-inch `Waveshare` touchscreen, embedded mini backlit QWERTY keyboard, IR illumination and toggle switches, exhaust fan, and hand-bent 2 mm stainless steel roll-cage rails.
- [Open Source Science Tricorder Cyberdeck](https://github.com/tricorderproject/cyberdeck) - **[Working prototype]** Handheld multi-sensor field research cyberdeck combining a `ClockworkPi uConsole` and `ESP32` co-processor with scientific sensors (including a microspectrometer and magnetometer), custom breakout PCBs, `OpenSCAD` housings, and Python/ESP32 software.
- [Penkēsu Computer](https://github.com/penk/penkesu) - **[Completed build]** Retro-style folding handheld PC powered by a Raspberry Pi Zero 2 W, a 7.9-inch `1280×400` widescreen display, a 48-key ortholinear mechanical keyboard, and repurposed Game Boy Advance SP hinges, with `STEP`/`STL` CAD and firmware ([project site](https://penkesu.computer)).
- [Pi Zero 2 Palmtop/Cyberdeck (revised)](https://www.printables.com/model/1836349-pi-zero-2-palmtopcyberdeck-revised) - **[3D files listed; print status unverified]** Revised 3D-printable Raspberry Pi Zero 2 palmtop/cyberdeck enclosure on Printables.
- [PiBerry 1.7–2.0](https://github.com/CarbonComputers/PiBerry-2.0) - **[Completed build / Build guide]** Compact modular Raspberry Pi Zero cyberdeck with build guide, photos, and supporting files (companion to `PiBerry v12`, `MIT`).
- [PiBerry v12](https://github.com/CarbonComputers/Piberry-12) - **[Completed build]** Pocket handheld Linux terminal supporting Raspberry Pi Zero 2 W or `CM4` (via mini carrier), HyperPixel 4.0-inch or 3.5-inch displays, BBQ20 keyboard firmware, `KiCad` files, and 3D-printable `STL` shells.
- [piBrick (Pocket-CM5)](https://github.com/amarullz/piBrick) - **[Completed build]** Smartphone-sized Raspberry Pi `CM5` handheld Linux PC with a 3.92-inch AMOLED touchscreen, BlackBerry Q20 QWERTY keyboard and trackpad, open hardware files, and [Linux kernel drivers and overlays](https://github.com/amarullz/pibrick-drivers).
- [Pico Pal](https://github.com/peterk268/Pico-Pal) - **[Working hardware / Crowd Supply]** Pocket handheld for games and music built on the `RP2350` microcontroller (`GPL-3.0`).
- [PicoCalc](https://github.com/clockworkpi/PicoCalc) - **[Completed & commercially produced]** Cost-effective portable `MCU` terminal by ClockworkPi with prebuilt binaries, docs, and companion hardware resources.
- [PicoPocket-Royale](https://github.com/Megazoids-Hut/PicoPocket-Royale) - **[Completed build]** DIY `RP2040`/`RP2350` handheld based on the open-source `PicoPad` schematic with a 2.8-inch display, `PAM8302A` amp, headphone jack, and volume wheel.
- [QAZ Cyberdeck](https://github.com/g1sbi/qaz-cyberdeck) - **[Completed build]** Compact all-in-one handheld cyberdeck combining a `Banana Pi M2 Zero` SBC, a 7.9-inch ultrawide display, and a 35% `QAZ` mechanical keyboard running `Vial` firmware, with printable `STL` case files and keymap configuration.
- [Retro Lite CM4](https://github.com/StonedEdge/Retro-Lite-CM4) - **[Completed build]** Switch-Lite-inspired Raspberry Pi `CM4` landscape handheld powered by a 4000 mAh LiPo battery, featuring custom HID controller/`ATtiny84` firmware, overlays, BOM, and 3D CAD/`STL` files.
- [RP Zero CyberDeck](https://www.printables.com/model/1976333-rp-zero-cyberdeck) - **[3D files listed; print status unverified]** 3D-printable Raspberry Pi Zero cyberdeck model on Printables.
- [SHARPIKEEBO V2025](https://github.com/ccadic/sharpikeebo) - **[Completed build / Public release]** Miniature Raspberry Pi Zero 2 W shield pairing a `Sharp Memory Display` with a compact USB keyboard.
- [Tactigachi](https://github.com/jasoncast880/tactigachi) - **[Active WIP]** `RP2040`-based pocket PDA firmware and custom PCB project.
- [The 2026 Cyberdeck](https://www.printables.com/model/1836118-the-2026-cyberdeck) - **[Printed & completed build]** Minimalist screenless/keyboardless Raspberry Pi Zero 2 W pocket compute module by `Denys` (also on [Thingiverse](https://www.thingiverse.com/thing:7388670)) controlled from a smartphone over BLE via the `Murmur` open-source terminal/AI app.
- [The Naturalist](https://github.com/bitshiftcrazy/naturalist) - **[Completed build]** Antique field-instrument-styled pocket cyberdeck housed in a compact wooden pencil case using a Raspberry Pi Zero 2 W, a 4-inch six-color `Inky Impression` e-ink display, a custom 42-key `RP2040` pushbutton keyboard PCB (`KiCad`/`Gerbers`), `STL` parts, and offline field-guide software ([build log](https://missmolerat.com/posts/naturalist/)).
- [TypixDeck](https://github.com/TypixNode/TypixDeck-schematics) - **[Hardware docs / Schematic release]** Palm-sized CNC-aluminum Linux handheld accepting Raspberry Pi `CM4` or `CM5` with an `ESP32-S3` co-processor, a 3.2-inch `1024×768` IPS touchscreen, and a 61-key `QMK` keyboard (open netlist and interactive schematic explorer plus firmware in the [TypixNode GitHub org](https://github.com/TypixNode)).
- [UNIHIKER Terminal-Cyberdeck](https://www.thingiverse.com/thing:7331105) - **[Printed & completed build]** Compact angled handheld terminal shell by `MikeMakesStuffs` on Thingiverse turning a `DFRobot UNIHIKER` board into a self-contained pocket cyberdeck.

</details>

<details>
<summary><h3 id="wearable-and-modular-decks">Wearable and Modular Decks</h3></summary>

_Head-mounted HUDs, wrist/forearm rigs, smartwatches, and rail-based modular decks._

- [Andrey Utkin's Wearable Computer](https://github.com/andrey-utkin/wearable-computer) - **[Completed build]** Daily-driven Linux wearable rig documented with photos and video, pairing a Raspberry Pi 4 (in a FLIRC metal case) inside a Montane running vest, a 16,750 mAh UPS-style USB power bank, a `Twiddler 3` chorded keyboard, and a wrist-mounted smartphone display over USB networking (build documentation only; off-the-shelf components, no custom CAD/PCB).
- [Argus](https://github.com/glfharris/argus) - **[Working prototype]** Physically built and photographed head-mounted clinical barcode-verification HUD combining `Brilliant Labs Frame` monocular smart glasses, a Raspberry Pi Zero 2 W, a camera module, iterated 3D-printed `FreeCAD` mounting brackets, and Python/OpenCV HUD software.
- [Ban-Rays](https://github.com/NullPxl/banrays) - **[Working prototype / WIP]** Counter-surveillance glasses designed to detect nearby camera-equipped smart glasses; the v1 physical BLE-fingerprinting prototype is built and photographed, while the IR optical reflection-sweep detector remains experimental WIP.
- [Brilliant Labs Frame](https://github.com/brilliantlabsAR/frame-codebase) - **[Completed & commercially produced / Open firmware]** Open-source firmware and codebase for Brilliant Labs' lightweight monocular AR HUD glasses (`nRF52840`, micro-OLED waveguide optics, camera, and Lua scripting over BLE).
- [Clawtype](https://github.com/akavel/clawtype) - **[Completed build]** Wearable one-handed chorded keyboard and mouse (a `Chordite` variant) running embedded Rust firmware on a SparkFun Pro Micro `RP2040`, paired with published 3D-printable parts on Printables.
- [Decktrix](https://github.com/Decktrix-Lab/decktrix) - **[Early prototype / WIP]** Compact pocket-sized modular Linux handheld cyberdeck featuring a universal expansion connector for hot-swappable hardware modules, with open hardware files, OS image builder, and custom software overlays (author notes early development with significant design changes expected).
- [DesignatedFreeCadDevice (DFCD)](https://github.com/ArcticEnrichmentCenter/DFCD-cyberdeck-files) - **[Working prototype / Partial build]** Rail-based modular cyberdeck built for running `FreeCAD` in the workshop, featuring a central sliding-screen core concealing a mechanical keyboard plus detachable bottom-rail input, trackball, scroll-handle, and `NP-F` battery modules (`STEP`/mesh CAD and hardware BOM; screen, keyboard, and trackball working while the left scroll handle and connection module remain unwired).
- [diy-ar-glasses](https://github.com/HenryAgentTeam/diy-ar-glasses) - **[Completed build]** Low-cost open-source clip-on text HUD built from a micro-OLED, convex lens, beam-splitter combiner, 3D-printable housing, and an `XIAO ESP32-S3 Sense` (`MIT`).
- [ESP32 Smartwatch (Bellafaire)](https://github.com/Bellafaire/ESP32-Smart-Watch) - **[Completed build]** Physically built open-source `ESP32-WROOM` wristwatch iterated through Rev 5 with `FreeCAD`/`STL` 3D-printed cases, custom PCBs, build photos/videos, and Arduino firmware.
- [Iron Man Gauntlet — Mark 1](https://github.com/TobyM-engineering/Iron-Man-Gauntlet-Mark-1) - **[Completed build]** Fully 3D-printed, wired, and demonstrated `ESP32` forearm gauntlet and flex-sensor glove featuring dual `BNO085` IMUs, round touchscreen, thermal camera, LiDAR, servo armor plates, and single-wire ExpressLRS gesture-controlled drone flight.
- [Kinetikeys Chorder](https://github.com/liorgonnen/kinetikeys-chorder) - **[Working prototype / Inactive]** Physically built, 3D-printed wearable wireless mechanical chording keyboard designed for typing while walking; left-hand printable `STL` files and firmware are published (documentation unfinished; inactive since 2020).
- [MentraOS](https://github.com/Mentra-Community/MentraOS) - **[Active / Open platform]** Open-source smart-glasses operating system and app platform (successor to `OSSG`) supporting live captions, view streaming, AI assistants, and hands-free capture across compatible AR glasses (`Apache-2.0`).
- [ModuDeck](https://github.com/meepodeep/ModuDeck) - **[Completed build]** Physically 3D-printed and demonstrated screw-fastened, multi-SBC modular cyberdeck exoskeleton with swappable compute cartridges (Raspberry Pi 5, Raspberry Pi Zero 2 W, and `LattePanda Mu`), swappable high/low-capacity battery modules, magnetic USB/`XT60` interconnects, `STL`/`STEP` files, and BOM.
- [Open Source Smart Glasses (OSSG)](https://github.com/Mentra-Community/OpenSourceSmartGlasses) - **[Prototyped / Hardware discontinued]** 3D-printed and tested open-source display smart glasses with mechanical CAD, electronics, and firmware files; hardware development halted in 2024 as the team pivoted to `AugmentOS`/`MentraOS` software.
- [Open-Smartwatch (Light / GPS)](https://github.com/Open-Smartwatch/open-smartwatch-light) - **[Completed build (Light) / Unreleased hardware (GPS)]** Open-source `ESP32` smartwatch ecosystem with `KiCad` PCBs, 3D-printable `STL` shells ([3d-files](https://github.com/Open-Smartwatch/3d-files)), and [open-smartwatch-os](https://github.com/Open-Smartwatch/open-smartwatch-os); the [GPS board](https://github.com/Open-Smartwatch/open-smartwatch-gps) remains unreleased because the chosen GPS module failed to work reliably while worn.
- [OpenGlass](https://github.com/BasedHardware/OpenGlass) - **[Completed DIY build / Superseded]** Clip-on `ESP32-S3` AI smart-glasses add-on with firmware and a 3D-printable glasses mount `STL`; this repository is unmaintained and superseded by [BasedHardware/omi](https://github.com/BasedHardware/omi).
- [OpenSource-Ai-Glasses](https://github.com/Iam5tillLearning/OpenSource-Ai-Glasses) - **[Active WIP / Early development]** Embedded Linux (`RV1106B`) standalone AI smart-glasses platform with C/C++ SDK, RTSP streaming, BLE, audio/camera support, hardware files, and mobile companion client (~45% documentation completeness).
- [Portable Hand-Tracking Cyberdeck](https://github.com/awesomebrownies/cyberdeck) - **[Completed prototype]** Physically 3D-printed, wired, and demoed wearable-strap/sling-mountable Raspberry Pi 5 cyberdeck featuring foldable dual side controllers with distance-sensor hand-tracking input, Picatinny accessory rails, custom PCBs, `CAD` files, firmware, and BOM (the planned PLA spring shock-cage proved too flexible and was bypassed in final assembly).
- [Project North Star](https://github.com/leapmotion/ProjectNorthStar) - **[Completed & community-built]** Widely replicated open-source dual-`1600×1440` 120 Hz AR head-mounted display with 3D-printable mechanical CAD, electronics schematics, and [community documentation](https://github.com/projectnorthstar/Documentation) spanning active revisions like `Deck X` and `Northstar Next`.
- [QuietFrame](https://github.com/DresdenGman/QuietFrame) - **[Earlier prototype built; v0.4 CAD unfabricated]** Sub-$35 open-source low-vision navigation AI glasses with an explicit status matrix: runnable software and 20 earlier physical prototype units donated to communities, while the v0.4 glasses enclosure is currently CAD/Blender renders awaiting physical fabrication and fit validation.
- [Raspberry Pi 5 On-Body Cyberdeck Case](https://www.printables.com/model/1564467-raspberry-pi-5-on-body-cyberdeck-case) - **[Printed & completed build]** Strap-mounted wearable Raspberry Pi 5 field unit by `Angie <3` on Printables housing a `Geekworm X1202` 4×`18650` UPS, `52Pi EP-0246` NVMe HAT, `Ice Tower` cooler, `Arducam` camera behind watch glass, keyed power switch, and D-ring shoulder-strap mounts.
- [Raspipboy-3000](https://github.com/ColtonMcCasland/Raspipboy-3000) - **[Completed build]** Physically built and photographed wrist-mounted Raspberry Pi Pip-Boy 3000 with a 3.5-inch `PiTFT` touchscreen, rotary encoder inputs, wiring diagrams, Python UI, and modified `STL` enclosure files.
- [ScouterHUD](https://github.com/GNeironiAR/scouterHUD) - **[Software working / Hardware concept only]** Open-source monocular Raspberry Pi AR HUD ecosystem with tested Python HUD software, Flutter companion app, and IoT device emulator, while the clip-on modular headband hardware is still a concept with no CAD/`STL` files or physical build published yet.
- [SidekickOS](https://github.com/siersidekick/SidekickOS) - **[Active prototype / WIP]** Open-source `ESP32-S3` clip-on smart-glasses hardware and firmware platform with camera capture, 3D-printable clip files, and BLE audio streaming still in progress.
- [Totally-Spies-ComPowder](https://github.com/esha-ahmed/Totally-Spies-ComPowder) - **[Active WIP / Firmware only in repo]** `ESP32-S3` wearable/pocket round clamshell cyberdeck with a 1.28-inch touchscreen, `QMI8658` IMU gesture input, and `LVGL` UI; marked in-progress with speaker output planned and 3D enclosure files not yet uploaded to the repository.
- [VECDEC](https://github.com/svenscore/vecdec) - **[Completed build (v1.0 & v1.1)]** Daily-driven versatile ergonomic Raspberry Pi cyberdeck built around a split mechanical keyboard (also usable standalone as an external keyboard) with internal breakout mounting bays, external `SAO` (Simple Add-On) expansion ports, `Meshtastic` radio support, `KiCad` files, and `STL` enclosure models.
- [Watchy](https://github.com/sqfmi/Watchy) - **[Completed & commercially produced]** Fully open-source `ESP32` e-paper smartwatch with firmware, hardware schematics, and 3D-printable case options available both as DIY files and pre-built hardware.
- [Wearable Cyberdeck (Pip-Boy Style)](https://github.com/EzioDEVio/wearable_cyberdeck) - **[Completed build]** Physically 3D-printed, painted, wired, and tested dual-computer forearm cyberdeck combining an `ESP32-P4` touchscreen survival HUD and a Raspberry Pi Zero + 3.5-inch lid display with `LoRa`/Meshtastic, GPS, mini solar panel, `STL` enclosure files, and wiring guide.
- [Wrist Deck (Pimoroni Badgeware)](https://www.printables.com/model/1905101-wrist-deck-wearable-forearm-cyberdeck-for-pimoroni) - **[CAD only / Not yet printed or tested]** Forearm-mounted sci-fi wrist cyberdeck shell on Printables for a `Pimoroni Badgeware` badge with a 12°-tilted screen and Multi-Sensor Stick pod; author notes it is checked in CAD only and not yet physically tested.
- [ZSWatch](https://github.com/ZSWatch/ZSWatch) - **[Completed & actively developed (v4 hardware)]** From-scratch open-source `nRF5340` / `Zephyr RTOS` smartwatch with fabricated v4 PCBs, 3D-printed resin and CNC stainless-steel cases, full `KiCad` hardware files, and firmware (HR extension board WIP).

</details>

<details>
<summary><h3 id="sbc-camera-rigs-and-cinema-cameras">SBC Camera Rigs and Cinema Cameras</h3></summary>

_Open-source SBC digital cameras, CinemaDNG cinema rigs, enclosures, and companion SDKs._

- [Apertar D1](https://github.com/Apertar-Studio/Apertar-D1) - **[Active / Open hardware]** Open-source cinema camera built around a Raspberry Pi 5 and Sony `IMX585` (`MIT`).
- [AXIOM Beta Hardware](https://github.com/apertus-open-source-cinema/beta-hardware) - **[Open hardware]** Modular open-source 4K digital cinema camera hardware repository from the apertus° project.
- [CineMate](https://github.com/Tiramisioux/cinemate) - **[Active]** Open-source manual controls and GUI boilerplate for `cinepi-raw` on Raspberry Pi 4 and 5, supporting `IMX477`, `IMX296`, `IMX283`, and `IMX585` sensors.
- [CinePI](https://github.com/schoolpost/CinePI) - **[Archived / Completed build]** Original Raspberry Pi 4B + HQ Camera (`IMX477`) 12-bit CinemaDNG open-source cinema camera template with CAD files, 4-inch touchscreen UI, and USB 3.0 SSD recording (`CC-BY-SA-4.0`).
- [CinePi Frame8 Build Guide](https://github.com/gittrahan/CinePi-Frame8-Build-Guide) - **[Build guide]** Assembly guide for the 3D-printed CinePi Frame8 box-camera rig.
- [CinePi Kurokesu](https://github.com/Kurokesu/cinepi-kurokesu) - **[Active]** Open-source cinema camera platform for Raspberry Pi 5 featuring 12-bit CinemaDNG recording and a Qt Quick touchscreen UI built on `libcamera` (`GPL-3.0`).
- [cinepi-cad-models](https://github.com/cinepi/cinepi-cad-models) - **[Reference files]** Repository of CAD and 3D-printable enclosure files for CinePI camera rigs.
- [cinepi-gui](https://github.com/cinepi/cinepi-gui) - **[Software framework]** Graphic user interface framework for CinePI cameras (`MIT`).
- [cinepi-sdk](https://github.com/cinepi/cinepi-sdk) - **[SDK / OS image]** Collection of software components and pre-built Debian Bookworm images for developing Raspberry Pi open-source cinema cameras.
- [Saturnix Camera](https://github.com/Yutani140x/saturnix-camera) - **[Active / Completed build]** Open-source digital camera with custom hardware, physical controls, 2-inch LCD live view, and on-device film-like rendering (`MIT`).
- [Tiny Film Camera](https://github.com/SuveenE/tiny-film-camera) - **[Active / Completed build]** Compact Raspberry Pi Zero 2 W and Camera Module 3 digital camera with physical controls, film-inspired looks, and a phone-friendly gallery (`MIT`).

</details>

<details>
<summary><h3 id="diy-audio-synth-and-field-recording-decks">DIY Audio, Synth, and Field-Recording Decks</h3></summary>

_Portable SBC synthesizers, grooveboxes, multi-effects pedalboards, and modular audio tools._

- [Bela](https://github.com/BelaPlatform/Bela) - **[Active / Open platform]** Ultra-low-latency embedded audio and sensor computing platform (core code and browser IDE) widely used for custom instruments, DSP rigs, and field audio hardware.
- [MODEP](https://blokas.io/modep/) - **[Completed platform; image repo archived]** Virtual `LV2` audio-plugin pedalboard (`MOD-UI` / `MOD-HOST` emulator) for Raspberry Pi and Pisound/compatible sound cards (see also [archived image builder](https://github.com/BlokasLabs/modep), `BSD-3-Clause`).
- [monome norns](https://github.com/monome/norns) - **[Active / Completed platform]** Open-source Raspberry Pi-based sound computer running `Lua` and `SuperCollider` scripts as interchangeable synthesizers, loopers, and field-processing instruments (`GPL-3.0`).
- [NeuralPi](https://github.com/GuitarML/NeuralPi) - **[Completed build]** Raspberry Pi guitar pedalboard using neural networks to emulate real amplifiers and effects in real time (`GPL-3.0`).
- [OTTO](https://github.com/OTTO-project/OTTO) - **[WIP / Inactive]** Open-source all-in-one hardware sampler, sequencer, multi-engine synthesizer, and effects box designed around a compact embedded display and encoder interface.
- [pi-Stomp](https://github.com/TreeFallSound/pi-stomp) - **[Active / Completed platform]** DIY high-definition multi-effects stompbox platform for guitar, bass, and keyboards built on Raspberry Pi, running 600+ `LV2` effects, Neural Amp Models (`NAM`), and synth plugins with physical footswitches, encoders, and web-based pedalboard editing (`AGPL-3.0`, [manual](https://treefallsound.github.io/pistomp-manual/home/)).
- [VCV Rack](https://github.com/VCVRack/Rack) - **[Active / Open-source software]** Cross-platform virtual Eurorack modular synthesizer studio and plugin ecosystem ([official site](https://vcvrack.com/)).
- [zicBox](https://github.com/apiel/zicBox) - **[Active / Completed build]** Open-source DIY groovebox and portable synth engine built on Raspberry Pi/Linux with modular audio engines and touchscreen/encoder UI (`GPL-3.0`).
- [Zynthian](https://github.com/zynthian/zynthian-sys) - **[Active / Completed platform]** Open-source Raspberry Pi hardware synthesizer, sampler, and multi-effects rig with dedicated rotary encoders, MIDI, audio I/O, and system build scripts (`GPL-3.0`).

</details>

<details>
<summary><h3 id="video-synthesizers-and-glitch-bending-decks">Video Synthesizers and Glitch-Bending Decks</h3></summary>

_Portable SBC video samplers, FPGA/analog modular video synths, circuit-bent glitch instruments, and live-coded visual decks._

- [bzzzbz](https://github.com/dvr0/bzzzbz) - **[Completed build / Open software]** Raspberry Pi and OpenGL digital video synthesizer built for live music performance visuals (`GPL-3.0`).
- [CompositeVideoSynth](https://github.com/antodale/CompositeVideoSynth) - **[Active / Completed build]** `ESP32`-based composite-video (`RCA`) synthesizer controlled over serial and `Pure Data` for low-cost analog-TV glitch visuals (`AGPL-3.0`).
- [EYESY OS](https://github.com/critterandguitari/EYESY_OS) - **[Active / Open platform]** Open-source Python/`Pygame` audio-reactive video synthesizer OS by Critter & Guitari for Raspberry Pi Compute Module hardware (see also community Pi port [EYESY_OS_for_RasPi](https://github.com/okyeron/EYESY_OS_for_RasPi)).
- [Glitch Boy](https://github.com/meltdream/Glitch-Boy) - **[Active / Open firmware]** Open-source firmware for the NES and Game Boy circuit-bent video synthesizer and MIDI-playable 8-bit chiptune instrument.
- [Hydra](https://github.com/hydra-synth/hydra) - **[Active / Open-source software]** Live-codable, analog-modular-inspired networked video synthesizer running in Chromium/Linux for portable VJ and capture-card cyberdecks (`AGPL-3.0`).
- [LZX Cadet](https://github.com/lzxindustries/lzxcadet) - **[Completed & open hardware]** Open-hardware DIY through-hole Eurorack analog video synthesizer modules (sync generators, ramps, keyers, and colorizers).
- [LZX Videomancer SDK](https://github.com/lzxindustries/videomancer-sdk) - **[Active / Open SDK]** Open-source `iCE40` FPGA `VHDL` video-synthesis platform powering LZX's hybrid HDMI/analog/composite/`1V`-RGB video instrument (`GPL-3.0`).
- [r_e_c_u_r](https://github.com/cyberboy666/r_e_c_u_r) - **[Completed build / Open platform]** Open DIY Raspberry Pi video sampler and live glitch VJ deck with keypad control, composite/HDMI output, and the [i_n_c_u_r](https://github.com/cyberboy666/i_n_c_u_r) hardware expansion board adding physical knobs, CV, and serial MIDI (`GPL-3.0`).
- [Theia](https://github.com/jayhill90/Theia) - **[Active / Open-source plugin]** Analog-style modular video synthesis plugin pack for `VCV Rack 2` implementing sync, ramps, oscillators, keyers, mixers, and color processors (`GPL-3.0`).
- [Waaave_Pool (VSERPI)](https://github.com/ex-zee-ex/waaaave_pool) - **[Completed build / Open platform]** Andrei Jay's open-source Raspberry Pi real-time video feedback, delay, and glitch synthesizer (part of the `VSERPI` ecosystem) controlled via MIDI knobs and faders.

</details>

<details>
<summary><h3 id="thermal-imaging-and-field-sensor-rigs">Thermal Imaging and Field-Sensor Rigs</h3></summary>

_Handheld thermal cameras, LWIR fusion modules, and sensor imaging kits._

- [DIY-Thermocam](https://github.com/maxritter/diy-thermocam) - **[Active / Completed build]** Open-source radiometric thermal camera built around a `FLIR Lepton 3.5` / `3.1R` and `Teensy 4.1`, featuring no-solder carrier boards, 3D-printable/laser-cut enclosures, firmware, and desktop studio software.
- [FLIR Lepton Library (danjulio)](https://github.com/danjulio/lepton) - **[Completed build library]** Open-source hardware designs, code, and libraries for building handheld `FLIR Lepton 3.5` thermal imaging cameras.
- [LeptonModule (GroupGets)](https://github.com/groupgets/LeptonModule) - **[Active / Reference SDK]** Starter code and `VoSPI`/`SPI` examples for reading video from `FLIR Lepton` LWIR breakout boards on a Raspberry Pi (`BSD-2-Clause`).
- [PiTFusion](https://github.com/ivmech/pitfusion) - **[Completed module]** Compact Raspberry Pi thermal-fusion imaging module combining an `MLX90640` IR sensor array with a standard Raspberry Pi camera (`GPL-3.0`).

</details>

<details>
<summary><h3 id="vr-xr-and-spatial-computing">VR, XR, and Spatial Computing</h3></summary>

_Standalone Linux headsets, open-source VR/XR hardware, tracking systems, and OpenXR runtimes._

- [ALVR](https://github.com/alvr-org/ALVR) - **[Active software]** Open-source SteamVR driver for streaming PC VR games wirelessly or over USB to standalone headsets (`MIT`).
- [Anduril EagleEye](https://www.anduril.com/news/anduril-s-eagleeye-puts-mission-command-and-ai-directly-into-the-warfighter-s-helmet) - **[Working prototype / Military R&D]** Helmet-native tactical HUD and mixed-reality system developed with Meta, Qualcomm, OSI, and Gentex (building on U.S. Army `SBMC`/`IVAS`), pairing optically transparent daytime and wide-FOV digital night-vision HUDs, modular rear/top "wolf ear" sensor pods, 3D world-space blue-force tracking, and `Lattice` mesh sensor/UAV fusion.
- [Breezy Desktop](https://github.com/wheaney/breezy-desktop) - **[Active software]** Open-source Linux virtual multi-monitor `3DoF`/`6DoF` workspace for USB-C XR display glasses (XREAL, VITURE, Rokid, RayNeo) on KDE Plasma 6 and GNOME (`GPL-3.0`).
- [decky-XRGaming](https://github.com/wheaney/decky-XRGaming) - **[Active software]** Decky Loader plugin adding `3DoF`/`6DoF` XR-glasses virtual-screen and head-tracking modes to Steam Deck and SteamOS handhelds (`GPL-3.0`).
- [HadesVR](https://github.com/HadesVR/HadesVR) - **[Completed build / Open hardware]** DIY SteamVR-compatible VR headset and controller ecosystem built for tinkerers (`MIT`).
- [Monado](https://monado.freedesktop.org/) - **[Active runtime]** Open-source, conformant `OpenXR` runtime for Linux and Android powering desktop and standalone XR hardware (pairs with `Envision` and `xrizer`).
- [Relativty](https://github.com/relativty/Relativty) - **[Completed build / Open hardware]** Low-cost open-source DIY VR headset project with SteamVR support (`GPL-3.0`).
- [SlimeVR](https://github.com/SlimeVR/SlimeVR-Server) - **[Active / Open hardware]** Open-source IMU full-body tracking server and DIY tracker hardware ecosystem (`Apache-2.0`).
- [Valve Steam Frame](https://store.steampowered.com/hardware/steamframe) - **[Completed & commercially produced]** Standalone ARM VR headset (`Snapdragon 8 Gen 3`, `16 GB` LPDDR5X, dual `2160×2160` 72–144 Hz LCDs) running `SteamOS` with KDE Plasma desktop mode, a `PCIe Gen 4` + `MIPI-CSI` expansion port, published accessory CAD files, `FEX-Emu` x86-to-ARM64 translation, `Proton`, and `Lepton` Android compatibility.
- [WiVRn](https://github.com/WiVRn/WiVRn) - **[Active runtime]** Open-source Linux `OpenXR` runtime (based on `Monado`) for low-latency streaming to standalone headsets (`GPL-3.0`).
- [XRLinuxDriver](https://github.com/wheaney/XRLinuxDriver) - **[Active driver]** Open-source Linux userspace driver and IMU head-tracking service for USB-C XR display glasses (`GPL-3.0`).

</details>

</details>

<details>
<summary><h2 id="modular-and-open-hardware-laptops">Modular and Open-Hardware Laptops</h2></summary>

_Repairable, modular, and open-source laptops plus commercial handheld PCs whose documented mainboards, swappable modules, or Linux support bridge commercial hardware and DIY cyberdecks._

- [Framework Laptops](https://frame.work/) - Modular, repairable laptops (Framework Laptop 12, 13, and 16) featuring USB-C Expansion Cards, QMK-powered hot-swappable input modules, and standalone-capable x86 mainboards with [official CAD and pinout documentation](https://github.com/FrameworkComputer) popular in custom cyberdeck builds.
- [GPD Handhelds (WIN Mini / WIN Max 3 / Pocket 4 / MicroPC 2)](https://www.gpd.hk/) - Commercial x86 clamshell mini-laptops and handhelds featuring physical keyboards, modular I/O bays, and `USB4`/`OCuLink` eGPU expansion.
- [MNT Research Laptops](https://mntre.com/reform.html) - Fully open-source hardware Linux laptops (MNT Reform, 7-inch MNT Pocket Reform, and MNT Reform Next) built with swappable processor modules, mechanical keyboards, trackballs/trackpads, and publicly released KiCad schematics, firmware, and enclosure CAD files.
- [NovaCustom](https://novacustom.com/) - European custom privacy- and repair-focused laptops shipping with `Dasharo` `coreboot` open-source firmware, configurable storage/RAM, and Qubes OS options.
- [Pinebook Pro (PINE64)](https://www.pine64.org/pinebook-pro/) - Affordable open-source ARM64 Linux/BSD laptop featuring a `RK3399` SoC, magnesium alloy shell, hardware privacy kill-switches, headphone-jack UART console toggle, and optional M.2 NVMe adapter.
- [Star Labs](https://starlabs.systems/) - Serviceable Linux-first laptops (`StarBook`, `StarLite` 2-in-1, `StarFighter`) with published `coreboot` open firmware, `fwupd` updates, and replaceable components.
- [Valve Steam Deck](https://store.steampowered.com/steamdeck?cc=US&l=english) - Custom AMD `Zen 2 + RDNA 2` handheld PC (LCD and 7.4-inch HDR OLED) featuring dual trackpads, gyro, `SteamOS` Game Mode, and a full Linux desktop environment.

</details>

<details>
<summary><h2 id="hardware">Hardware</h2></summary>

_Core components commonly used when designing and assembling a cyberdeck._

<details>
<summary><h3 id="single-board-computers">Single-Board Computers</h3></summary>

_Popular ARM, RISC-V, x86, and MCU compute boards alongside open-source and CM4-compatible carrier/module ecosystems._

- [AnyRadio-CM5](https://github.com/taskx6004/AnyRadio-CM5) - Modular open-source `KiCad` Raspberry Pi `CM5` carrier board with an `M.2` Key-B slot and `USB 3` intended for RF and radio cyberdeck builds.
- [Argo CM5](https://github.com/azlan-works/Argo) - Compact CERN-OHL Raspberry Pi `CM5` carrier board designed for portable builds featuring dual `MIPI DSI`/`CSI`, Micro-HDMI plus `FPC` HDMI breakout, an optional SSD board, `KiCad` files, and a `STEP` heatsink.
- [Banana Pi BPI-CM4](https://docs.banana-pi.org/en/BPI-CM4/BananaPi_BPI-CM4) - Amlogic `A311D` (`4× A73 + 2× A53`, `5 TOPS` NPU) compute module with `4 GB` RAM, `16 GB` eMMC, and `CM4`-compatible B2B connectors (1× HDMI, 1× CSI, 1× DSI).
- [BeagleBoard (BeaglePlay / BeagleY-AI / PocketBeagle 2)](https://www.beagleboard.org/boards) - Open-hardware Linux SBC family including the Pi-form-factor `BeagleY-AI` (TI `AM67A`, `4 TOPS` AI, [docs PDF](https://docs.beagleboard.org/beagley-ai.pdf)) and ultra-compact [`PocketBeagle 2`](https://www.beagleboard.org/boards/pocketbeagle-2).
- [CM5 MINIMA (Rev 2 / Rev 3)](https://github.com/piecol/CM5_MINIMA_REV2) - Ultra-compact (`5.4 × 5.7 cm`) CERN-OHL `KiCad` Raspberry Pi `CM5` carrier board with `USB-C PD`, `M.2` 2230 NVMe, HDMI, `DSI`/`CSI`, Gigabit Ethernet, and `I2C`/`SPI` (see also [Rev 3](https://github.com/piecol/CM5_MINIMA_REV3)).
- [Espressif ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3) - Dual-core Wi-Fi 4 + Bluetooth 5 (LE) SoC with native USB and vector instructions widely used in pocket handhelds, smart wearables, and Flipper-style multi-tools ([ESP-IDF docs](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/get-started/index.html)).
- [Khadas VIM4](https://www.khadas.com/vim4) - Octa-core Amlogic `A311D2` SBC with `8 GB` RAM, `32 GB` eMMC, HDMI-in and HDMI-out, Wi-Fi 6, M.2 slot, and `OOWOW` OS installer.
- [LattePanda 3 Delta / Sigma](https://www.lattepanda.com/lattepanda-3-delta) - Compact x86 SBCs spanning the pocket-sized `3 Delta` (`Intel N5105`, `8 GB`/`64 GB` eMMC, integrated Arduino, `eDP` + HDMI) and [`Sigma`](https://www.lattepanda.com/lattepanda-sigma) (`Core i5-1340P`, `16 GB` LPDDR5, Thunderbolt 4, `2.5G` LAN).
- [LattePanda Mu](https://www.lattepanda.com/lattepanda-mu) - Card-sized (`69.6 × 60 mm`) x86 compute module (`Intel N100` / `N305`, plus `Core Ultra` Mu Ultra variants) exposing PCIe, USB, and display lanes for custom carrier-board cyberdecks.
- [Milk-V Duo](https://milkv.io/duo) - Ultra-compact, low-cost `RISC-V` (`CV1800B`) embedded board capable of running Linux and RTOS.
- [Milk-V Mars](https://milkv.io/mars) - Credit-card-sized `RISC-V` (`StarFive JH7110`) SBC with up to `8 GB` LPDDR4, 4K HDMI, Gigabit Ethernet with PoE, and dual `MIPI-CSI`.
- [Milk-V Mars CM](https://milkv.io/mars-cm) - `RISC-V` (`StarFive JH7110`) compute module in a `CM4`-compatible form factor for open-ISA carrier-board designs.
- [MinCab](https://github.com/merocle/mincab) - Minimal open-source Raspberry Pi `CM4` carrier board sized for compact enclosures and handheld builds.
- [Modu-PI](https://github.com/borpendy/Modu-PI) - Experimental modular Raspberry Pi `CM5` handheld carrier motherboard integrating an onboard BMS, Coulomb counter, `USB-C PD` trigger, and dual 22-pin `DSI` display ports.
- [NVIDIA Jetson Orin Nano Super](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/nano-super-developer-kit/) - Compact GPU-accelerated edge AI developer kit (up to `67 TOPS`) for running local LLMs, vision models, and robotics workloads on rugged portable rigs.
- [Orange Pi CM4 / CM5](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-CM4-1.html) - Compute modules offering `1–8 GB` LPDDR4/4X (`CM4`) and octa-core `Rockchip RK3588S` ([`CM5`](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-CM5.html)) alternatives to Raspberry Pi CMs.
- [Orange Pi Zero 3](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-3.html) - Budget Allwinner `H618` (quad Cortex-A53, `1–4 GB` RAM, 4K Micro-HDMI) SBC popular for compact Pi Zero-sized builds.
- [PINE64 SOQuartz](https://wiki.pine64.org/wiki/SOQuartz) - `Rockchip RK3566` (`2–8 GB` LPDDR4, optional eMMC and Wi-Fi/BT) `CM4`-compatible compute module with open-source `Panfrost` GPU driver support.
- [Radxa CM3 / CM5](https://www.radxa.com/products/cm/cm3/) - Compute modules spanning the well-documented `RK3566` `CM3` and octa-core `RK3588S` [`CM5`](https://www.radxa.com/products/cm/cm5/) (note: `CM5` is not pin-compatible with the `CM3` IO board).
- [Radxa ZERO 3W](https://www.radxa.com/products/zeros/zero3w/) - Pi Zero-sized `Rockchip RK3566` SBC offering higher CPU/RAM headroom than the Zero 2 W with long-term supply committed through at least 2030.
- [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/) - Quad-core `BCM2712` (`Cortex-A76`, 2.4 GHz) SBC with PCIe 2.0 (for NVMe/AI HAT+ expansion) and dual `MIPI DSI`/`CSI` ports, the default workhorse for rugged case and full-size cyberdecks.
- [Raspberry Pi AI HAT+ / AI HAT+ 2](https://www.raspberrypi.com/products/ai-hat/) - Official `PCIe` neural-processing add-on boards (`Hailo-8`/`8L` `13`–`26 TOPS`, plus [`AI HAT+ 2`](https://www.raspberrypi.com/products/ai-hat-plus-2/) with `Hailo-10H` and 8 GB RAM for local generative AI) for Raspberry Pi 5 decks.
- [Raspberry Pi Compute Module 5 (CM5)](https://www.raspberrypi.com/products/compute-module-5/) - Compact system-on-module version of the Raspberry Pi 5 for custom carrier PCBs, ultra-thin handhelds, and modular decks.
- [Raspberry Pi Compute Module Zero (CM0)](https://www.raspberrypi.com/products/compute-module-zero/) - Ultra-compact (`39 × 33 × 2.8 mm`) castellated stamp-hole system-on-module packing the Pi Zero 2 W's `RP3A0` SiP (`512 MB` LPDDR2, optional `8`/`16 GB` eMMC, optional Wi-Fi/BLE via IPEX) plus 4-lane `MIPI-CSI`, `DSI`, and 28 GPIO ([datasheet](https://pip.raspberrypi.com/documents/RP-009251-DS-compute-module-zero-datasheet.pdf)); marketed primarily as a China-only OEM module via [EDATEC](https://edatec.cn/cm0) with limited international hobbyist availability ([hands-on](https://hackaday.com/2026/01/05/hands-on-with-the-raspberry-pi-compute-module-zero/)).
- [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/documentation/computers/zero.html) - Ultra-compact (`65 × 30 mm`), low-power quad-core `RP3A0` (`Cortex-A53`, 1 GHz, 512 MB RAM) SBC with 2.4 GHz Wi-Fi and BLE, popular for pocket terminals, writerdecks, and wearables.

</details>

<details>
<summary><h3 id="displays">Displays</h3></summary>

_Compact TFT, AMOLED, Memory LCD, and e-paper screens commonly integrated into cyberdecks._

- [Adafruit SHARP Memory Display Breakouts](https://www.adafruit.com/product/4694) - Ultra-low-power, daylight-readable monochrome `SPI` reflective LCDs (popular `2.7"` `400×240` and [`1.3"` `168×144`](https://www.adafruit.com/product/3502) sizes) combining e-ink-like battery life with fast refresh rates.
- [Pimoroni HyperPixel 4.0 / 4.0 Square](https://shop.pimoroni.com/en-us/products/hyperpixel-4) - High-speed 4.0-inch 60 Hz DPI TFT displays for Raspberry Pi with optional capacitive multi-touch in both rectangular and [square](https://shop.pimoroni.com/en-us/products/hyperpixel-4-square) form factors.
- [Pimoroni Inky Impression](https://shop.pimoroni.com/en-us/products/inky-impression) - Color `E Ink` (`Spectra 6`) HAT displays for Raspberry Pi available in `4.0"` (`600×400`), `7.3"` (`800×480`), and `13.3"` (`1600×1200`) sizes for always-on, sunlight-readable dashboards and field-guide decks.
- [Raspberry Pi Touch Display 2](https://www.raspberrypi.com/products/touch-display-2/) - Official `MIPI DSI` five-point capacitive multi-touch displays (`5"`, `7"` `720×1280`, and `10"`) with integrated driver PCBs and native Raspberry Pi OS support.
- [Waveshare 4.3" DSI LCD](https://www.waveshare.com/4.3inch-dsi-lcd.htm) - Compact `800×480` IPS capacitive touchscreen driven directly over `MIPI DSI`, leaving the 40-pin `GPIO` header free for keyboards, radios, and sensors.
- [Waveshare 7.9" Ultrawide LCD (HDMI / DSI)](https://www.waveshare.com/7.9inch-hdmi-lcd.htm) - Bar-type `400×1280` IPS capacitive touchscreen with toughened glass popular in clamshell and widescreen palmtop builds (also available in a [DSI version](https://www.waveshare.com/7.9inch-dsi-lcd.htm)).

</details>

<details>
<summary><h3 id="keyboards-and-input">Keyboards and Input</h3></summary>

_Mini thumb keyboards, salvaged laptop keyboard controllers, and input-adapter PCBs._

- [BBQ20KBD (Solder Party)](https://www.solder.party/docs/bbq20kbd/) - Open-hardware BlackBerry Q20 thumb keyboard with integrated optical trackpad in `USB`/`I2C`/`PMOD`/`Qwiic` format ([KiCad/hardware repo](https://github.com/solderparty/bbq20kbd_hw)), widely used in pocket Linux handhelds.
- [crkbd-trackpoint](https://github.com/joh/crkbd-trackpoint) - Open-source build and `QMK` configuration for integrating a ThinkPad TrackPoint directly into a Corne (`crkbd`) split keyboard with automatic mouse-layer switching (`MH_AUTO_MOUSE_BUTTONS`).
- [Framework Input Cover Controller](https://github.com/CRImier/framework_input_controller) - RP2040-based controller board for reusing a Framework Laptop palmrest (keyboard, backlight, touchpad, fingerprint sensor, and power button) over USB-C.
- [GeulPan42TP](https://github.com/li-fo/geulpan42tp) - Open-source 42-key `RP2040` split mechanical keyboard with integrated TrackPoint support.
- [KeyboardWhiz](https://github.com/CRImier/KeyboardWhiz) - Open-source hardware helper and Python tooling for reverse-engineering salvaged laptop keyboard FPC pinouts and key matrices.
- [Pinkpad Keyboard Controller](https://github.com/az4521/Pinkpad_Keyboard_Controller) - Teensy LC-based USB controller schematics, firmware, and BOM created for the [PinkPad](https://crafty.moe/pinkpad.htm) (derived from [HDR's T61 controller](https://github.com/HDR/USB_Laptop_Keyboard_Controller) without a reset-generator IC, with a [ready-to-order OSH Park PCB](https://oshpark.com/shared_projects/3l395XbG)) to adapt ThinkPad X61/T61 40-pin FPC keyboards and TrackPoints.
- [Pinkpad ThinkPad T61/X61 Keyboard Controller PCB (OSH Park)](https://oshpark.com/shared_projects/3l395XbG) - Shared 2-layer OSH Park board (`teensy t61` by `az4521`, 17.9 × 35.7 mm) for ordering unpopulated PCBs of the [Pinkpad Keyboard Controller](https://github.com/az4521/Pinkpad_Keyboard_Controller).
- [TPS42](https://github.com/crehmann/TPS42) - Low-profile 36–42 key Choc-spaced ergonomic split keyboard with an integrated TrackPoint reset circuit, bottom-mounted pointing stick, and optional `Sharp Memory LCD` or OLED display.
- [USB Laptop Keyboard Controller (ThinkPad T61)](https://github.com/HDR/USB_Laptop_Keyboard_Controller) - Compact Teensy LC adapter board and BOM by HDR (miniaturized from `thedalles77`'s design with a `TLV810` reset generator and `BSS138` level shifters) for converting 40-pin FPC ThinkPad T61/X61 keyboards and TrackPoints to USB.

</details>

<details>
<summary><h3 id="power-and-batteries">Power and Batteries</h3></summary>

_UPS HATs, USB-C PD trigger breakouts, LiPo/18650 chargers, and V-Mount camera batteries._

- [Adafruit HUSB238 USB-C PD Trigger Breakout](https://learn.adafruit.com/adafruit-husb238-usb-type-c-power-delivery-breakout?view=all) - Configurable `USB-C Power Delivery` sink breakout (`5`–`20 V`, up to `5 A` / `100 W`) controlled via solder jumpers, DIP switch, or `I2C` for powering high-draw cyberdecks and displays.
- [Adafruit PowerBoost 1000C](https://www.adafruit.com/product/2465) - Classic load-sharing `3.7 V` LiPo/Li-ion charger and `5.2 V` (`1 A+`) boost converter widely used in Raspberry Pi Zero and microcontroller handheld builds.
- [Core SWX XCell 99 V-Mount Battery](https://coreswx.com/collections/all-products) - Micro-sized `99 Wh` quick-release V-Mount cinema battery featuring native `USB-C PD` output alongside `8 V`/`12 V` barrel taps for rugged field decks.
- [Geekworm X1200 / X1202 UPS HATs](https://geekworm.com/products/x1200) - Bottom-mounting Raspberry Pi 5 `5.1 V / 5 A` UPS shields supporting 2-cell (`X1200`) or 4-cell ([`X1202`](https://geekworm.com/products/x1202)) `18650` packs with power-loss detection and software-controlled shutdown.
- [PiSugar (2 / 3 / Plus)](https://www.pisugar.com/) - Compact snap-on battery and UPS modules tailored for Raspberry Pi Zero/Zero 2 W and full-size Pi boards with `I2C` power management and printable cases ([GitHub](https://github.com/PiSugar/PiSugar)).
- [SmallRig Mini V-Mount Batteries (VB50 / VB99 / VB155)](https://www.smallrig.com/VB155-Mini-V-Mount-Battery-3851O.html) - Compact `50`–`155 Wh` quick-release V-Mount camera batteries featuring bidirectional `USB-C PD` (`65`–`100 W`, PD/QC/PPS), `D-Tap`, barrel outputs, and OLED status screens for clean cable-minimal deck power.
- [SparkFun Power Delivery Board (STUSB4500)](https://www.sparkfun.com/sparkfun-power-delivery-board-usb-c-qwiic.html) - Programmable `USB-C PD` sink controller (`I2C`/`Qwiic`) that stores negotiated voltage/current profiles in onboard non-volatile memory for standalone power input.
- [Waveshare UPS HAT (E)](https://www.waveshare.com/ups-hat-e.htm) - High-power pogo-pin Raspberry Pi UPS HAT holding four `21700` cells with `PD 3.0` bidirectional fast charging (up to 40 W), `5 V / 6 A` output, and `I2C` fuel-gauge monitoring (see also [standard `18650` UPS HAT](https://www.waveshare.com/ups-hat.htm)).

</details>

<details>
<summary><h3 id="radio-and-connectivity">Radio and Connectivity</h3></summary>

_Software-defined radio receivers/transceivers, Wi-Fi adapters, and LoRa/Meshtastic hardware._

- [Airspy (airspyone_host)](https://github.com/airspy/airspyone_host) - Usermode driver and tools for Airspy 12-bit SDR receivers (`24 MHz`–`1.8 GHz`), offering higher dynamic range than 8-bit dongles for weak-signal monitoring.
- [ALFA Network AWUS036ACH](https://www.alfa.com.tw/products/awus036ach) - Dual-band `AC1200` USB 3.0 Wi-Fi adapter with dual detachable `RP-SMA` antennas, a staple for wireless auditing and long-range cyberdeck rigs.
- [HackRF One / HackRF Pro](https://greatscottgadgets.com/hackrf/) - Open-source wideband half-duplex SDR transceiver (`1 MHz–6 GHz`, up to `20 Msps`) from Great Scott Gadgets widely used for RF research, replay, and field analysis ([GitHub](https://github.com/greatscottgadgets/hackrf)).
- [Heltec WiFi LoRa 32 (V3 / V4)](https://heltec.org/project/wifi-lora-32-v3) - Compact `ESP32-S3` + `SX1262` `LoRa` development board with integrated 0.96-inch OLED and battery charging circuitry, a staple for DIY `Meshtastic` nodes (see also [V4](https://heltec.org/project/wifi-lora-32-v4)).
- [LILYGO T-Beam](https://lilygo.cc/en-us/products/t-beam) - All-in-one `ESP32` `LoRa` + GPS dev board with `18650` battery holder popular for portable `Meshtastic` mesh nodes and off-grid tracking.
- [LILYGO T-Deck / T-Deck Plus](https://lilygo.cc/en-us/products/t-deck-plus-1) - Pocket-sized `ESP32-S3` `LoRa` communicator combining a 2.8-inch IPS LCD, thumb keyboard, trackball, and GPS (`Plus` variant) for standalone `Meshtastic` messaging.
- [LimeSDR Mini v2](https://github.com/myriadrf/LimeSDR-Mini-v2) - Open-hardware full-duplex FPGA-based SDR transceiver (`10 MHz–3.5 GHz`) in a compact USB 3.0 stick form factor.
- [Nooelec NESDR SMArt v5](https://www.nooelec.com/store/nesdr-smart-sdr.html) - Compact `100 kHz–1.75 GHz` `RTL2832U` + `R820T2` SDR receiver in an aluminum housing with `SMA` input, shaped to avoid blocking adjacent USB ports on SBCs.
- [RAKwireless WisMesh (WisBlock)](https://store.rakwireless.com/products/wismesh-tap) - Modular `nRF52840`/`SX1262` `LoRa` and `Meshtastic` ecosystem spanning pocket touchscreen clients (`WisMesh TAP`) and `CM4`-powered field survey units (`WisMesh Pad`).
- [RTL-SDR Blog V4 / V4L](https://www.rtl-sdr.com/v4/) - Popular `RTL2832U` + `R828D` software-defined radio dongle featuring a `1 PPM TCXO`, `SMA` connector, and built-in HF upconverter/filtering (`V4` is end-of-line and succeeded by the `V4L` Lite model).

</details>

<details>
<summary><h3 id="panel-mount-connectors-and-bulkheads">Panel-Mount Connectors and Bulkheads</h3></summary>

_Rugged circular, RF, Ethernet, and high-current DC bulkhead connector families for enclosures._

- [Anderson Powerpole (PP15 / PP30 / PP45)](https://www.andersonpower.com/product-application/wire-to-board/page/25/?query_view=grid) - Modular, genderless, dovetail-stackable DC power connectors favored for amateur radio, off-grid solar/battery packs, and flush panel-mount power distribution blocks.
- [DEUTSCH DT Series (TE Connectivity)](https://www.te.com/en/products/connectors/automotive-connectors/intersection/deutsch-dt-series-connectors.html) - Environmentally sealed (`IP68`) automotive/industrial thermoplastic connectors (`2`–`12` pin, `13 A`/contact) with optional flange mounting for harsh-environment power and signal harnesses.
- [GX Aviation Connectors (GX12 / GX16 / GX20)](https://renhotec-industrial.com/gx-aviation-connector-guide.html) - Threaded circular metal bulkhead connectors sized by cutout diameter (`12 mm`, `16 mm`, `20 mm`, `2`–`10` pins) popular for detachable power leads, custom cables, and retro-industrial cyberdeck I/O panels.
- [M12 / M8 Industrial Circular Connectors](https://www.te.com/en/products/connectors/circular-connectors/standard-circular-connectors/intersection/m12-rail.html) - Standardized metric threaded (`IP67`/`IP68`) circular connectors with keyed codings (`A` for power/sensors, `D`/`X` for Ethernet) widely used for vibration-resistant external sensors and field networking.
- [Neutrik D-Series (XLR / etherCON / powerCON)](https://www.neutrik.com/en/neutrik/products/xlr-connectors/xlr-chassis-connectors/d-series) - Standardized `24 mm` D-size flange cutout chassis family spanning locking audio (`XLR`), ruggedized RJ45 ([`etherCON`](https://www.neutrik.com/en/products/data/ethercon)), locking AC ([`powerCON`](https://www.neutrik.com/en/products/audio/powercon)), and third-party USB/HDMI feedthroughs for Pelican/Apache case panels.
- [SMA / RP-SMA Bulkhead Connectors](https://www.amphenolrf.com/products/rf-connectors/sma-connectors) - Threaded `50 Ω` coaxial RF bulkhead jacks (and [`RP-SMA`](https://www.amphenolrf.com/products/rf-connectors/rp-sma-connectors) Wi-Fi variants), commonly paired with `U.FL`/`IPEX` internal pigtails to bring SDR, LoRa, GPS, and Wi-Fi antennas through an enclosure wall (`IP67`/`IP68` sealed versions available).
- [WEIPU SP13 / SP21 IP68 Circular Connectors](https://www.weipuconnector.com/products/sp13/) - Compact waterproof (`IP68`) threaded plastic circular connectors (`13 mm` cutout for `SP13`, `21 mm` cutout for [`SP21`](https://www.weipuconnector.com/products/sp21-ip68/)) widely used on weatherproof hard-case cyberdecks for sealed DC power and multi-pin signal pass-throughs.
- [XT60 / XT90 Panel-Mount Connectors](https://www.sparkfun.com/xt60-connectors-male-female-pair.html?___store=default) - Polarized, high-current gold-plated bullet power connectors (flanged panel-mount variants like `XT60E-F`/`XT60EW-M` and `D-type` adapters) used for hot-swappable battery modules, solar inputs, and high-draw DC rails.

</details>

<details>
<summary><h3 id="camera-sensors-and-open-source-optical-modules">Camera Sensors and Open-Source Optical Modules</h3></summary>

_Official Raspberry Pi camera modules and open-hardware MIPI-CSI cinema sensor boards._

- [FourThirdsEye](https://github.com/will127534/FourThirdsEye) - Open-source Raspberry Pi 5 Micro Four Thirds camera module based on the Sony `IMX294` sensor (`MIT`).
- [OneInchEye](https://github.com/will127534/OneInchEye) - Open-source 1-inch `IMX283` 20 MP CMOS camera board for Raspberry Pi 5 and Compute Module 4 (`4-lane MIPI-CSI`) with integrated `TMP117` temperature sensor and `ICM-42688-P` 6-axis IMU (`MIT`).
- [Raspberry Pi AI Camera](https://www.raspberrypi.com/products/ai-camera/) - Official 12.3 MP Sony `IMX500` camera module with an onboard neural-network accelerator for low-latency edge vision pipelines.
- [Raspberry Pi Camera Module 3](https://www.raspberrypi.com/products/camera-module-3/) - Compact 12 MP Sony `IMX708` autofocus camera module with HDR mode, available in standard, wide-angle, and `NoIR` variants.
- [Raspberry Pi Global Shutter Camera](https://www.raspberrypi.com/products/raspberry-pi-global-shutter-camera/) - 1.6 MP Sony `IMX296` global-shutter `CS`-mount camera module designed to eliminate rolling-shutter distortion in fast motion and machine vision.
- [Raspberry Pi High Quality Camera](https://www.raspberrypi.com/products/raspberry-pi-high-quality-camera/) - 12.3 MP Sony `IMX477` back-illuminated sensor module with interchangeable `C`/`CS` or `M12` lens mounts, widely used in `CinePI` and DIY cinema rigs.
- [ShutterEye](https://github.com/will127534/ShutterEye) - Open-source 1-inch `SC910GS` 4K@30fps global-shutter camera board designed for Raspberry Pi (`MIT`).
- [StarlightEye](https://github.com/will127534/StarlightEye) - Open-source 4K `IMX585` STARVIS 2 low-light camera board for Raspberry Pi 5 and Compute Module 4 with an I2C-controlled IR filter switch, `TMP117` temperature sensor, and frame-synced `ICM-42688-P` IMU (`MIT`).

</details>

<details>
<summary><h3 id="cooling-rigging-and-mounting-hardware">Cooling, Rigging, and Mounting Hardware</h3></summary>

_Low-profile coolers, quiet 5 V PWM fans, heat-set threaded inserts, and NATO rigging rails._

- [52Pi ICE Tower Cooler](https://52pi.com/products/52pi-low-profile-ice-tower-cooling-fan-for-raspberry-pi-black) - Low-profile single-stack heat-pipe tower cooler with 5 V fan widely used to keep enclosed Raspberry Pi 4 and 5 cyberdecks from throttling.
- [CNC Kitchen Heat-Set Threaded Inserts](https://cnckitchen.store/products/heat-set-insert-1-4-20x12-7-camera-thread-20-pieces) - Lead- and cadmium-free brass heat-set inserts for 3D-printed enclosures across metric (`M2`–`M5`) and `1/4"-20` camera-mount threads.
- [Noctua NF-A4x10 5V PWM](https://www.noctua.at/en/products/nf-a4x10-5v-pwm) - Quiet `40 × 10 mm` 5 V PWM cooling fan with OmniJoin adaptor, popular for silent SBC enclosures and cinema camera rigs.
- [Raspberry Pi Active Cooler](https://www.raspberrypi.com/products/active-cooler/) - Official clip-on anodized aluminum heatsink and temperature-controlled blower fan designed for compact Raspberry Pi 5 builds.
- [ruthex Threaded Inserts](https://www.ruthex.de/en/collections/gewindeeinsatze) - Metric (`M2`–`M8`) and imperial brass heat-set threaded bushings commonly specified in Voron-style and rugged 3D-printed cyberdeck frames.
- [SmallRig NATO Safety Rails](https://www.smallrig.com/smallrig-low-profile-nato-rail-50mm-bun2468.html) - Low-profile CNC aluminum quick-release NATO rails (`1/4"-20` mounting with spring-loaded safety pins) for modular handles, monitors, batteries, and accessory clamps on camera rigs and field decks.

</details>

</details>

<details>
<summary><h2 id="enclosures-and-fabrication">Enclosures and Fabrication</h2></summary>

_Off-the-shelf cases, 3D-printable frames, mounting hardware, and CAD templates._

- [Apache Weatherproof Protective Cases (Harbor Freight)](https://www.harborfreight.com/search?q=apache%20case) - Budget-friendly Pelican-style `IP65` polypropylene hard cases from Harbor Freight featuring pick-and-pull foam and pressure purge valves; popular cyberdeck sizes include the [1800](https://www.harborfreight.com/1800-weatherproof-protective-case-small-black-64550.html) (small), [2800](https://www.harborfreight.com/2800-weatherproof-protective-case-medium-black-64551.html) (medium, ~Pelican 1400 size), [3800](https://www.harborfreight.com/3800-weatherproof-protective-case-large-black-63927.html) (large, ~Pelican 1450 size), [4800](https://www.harborfreight.com/4800-weatherproof-protective-case-x-large-black-64250.html) (XL), and [5800](https://www.harborfreight.com/5800-weatherproof-protective-rolling-carry-on-case-x-large-64819.html) (rolling carry-on).
- [B&W Outdoor Cases](https://www.b-w-international.com/en/) - German-engineered waterproof, dustproof polypropylene hard cases (`Type 500`, `1000`, `2000`, `3000`, `4000`, and up) widely available in Europe with optional mounting frames, lid pockets, and backpack straps.
- [Condition 1 Hard Cases](https://condition1.com/collections/all-hard-cases) - USA-made `IP67` waterproof, crushproof polypropylene cases with automatic pressure valves and customizable foam (such as the compact `#312` and medium `#179`/`#288` models).
- [Hammond Manufacturing Enclosures](https://www.hammfg.com/) - Industry-standard extruded aluminum (`1455` series), die-cast aluminum (`1590` series), and ABS/polycarbonate (`1591` series) electronics enclosures with published dimensional drawings and CAD models for compact desktop or handheld decks.
- [Monoprice Pure Outdoor Weatherproof Cases](https://www.monoprice.com/pages/weatherproof) - Affordable `IP67`-rated Pelican-style hard cases with pressure-release valves and customizable cubed foam across compact box through wheeled carry-on sizes.
- [NANUK Hard Cases](https://nanuk.com/) - North American-made `NK-7` resin waterproof cases featuring `PowerClaw` latches, automatic pressure-release valves, and optional panel-mount kits; compact models like the [NANUK 910](https://nanuk.com/products/nanuk-910) (`13.2 × 9.2 × 4.1 in` interior) are popular for SDR and Raspberry Pi decks.
- [Pelican Cases (Protector, Micro, and Vault)](https://www.pelican.com/us/en/products/cases) - Benchmark watertight, crushproof hard cases used in rugged cyberdeck builds, spanning [Protector](https://www.pelican.com/us/en/discover/protector-case) sizes (`1150`, `1170`, `1200`, `1300`, `1400`, `1450`, `1490`, `1510`), pocket-sized `Micro` cases (`1040`–`1060`), and lower-cost [Vault](https://www.pelican.com/us/en/products/cases/vault-cases) cases (`V100`, `V200`, `V300`).
- [Plano All Weather Cases](https://www.planooutdoors.com/collections/all-weather) - Thick-walled, `Dri-Loc` gasket-sealed protective equipment and utility cases offering an accessible mid-budget alternative for larger ruggedized cyberdeck rigs.
- [Seahorse Cases](https://seahorse.net/) - USA-made watertight, crushproof polypropylene equipment cases (including the [SE300](https://seahorse.net/products/seahorse-300-edc-every-day-carry-protective-case), [SE520](https://seahorse.net/products/520-protective-case), and [SE720](https://seahorse.net/products/720-protective-cases)) with O-ring seals, automatic pressure equalization, and lifetime warranty.
- [SKB iSeries Cases](https://www.skbcases.com/collections/iseries) - Injection-molded `MIL-STD 810H` submersible waterproof hard cases with `Trigger Latch` closures, molded-in hinges, and ambient pressure valves in dozens of electronics-friendly sizes (such as `3i-1209-4`, `3i-1309-6`, and `3i-1914-8`).

</details>

<details>
<summary><h2 id="software-and-operating-systems">Software and Operating Systems</h2></summary>

_Linux distributions, security platforms, and retro-gaming images commonly deployed on cyberdecks. See also [Portable Kits, Boot Firmware, and Lightweight OSes](#portable-kits-boot-firmware-and-lightweight-oses) (`Armbian`, `DietPi`, `postmarketOS`) and [Minimalist Desktops, TUIs, and Offline Field Apps](#minimalist-desktops-tuis-and-offline-field-apps)._

- [Alpine Linux](https://www.alpinelinux.org/) - Minimal security-oriented `musl`/`BusyBox` Linux distribution favored for low-RAM SBCs, containers, and ultra-lightweight field decks.
- [Batocera.linux](https://batocera.org/themes) - Self-contained retro-gaming Linux distribution supporting Raspberry Pi, x86, and ARM handhelds with EmulationStation themes, power-button scripts, and zero-config controller mapping.
- [Bazzite](https://github.com/ublue-os/bazzite) - Immutable Fedora-based Linux OS bringing `SteamOS`-style Game Mode, quick sleep/resume, and Handheld Daemon support to non-Valve handheld PCs (`GPD`, `ROG Ally`, `Legion Go`) and custom x86 cyberdecks (`Apache-2.0`).
- [DragonOS](https://sourceforge.net/projects/dragonos-focal/) - Out-of-the-box software-defined radio Linux distribution (x86_64 and `Pi64` ARM64 builds) preloaded with decoders and drivers for `HackRF`, `RTL-SDR`, `Airspy`, `LimeSDR`, and `BladeRF`.
- [Kali Linux](https://www.kali.org/) - Debian-based penetration-testing and wireless-auditing distribution with official ARM images for Raspberry Pi, Pinebook Pro, and compact field decks ([downloads](https://www.kali.org/get-kali/)).
- [NixOS](https://nixos.org/) - Declarative, reproducible Linux distribution ideal for version-controlling cyberdeck configurations and rebuilding identical systems across SD cards or NVMe drives.
- [ParrotOS](https://parrotsec.org/) - Security- and privacy-focused Debian distribution offering lightweight `Core` and Raspberry Pi images alongside hundreds of pentesting and development tools ([Raspberry Pi images](https://parrotsec.org/download/?edition=raspberry)).
- [Qubes OS](https://www.qubes-os.org/) - Security-oriented desktop operating system isolating workloads into separate virtual machines (`Xen` hypervisor) for high-assurance x86 laptops and modular decks.
- [Raspberry Pi OS](https://www.raspberrypi.com/software/) - Official Debian-based operating system for Raspberry Pi SBCs with full `libcamera`, `GPIO`, and display-driver support.
- [RetroPie](https://retropie.org.uk/) - Flexible retro-gaming environment layered on top of Raspberry Pi OS, enabling dual-purpose cyberdecks that switch between Linux terminals and EmulationStation/RetroArch.
- [Tails](https://tails.net/) - Amnesic live operating system booted from USB that routes network traffic through Tor and leaves no trace on the host machine unless persistent storage is enabled.

</details>

<details>
<summary><h2 id="design-and-manufacturing-projects">Design and Manufacturing Projects</h2></summary>

_Hardware and software projects used to draw, model, route PCBs, and fabricate custom cyberdeck parts, organized by purpose._

<details>
<summary><h3 id="2d-drawing-graphics-and-panel-design">2D Drawing, Graphics, and Panel Design</h3></summary>

_Open-source 2D vector, raster, and DXF drafting tools for faceplates, decals, and silkscreens._

- [GIMP](https://www.gimp.org/) - Open-source raster image editor used for preparing custom decals, backlit legends, splash screens, and PCB/panel artwork.
- [Inkscape](https://inkscape.org/) - Open-source vector graphics editor widely used for laying out laser-cut `SVG` faceplates, front-panel cutouts, keycap legends, and custom `KiCad` silkscreens.
- [Krita](https://krita.org/) - Open-source digital painting and illustration studio useful for concept sketches, enclosure graphics, texture maps, and UI assets.
- [LibreCAD](https://librecad.org/) - Lightweight open-source 2D `DXF` CAD application for drafting flat laser-cut, waterjet, or CNC-routed mounting plates and bezels.

</details>

<details>
<summary><h3 id="3d-cad-parametric-modeling-and-3d-scanning">3D CAD, Parametric Modeling, and 3D Scanning</h3></summary>

_Parametric CAD modelers, code-CAD libraries, mesh editors, and 3D photogrammetry tools._

- [Blender](https://www.blender.org/) - Open-source 3D mesh modeling, sculpting, and rendering suite used for ergonomic shell surfacing, photogrammetry mesh cleanup, and build visualizations.
- [build123d](https://github.com/gumyr/build123d) - Modern Python `OpenCascade` code-CAD library for scripting parametric `STEP`/`STL` enclosures, mounting brackets, and custom keycaps.
- [CadQuery](https://github.com/CadQuery/cadquery) - Parametric Python CAD scripting framework built on `OpenCascade` for generating reproducible, version-controlled `STEP` mechanical parts.
- [FreeCAD](https://www.freecad.org/) - Full-featured open-source parametric 3D CAD modeler with sketcher constraints, multi-part assembly workbenches, `KiCadStepUp` PCB integration, and built-in CAM toolpathing.
- [Meshroom](https://alicevision.org/#meshroom) - Open-source `AliceVision` 3D photogrammetry reconstruction pipeline for turning multi-angle photos of donor boards and shells into 3D reference meshes.
- [OpenSCAD](https://openscad.org/) - Script-only constructive solid geometry (`CSG`) 3D CAD compiler popular for customizable 3D-printed project boxes, bezel generators, and `Gridfinity` modules.
- [OpenScan](https://github.com/OpenScan-org) - Open-source modular desktop 3D photogrammetry scanner hardware and firmware ecosystem for digitizing small electronic components, keycaps, and housings ([documentation](https://openscan-org.github.io/OpenScan-Doc/)).

</details>

<details>
<summary><h3 id="electronics-design-schematics-and-pcb-eda">Electronics Design, Schematics, and PCB EDA</h3></summary>

_Schematic capture, PCB layout, interactive BOM generation, and bus logic-analysis tools._

- [FlatCAM](https://flatcam.org/) - Open-source 2D PCB CAM processor that converts `Gerber` traces and `Excellon` drill files into `G-code` for isolation milling prototype boards on desktop CNC routers.
- [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom) - Open-source EDA plugin (`KiCad`, EasyEDA, Eagle) that generates standalone interactive HTML bill-of-materials and component-placement views for hand-soldering PCBs.
- [KiCad](https://www.kicad.org/) - Cross-platform open-source electronics design automation (`EDA`) suite for schematic capture, multi-layer PCB layout, SPICE simulation, and 3D `STEP` board export.
- [LibrePCB](https://librepcb.org/) - Open-source schematic and PCB design tool featuring an intuitive library management model and human-readable version-control-friendly project files.
- [sigrok / PulseView](https://sigrok.org/) - Open-source signal analysis suite and GUI supporting inexpensive logic analyzers, oscilloscopes, and multimeters for decoding `I2C`, `SPI`, `UART`, `USB`, and `PS/2` buses.

</details>

<details>
<summary><h3 id="additive-manufacturing">Additive Manufacturing</h3></summary>

_3D-printer firmwares, slicers, open printer platforms, and modular storage standards._

- [Gridfinity](https://gridfinity.xyz/) - Zack Freedman's open-source modular 42 mm 3D-printed storage grid specification widely adapted for ruggedized Pelican-case inserts, field toolkits, and modular deck bays.
- [HueForge](https://shop.thehueforge.com/) - Filament-painting 3D-printing tool that predicts layer light transmission (`TD`) to produce multi-color textured faceplates, badges, and backlit panels using simple layer swaps.
- [Klipper](https://www.klipper3d.org/) - High-speed 3D-printer firmware offloading kinematics, input-shaping resonance compensation, and pressure advance to a Linux SBC paired with one or more MCUs.
- [Marlin](https://marlinfw.org/) - Widely deployed open-source 3D-printer and light-CNC motion firmware supporting dozens of 8-bit and 32-bit controller boards.
- [OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer) - Open-source G-code slicer (`PrusaSlicer`/`Bambu Studio` lineage) featuring built-in calibration suites, tree/organic supports, and multi-plate enclosure project management.
- [PrusaSlicer](https://github.com/prusa3d/PrusaSlicer) - Open-source `FDM` and `SLA`/`MSLA` 3D-printing slicer offering paint-on supports, modifier meshes, variable layer heights, and `STEP` file import.
- [Voron Design](https://vorondesign.com/) - Community of open-source, high-speed enclosed `CoreXY` 3D printers (`Voron 0`, `Trident`, `2.4`) engineered to print warp-prone structural engineering polymers (`ABS`, `ASA`, `PC`, nylon) for durable chassis.

</details>

<details>
<summary><h3 id="subtractive-manufacturing">Subtractive Manufacturing</h3></summary>

_Open-source CNC/laser motion controllers and DIY desktop/sheet-routing machine platforms._

- [FluidNC](https://github.com/bdring/FluidNC) - Open-source `ESP32` CNC, laser, and plasma motion-control firmware featuring plain-text `YAML` pin configuration and a built-in Wi-Fi web UI ([wiki](http://wiki.fluidnc.com/)).
- [grblHAL](https://github.com/grblHAL) - Modular 32-bit hardware-abstracted port of `Grbl` supporting `RP2040`, `STM32`, `ESP32`, and `Teensy` controllers for precision desktop CNC mills, routers, and lasers.
- [LaserGRBL](https://lasergrbl.com/) - Lightweight tool for streaming raster engraving and vector-cutting `G-code` jobs to `Grbl`-based diode and CO2 laser cutters.
- [LowRider CNC](https://docs.v1e.com/lowrider/) - Open-hardware large-format CNC sheet router by V1 Engineering built from 3D-printed structural joints and conduit/steel rails for cutting full wood, acrylic, and composite panels.
- [Maslow CNC](https://github.com/MaslowCNC) - Open-source belt/cable-driven large-format CNC router powered by `FluidNC` for cutting full-sheet workshop cabinetry and large structural panels in minimal floor space ([docs](https://documentation.maslowcnc.com/)).
- [MPCNC (Mostly Printed CNC)](https://docs.v1e.com/mpcnc/intro/) - V1 Engineering's open-hardware desktop CNC platform using 3D-printed parts, steel tubing, and off-the-shelf steppers for milling custom cyberdeck faceplates, acrylic bezels, wood, and aluminum.
- [PrintNC](https://wiki.printnc.info/) - Open-source high-rigidity DIY CNC mill combining rectangular steel-tube framing, linear rails, ballscrews, and 3D-printed assembly jigs capable of machining aluminum cyberdeck enclosures ([GitHub](https://github.com/threedesigns/printNC)).

</details>

</details>

<details>
<summary><h2 id="firmware-field-hardware-and-on-deck-software-projects">Firmware, Field Hardware, and On-Deck Software Projects</h2></summary>

_Open-source hardware kits, peripheral and boot firmwares, lightweight operating systems, and offline-capable software stacks run on cyberdecks, organized by purpose._

<details>
<summary><h3 id="input-pointing-and-controller-projects">Input, Pointing, and Controller Projects</h3></summary>

_Open-source keyboard, gamepad, and pointing-device firmwares and 3D-printable input hardware._

- [GP2040-CE](https://gp2040-ce.info/) - Low-latency open-source gamepad and arcade-stick firmware for `RP2040` microcontrollers featuring a built-in USB web configurator, analog/encoder inputs, and OLED status display support ([GitHub](https://github.com/OpenStickCommunity/GP2040-CE)).
- [kb_zmk_ps2_mouse_trackpoint_driver](https://github.com/infused-kim/kb_zmk_ps2_mouse_trackpoint_driver) - Active `ZMK` driver module adding wired or wireless `PS/2` mouse, touchpad, and TrackPoint support to custom split and portable keyboards.
- [KMK Firmware](https://github.com/KMKfw/kmk_firmware) - `CircuitPython`-based mechanical keyboard and input firmware enabling live `code.py` keymap edits over USB mass storage alongside split-matrix, encoder, and pointing-device modules.
- [Ploopy](https://ploopy.co/) - Open-source, 3D-printable `QMK`-powered trackballs, trackpads, knobs, and mice with publicly released `STEP` CAD files, `KiCad` schematics, and firmware ([GitHub](https://github.com/ploopyco)).
- [QMK Firmware](https://qmk.fm/) - Industry-standard open-source C keyboard and HID firmware for `AVR`, `ARM`, and `RP2040` controllers with native support for integrated trackballs, `I2C`/`SPI` touchpads, `PS/2` TrackPoints, and small OLED/TFT screens.
- [ZMK Firmware](https://zmk.dev/) - Power-optimized wireless-first open-source keyboard and pointing firmware built on `Zephyr RTOS` for Bluetooth LE and USB split/portable input builds.

</details>

<details>
<summary><h3 id="rf-mesh-and-field-hardware-projects">RF, Mesh, and Field Hardware Projects</h3></summary>

_Portable RF, mesh networking, bus-debugging, and Flipper-style multi-tool hardware and firmwares._

- [Bruce](https://github.com/BruceDevices/firmware) - **[Active firmware]** Open-source `ESP32` multi-tool firmware turning handheld boards like M5Stack Cardputer/Stick and LilyGO devices into Flipper-style RF/wireless toolkits (`AGPL-3.0`).
- [Bus Pirate 5 / 5XL / 6](https://github.com/DangerousPrototypes/BusPirate5-firmware) - **[Completed & commercially produced]** Open-source `RP2040`/`RP2350` multi-protocol hardware debugging and hacking tool with buffered, voltage-selectable I/O pins and modular add-on planks (`MIT`; pairs with `buspirate-mcp`).
- [CapibaraZero](https://github.com/CapibaraZero/fw) - **[Archived firmware]** Open-source `ESP32-S3` Flipper Zero alternative covering Wi-Fi, BLE, BadUSB, Sub-GHz, NFC, and IR (`GPL-3.0`).
- [ESP32-Bit-Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) - **[Active firmware]** Multi-protocol hardware hacking toolkit for `ESP32` with a web-based CLI (`MIT`).
- [ESP32-DIV](https://github.com/cifertech/ESP32-DIV) - **[Completed build / V2 hardware]** Multi-purpose `ESP32`/`ESP32-S3` wireless offensive and defensive toolkit featuring a touchscreen UI and plug-on RF shield (`MIT`).
- [ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder) - **[Active firmware / Hardware ecosystem]** Widely used Wi-Fi and Bluetooth offensive/defensive auditing suite for `ESP32` devices.
- [Evil-M5Project](https://github.com/7h30th3r0n3/Evil-M5project) - **[Active firmware]** Modular open-source offensive and defensive security firmware for `M5Stack` and `ESP32` boards (`Cardputer`, `Core2`/`S3`, `StickC`, `T-Deck`, and more; `MIT`).
- [Glasgow Interface Explorer](https://github.com/GlasgowEmbedded/glasgow) - **[Completed & commercially produced]** FPGA-based (`iCE40`) modular digital-interface multi-tool with reconfigurable applets and dual 8-pin voltage-shifted ports (`0BSD`).
- [HackBat](https://www.hackster.io/pablotrujillojuan/hackbat-1dfdbc) - **[Completed build / Open hardware]** Affordable DIY Flipper Zero alternative powered by a Raspberry Pi `RP2040` microcontroller paired with an `ESP8266` Wi-Fi module and RF hardware.
- [HackRF One](https://greatscottgadgets.com/hackrf/one/) - **[Completed & commercially produced]** Great Scott Gadgets' open-source 1 MHz to 6 GHz half-duplex software-defined radio (`SDR`) transceiver peripheral ([GitHub](https://github.com/greatscottgadgets/hackrf)).
- [HIZMOS](https://github.com/Hiktron/Hizmos) - **[Working prototype / Active WIP]** Open-source `ESP32-S3` Flipper Zero alternative designed for pentesting, RF hacking, cybersecurity, and STEM education (`MIT`).
- [HydraBus](https://github.com/hydrabus/hydrafw) - **[Completed & commercially produced]** Open-source modular `STM32` hardware multi-tool designed around plug-on shields (NFC/RFID, Sub-GHz, CAN, debug/flash) for bus analysis and pentesting (`Apache-2.0`).
- [KIISU V4](https://github.com/kiisu-io/kiisu4) - **[Completed hardware / Docs]** Credit-card-sized Flipper Zero-compatible development board with published user manual, schematics, and 3D-printable STL files (`CERN-OHL-S-2.0`).
- [LILYGO T-Embed CC1101](https://github.com/Xinyuan-LilyGO/T-Embed-CC1101) - **[Completed & commercially produced]** Compact `ESP32-S3` handheld with rotary encoder, `CC1101` Sub-GHz radio, `PN532` NFC, IR, and expansion headers; widely supported by `Bruce`, `CapibaraZero`, and `Evil-M5Project`.
- [M5Stack Cardputer / Cardputer-Adv](https://github.com/m5stack/M5Cardputer) - **[Completed & commercially produced]** Modular card-sized `ESP32-S3` (`Stamp-S3`) handheld with keyboard, IR, SD slot, and `Grove`/`I2C`/`UART` expansion; popular hardware host for `Bruce` and `Evil-M5Project` (`MIT`).
- [Meshtastic](https://meshtastic.org/) - **[Active platform]** Open-source off-grid, long-range `LoRa` mesh text and telemetry platform (`ESP32`, `nRF52`, `RP2040`, and Linux native `meshtasticd`) commonly integrated into field-comms cyberdecks.
- [PortaPack Mayhem](https://github.com/portapack-mayhem/mayhem-firmware) - **[Active firmware]** Community open-source firmware turning a `HackRF One` + `PortaPack` touchscreen shield into a standalone handheld RF spectrum analyzer, decoder, and signal transceiver.
- [Proxmark3 (Iceman / RRG)](https://github.com/RfidResearchGroup/proxmark3) - **[Active firmware / Tooling]** Open-source firmware and client suite for the `Proxmark3` dual-band (`125 kHz` LF / `13.56 MHz` HF) RFID and NFC research tool.
- [Pwnagotchi](https://pwnagotchi.org/) - **[Completed build / Community fork]** Open-source `Bettercap`-driven portable Wi-Fi auditing project pairing a Raspberry Pi Zero with a compact `SPI` e-ink status display ([active community fork](https://github.com/jayofelony/pwnagotchi)).
- [SDR++](https://www.sdrpp.org/) - **[Active software]** Lightweight, bloat-free cross-platform C++ SDR receiver GUI supporting `RTL-SDR`, `HackRF`, `Airspy`, and `LimeSDR` dongles on Linux, ARM SBCs, and Android ([GitHub](https://github.com/AlexandreRouma/SDRPlusPlus)).
- [SeaDucky](https://github.com/choaticpixels/SeaDucky-RP2040-RP2350-USB-Rubber-Ducky-Firmware) - **[Firmware]** USB-C Rubber Ducky / HID payload firmware built for low-cost `RP2040` and `RP2350` Zero boards (`MIT`).
- [ZeroBro](https://github.com/proxytype/ZeroBro) - **[Completed build]** Low-cost DIY Flipper Zero alternative combining an `ESP` module with an Arduino Pro Micro (`BadUSB`) over UART (`GPL-3.0`).

</details>

<details>
<summary><h3 id="ai-hardware-debugging-and-autonomous-firmware-tools">AI Hardware Debugging and Autonomous Firmware Tools</h3></summary>

_MCP servers, harnesses, and LLM-driven frameworks for automated hardware debugging and firmware analysis._

- [bitpirate-mcp](https://github.com/Indigaz/bitpirate-mcp) - **[Active MCP server]** Port of `buspirate-mcp` for `ESP32-Bit-Pirate` exposing 90 tools across `UART`, `SPI` (including on-device flash analysis), `I2C`, `1-Wire`, `DIO`, `PWM`, scope, Wi-Fi, BLE, and Cardputer peripherals (`MIT`).
- [buspirate-mcp](https://github.com/mplogas/buspirate-mcp) - **[Active MCP server]** Model Context Protocol server for `Bus Pirate 6` hardware security testing exposing `UART`, power supply, `GPIO`, and flash-dump operations to AI agents over `stdio` (`MIT`).
- [Embedded-AI-Harness](https://github.com/SensorsIot/Embedded-AI-Harness) - **[Active tool]** Closed-loop embedded development harness where an AI writes, flashes, reads boot output, and tests firmware on real hardware until tests pass (`MIT`).
- [FirmCure](https://github.com/redtecher/FirmCure) - **[Research tool]** Framework for autonomous and adaptive rehosting of Linux-based firmware.
- [FirmLLM](https://github.com/zhang-xr/FirmLLM) - **[Research tool]** Uses LLMs for autonomous reasoning and analysis of embedded firmware.
- [iotghost](https://github.com/iotwizz/iotghost) - **[Active CLI]** AI-powered IoT firmware emulator CLI performing autonomous extraction, `QEMU` emulation, and iterative fix loops driven by a local LLM agent (`MIT`).
- [IoTwizz](https://github.com/khushalmistry/IoTwizz) - **[Active framework]** Modular IoT security testing framework combining an AI-powered assistant with `UART` debugging, `JTAG`/`SWD` scanning, `SPI` flashing, protocol fuzzing, and firmware analysis.
- [openocd-mcp](https://github.com/microhenrio/openocd-mcp) - **[Active MCP server]** Lightweight MCP server allowing AI assistants to interact directly with microcontrollers through `OpenOCD` (`JTAG`/`SWD` debug, memory access, and hardware watchpoints; `MIT`).
- [revenant](https://github.com/DatanoiseTV/revenant) - **[Active engine]** LLM-powered automated reverse-engineering engine for vendor-abandoned hardware and firmware (`Apache-2.0`).

</details>

<details>
<summary><h3 id="portable-kits-boot-firmware-and-lightweight-oses">Portable Kits, Boot Firmware, and Lightweight OSes</h3></summary>

_Modular pocket Linux kits, open boot firmwares, and lightweight embedded operating systems._

- [Armbian](https://www.armbian.com/) - Debian- and Ubuntu-based Linux build framework and images tuned for dozens of `ARM` and `RISC-V` single-board computers (Orange Pi, Radxa, Banana Pi, Pine64).
- [ClockworkPi](https://www.clockworkpi.com/) - Modular open-source pocket Linux hardware kits (`uConsole`, `DevTerm`, `PicoCalc`, `GameShell`) with published schematics, `CM4`/`CM5`/RISC-V compute adapters, and expansion bays ([GitHub](https://github.com/clockworkpi)).
- [Coreboot](https://www.coreboot.org/) - Fast, minimal open-source x86/ARM/RISC-V system boot firmware replacing proprietary `BIOS`/`UEFI` on supported ThinkPads, Chromebooks, and mainboards.
- [DietPi](https://dietpi.com/) - Ultra-lightweight Debian-based OS optimized for minimal RAM footprint, low SD-card wear (`RAMlog`), and headless/TUI setup across Raspberry Pi and other SBCs.
- [Libreboot](https://libreboot.org/) - `Coreboot` distribution providing ready-to-flash boot ROM images focused on maximum binary-blob reduction for classic ThinkPads (`X60`, `X200`, `T400`, `X220`, `T480`) and desktop boards.
- [postmarketOS](https://postmarketos.org/) - `Alpine Linux`-based mobile and handheld Linux distribution designed to give repurposed smartphones and tablets (`PinePhone`, OnePlus 6, SDM845 devices) a ten-year mainline Linux lifecycle.
- [Rockbox](https://www.rockbox.org/) - Open-source replacement firmware for standalone digital audio players (classic iPods, Sansa, HiFiMAN) adding FLAC/Opus playback, custom themes, and plugin utilities.
- [Sensor Watch](https://github.com/joeycastillo/Sensor-Watch) - Open-hardware `ARM Cortex-M0+` drop-in replacement PCB and firmware framework for the Casio `F-91W` wristwatch with `I2C` sensor expansion headers.

</details>

<details>
<summary><h3 id="minimalist-desktops-tuis-and-offline-field-apps">Minimalist Desktops, TUIs, and Offline Field Apps</h3></summary>

_Tiling window managers, terminal tools, local AI engines, and offline reference or mapping apps._

- [F-Droid](https://f-droid.org/) - Installable catalog of audited free and open-source (`FOSS`) Android packages built from source, supporting local peer-to-peer offline repo sharing on Google-free field devices.
- [Kiwix](https://kiwix.org/) - Offline reader and local HTTP server for highly compressed `.zim` archives of Wikipedia, Stack Exchange, `iFixit` repair guides, medical references, and documentation.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Dependency-light C/C++ inference engine for running quantized local `GGUF` language and vision models on CPUs, iGPUs, and resource-constrained SBCs.
- [LocalAI](https://github.com/mudler/LocalAI) - Self-hosted open-source AI engine supporting local LLMs, vision, voice, and image models on CPU-only or GPU-equipped hardware (`MIT`).
- [Ollama](https://github.com/ollama/ollama) - Local model runner and CLI/API server for downloading, managing, and running open-weight LLMs offline with minimal configuration (`MIT`).
- [OsmAnd](https://osmand.net/) - Open-source offline vector mapping, contour/topographic viewing, and `GPX` turn-by-turn navigation application powered by OpenStreetMap data.
- [Piper](https://github.com/rhasspy/piper) - Fast, local neural text-to-speech engine suitable for offline voice output on Raspberry Pi and low-power ARM boards (archived; `MIT`).
- [suckless (dwm / st / dmenu)](https://suckless.org/) - Minimalist C X11 tiling window manager (`dwm`), terminal emulator (`st`), and launcher (`dmenu`) configured at compile time for tiny memory footprints and keyboard-only small-screen operation.
- [Syncthing](https://syncthing.net/) - Decentralized, end-to-end encrypted peer-to-peer continuous file synchronization daemon that works over local LANs or mesh links without cloud servers.
- [Termux](https://termux.dev/) - Android terminal emulator and self-contained Linux package environment (`pkg`/`apt`, SSH, Python, C/Rust toolchains) for turning salvaged phones and tablets into pocket terminals.
- [tmux](https://github.com/tmux/tmux) - Terminal multiplexer enabling tiled split panes, persistent background sessions, and mouse-free multi-window workflows on small cyberdeck screens and serial consoles.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - High-efficiency C/C++ port of OpenAI's Whisper speech-to-text model for offline voice transcription on CPUs and edge SBCs (`MIT`).

</details>

<details>
<summary><h3 id="binary-translation-and-compatibility-layers">Binary Translation and Compatibility Layers</h3></summary>

_User-space x86-to-ARM/RISC-V dynamic recompilers and OS compatibility layers for running desktop software on portable ARM and Linux hardware._

- [Box64](https://github.com/ptitSeb/box64) - Userspace `x86_64` dynamic recompiler targeting `ARM64`, `RISC-V` (`RV64`), and `LoongArch` Linux devices with native system-library wrapping for running desktop apps and games on Pi 5, Radxa, and Orange Pi cyberdecks (`MIT`).
- [FEX-Emu](https://github.com/FEX-Emu/FEX) - Fast userspace `x86` and `x86-64` emulator/recompiler for `ARM64` Linux featuring AVX/AVX2 support, code caching, OpenGL/Vulkan API thunking, and `ARM64EC`/`WoW64` `Wine`/`Proton` integration; funded by Valve and shipped on `Steam Frame` (`MIT`).
- [Proton](https://github.com/ValveSoftware/Proton) - Valve's `Wine`-based Windows-to-Linux compatibility layer (pairing with `FEX-Emu` on ARM64 Linux) used across `Steam Deck`, `Bazzite`, and `Steam Frame`.

</details>

<details>
<summary><h3 id="robotics-autopilots-and-ground-control">Robotics, Autopilots, and Ground Control</h3></summary>

_Robotics operating systems, open-source autopilots, ground control stations, and long-range RC/digital FPV telemetry links for field-deployed cyberdecks and companion computers._

- [ArduPilot](https://github.com/ArduPilot/ardupilot) - Full-featured open-source autopilot suite spanning `ArduCopter`, `ArduPlane`, `ArduRover`, and `ArduSub` (`GPL-3.0`).
- [Betaflight](https://github.com/betaflight/betaflight) - Open-source flight-controller firmware focused on high-performance FPV multirotors (`GPL-3.0`).
- [BlueOS](https://github.com/bluerobotics/BlueOS) - Open-source Raspberry Pi companion-computer operating system for ROVs, USVs, and marine or field robotics.
- [EdgeTX](https://github.com/EdgeTX/edgetx) - Open-source touchscreen and color-display firmware for RC transmitters and handheld ground controllers (`GPL-2.0`).
- [ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) - High-refresh, long-range open-source radio control link (`2.4 GHz` and `900 MHz`) widely used for drones and field robotics (`GPL-3.0`).
- [Foxglove SDK](https://github.com/foxglove/foxglove-sdk) - Multimodal logging and live visualization SDK for robotics telemetry and physical AI workflows (`MIT`).
- [Gazebo](https://github.com/gazebosim/gz-sim) - Open-source robotics physics and sensor simulator tightly integrated with `ROS 2` (`Apache-2.0`).
- [INAV](https://github.com/iNavFlight/inav) - Navigation- and GPS-waypoint-focused flight-control firmware for fixed-wing aircraft and multirotors (`GPL-3.0`).
- [MAVLink](https://github.com/mavlink/mavlink) - Lightweight binary messaging library linking flight controllers, companion SBCs, and ground control stations.
- [micro-ROS](https://github.com/micro-ROS/micro_ros_setup) - Build tools and middleware bringing `ROS 2` nodes directly onto microcontrollers (`ESP32`, `STM32`, `RP2040`; `Apache-2.0`).
- [Mission Planner](https://github.com/ArduPilot/MissionPlanner) - Full-featured `ArduPilot` ground control station for mission planning, parameter tuning, and telemetry log analysis (`GPL-3.0`).
- [Nav2](https://github.com/ros-navigation/navigation2) - Official `ROS 2` autonomous navigation framework for mobile robots and rovers.
- [OpenHD](https://github.com/OpenHD/OpenHD) - Long-range digital HD FPV video and bidirectional `MAVLink` telemetry link running on off-the-shelf SBCs (Raspberry Pi, Radxa) and Wi-Fi adapters (`GPL-3.0`).
- [OpenIPC](https://github.com/OpenIPC/firmware) - Open-source IP-camera firmware widely used for ultra-low-latency digital FPV air units and ground stations (`MIT`).
- [OpenPanzer TCB](https://github.com/OpenPanzerProject/TCB) - Open-source `ATmega2560` RC tank control board firmware supporting Tamiya/Heng Long/Taigen IR battle protocols, progressive hit damage, recoil, and vehicle/warship control (`GPL-3.0`).
- [PX4 Autopilot](https://github.com/PX4/PX4-Autopilot) - Permissively licensed modular flight-control stack widely paired with `ROS 2` and companion SBCs (`BSD-3-Clause`).
- [QGroundControl](https://github.com/mavlink/qgroundcontrol) - Cross-platform Linux, Android, and desktop ground control station for `ArduPilot` and `PX4` vehicles (`Apache-2.0`).
- [ROS 2](https://github.com/ros2/ros2) - Industry-standard open-source robotics middleware and meta-OS for autonomous rovers, drones, and manipulators.

</details>

<details>
<summary><h3 id="spatial-mapping-slam-and-tactical-mesh">Spatial Mapping, SLAM, and Tactical Mesh</h3></summary>

_Visual-inertial SLAM, LiDAR odometry, 3D terrain reconstruction, pose estimation, and tactical situational-awareness stacks for AR HUDs and drone sensor fusion._

- [ATAK-CIV](https://tak.gov/) - Civilian Android Team Awareness Kit for geospatial mapping, blue-force tracking, and `Cursor-on-Target` (`CoT`) tactical mesh messaging (see also the [archived DoD GitHub source mirror](https://github.com/deptofdefense/AndroidTacticalAssaultKit-CIV)).
- [DepthAI (Luxonis)](https://github.com/luxonis/depthai-core) - Open-source C++/Python spatial-AI library for `OAK-D` stereo depth, onboard neural inference, and hardware-synced IMU pipelines (`MIT`).
- [Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh) - Low-overhead pub/sub, query, and distributed-storage protocol widely used to bridge `ROS 2` telemetry and map diffs across lossy wireless and mesh links.
- [FAST-LIO2](https://github.com/hku-mars/FAST_LIO) - Computationally efficient LiDAR-inertial odometry (`LIO`) package for real-time 3D point-cloud mapping on drones and mobile edge computers (`GPL-2.0`).
- [FreeTAKServer](https://github.com/FreeTAKTeam/FreeTakServer) - Open-source situational-awareness server compatible with `ATAK`/`WinTAK`/`iTAK` clients for self-hosted `CoT` blue-force tracking and mission sync (`EPL-2.0`).
- [Isaac ROS nvblox](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_nvblox) - GPU-accelerated real-time 3D TSDF/ESDF scene reconstruction and local costmap builder for `NVIDIA Jetson` and `ROS 2` (`Apache-2.0`).
- [Kimera-VIO](https://github.com/MIT-SPARK/Kimera-VIO) - Open-source visual-inertial odometry, SLAM, and real-time 3D metric-semantic mesh reconstruction library (`BSD-2-Clause`).
- [MMPose](https://github.com/open-mmlab/mmpose) - Open-source 2D/3D human pose-estimation toolbox (including `RTMPose`) for real-time skeleton extraction from RGB and edge camera feeds (`Apache-2.0`).
- [OctoMap](https://github.com/OctoMap/octomap) - Probabilistic 3D octree volumetric mapping framework for compact occupancy storage and bandwidth-efficient terrain diff transmission.
- [OpenDroneMap (ODM)](https://github.com/OpenDroneMap/ODM) - Open-source photogrammetry toolkit generating georeferenced orthomosaics, dense point clouds, 3D meshes, and elevation models (`DEM`) from drone imagery (`AGPL-3.0`).
- [OpenVINS](https://github.com/rpng/open_vins) - Modular filter-based visual-inertial navigation (`VIO`) platform supporting multi-camera rigs and tight IMU-camera calibration (`GPL-3.0`).
- [ORB-SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3) - Multi-map visual, visual-inertial, and RGB-D SLAM library supporting monocular, stereo, and pinhole/fisheye cameras (`GPL-3.0`).
- [RTAB-Map](https://github.com/introlab/rtabmap) - Real-time appearance-based RGB-D, stereo, and LiDAR graph-SLAM library with loop closure and 3D mesh export.

</details>

</details>

<details>
<summary><h2 id="project-ideas">Project Ideas</h2></summary>

_Concrete cyberdeck concept architectures, prototype bills of materials, and system block diagrams for ambitious builds._

<details>
<summary><h3 id="combined-arms-rc-battle-simulator-cyberdeck">Combined-Arms RC Battle Simulator Cyberdeck</h3></summary>

_Pelican-case or handheld command-and-control cyberdeck unifying FPV driving/piloting, IR/piezo hit detection, and a real-time tactical referee map across RC tanks, warships, cars, and aircraft._

#### System Architecture Block Diagram

```mermaid
flowchart LR
  subgraph UNITS["Multi-Domain RC Units (ESP32 / ArduPilot Node)"]
    TANK["RC Tank / Car (OpenPanzer TCB + IR Emitter/Sensors)"]
    BOAT["RC Boat / Warship (Waterproof ESC + Piezo/IR + Bilge Telemetry)"]
    AIR["RC Aircraft / Drone (ArduPilot + FPV + Recon/IR Pod)"]
  end

  subgraph LINKS["Field RF and Video Links"]
    FPV["OpenHD / 5.8 GHz FPV Video + OSD"]
    RC["ExpressLRS (2.4 GHz / 900 MHz Low-Latency C2)"]
    REF["ESP-NOW / Wi-Fi / LoRa (Hit Events + GPS/UWB Telemetry)"]
  end

  subgraph C2["Pelican-Case Battle Simulator Cyberdeck"]
    SBC["Raspberry Pi 5 / CM5: Referee Game Server + FreeTAKServer"]
    MAP["Dual Displays: Live FPV + HUD Overlay / Tactical Map (ATAK / Web UI)"]
    INP["Dual Hall-Effect Joysticks + Guarded Fire/Artillery Toggles"]
    PWR["LiFePO4 / V-Mount Pack + USB-C PD + Panel Bulkheads"]
    INP --> RC
    SBC --> MAP
    FPV --> MAP
    PWR --> SBC
  end

  TANK <--> FPV
  BOAT <--> FPV
  AIR <--> FPV
  RC --> TANK
  RC --> BOAT
  RC --> AIR
  TANK <--> REF
  BOAT <--> REF
  AIR <--> REF
  REF <--> SBC
```

#### Prototype Bill of Materials (BOM)

| Subsystem | Prototype Hardware | Role and Key Specs | Est. Power / Cost |
| --- | --- | --- | --- |
| **C2 Cyberdeck Core** | `Raspberry Pi 5` (`8 GB`) or `CM5` + NVMe HAT in a `Pelican 1400` / `Apache 3800` case | Hosts local Referee/Game Server (HP, armor zones, reload timers, respawn), `FreeTAKServer`, and FPV capture/OSD overlay | `10–15 W` / `~$180–$260` |
| **Dual Displays** | `10.1"` HDMI IPS primary screen (FPV + combat HUD) + `7"` touchscreen (tactical map / vehicle switcher) | Lets one operator drive/fly in FPV while monitoring team positions, objectives, and unit status | `8–12 W` / `~$130–$220` |
| **Physical Controls** | Dual `Hall-effect` 2-axis/3-axis joysticks (`RP2040` HID/ELRS bridge) + guarded toggle switches + `EdgeTX` RF module bay | Tactile turret/throttle/fire controls and instant switchover between ground, naval, and air units | `2–3 W` / `~$90–$160` |
| **Vehicle Combat Node** | `ESP32-S3` + `OpenPanzer TCB` / `TankIR` (or piezo armor plates) + `u-blox M10` GPS + inline ESC PWM interceptor | Decodes coded IR/laser or piezo hits, reports hits to Referee Server, and throttles/disables ESCs on simulated damage | `1–2 W` per unit / `~$35–$75` per unit |
| **Video & Telemetry Links** | `OpenHD` (`Radxa`/`Pi` + Wi-Fi cards) or `5.8 GHz` analog diversity VRX + `ExpressLRS` TX + `LoRa`/`Wi-Fi` telemetry radio | Sub-`50 ms` FPV feed, reliable long-range RC control, and packetized hit/position telemetry | `5–10 W` / `~$120–$240` |
| **Power & Field I/O** | `12 V` `LiFePO4` or `99 Wh` V-Mount pack + buck/PD distribution + `SMA` antenna & `USB-C` panel bulkheads | `4–6 hr` field match runtime with weather-resistant external antenna masts and safe chemistry | `25–40 W` total deck / `~$120–$220` |

#### Key Simulation Mechanics

- **Damage and Mobility Simulation** - Route each vehicle's throttle and turret PWM through the onboard `ESP32`/`OpenPanzer` node so progressive hits realistically cut max speed, disable turret traversal, or lock out movement until a field repair/respawn timer expires.
- **Hit Detection (IR vs. Piezo)** - Use collimated coded IR emitters/receivers (Tamiya/`OpenPanzer` style) for clean, eye-safe tank/aircraft/boat engagements, or piezo impact armor plates (RoboMaster style) for physical gel-ball/BB arenas.
- **Multi-Domain Map and Referee Sync** - Stream vehicle GPS (outdoors) or UWB/overhead-camera coordinates (indoors) into `FreeTAKServer`/`ATAK` or a local web map so recon drones can spot enemy tanks/boats and call simulated artillery or airstrikes onto grid coordinates.
- **Zero-Cheating Telemetry and Cooldowns** - Keep authoritative ammo counts, reload cooldowns, barrel-heat limits, and capture-zone timers on the cyberdeck's Referee Server rather than trusting client-side timers alone.

</details>

<details>
<summary><h3 id="tactical-ar-hud-and-drone-fusion-cyberdeck">Tactical AR HUD and Drone-Fusion Cyberdeck</h3></summary>

_Body-worn edge-AI compute pack, helmet-mounted HUD and VIO sensor pod, and companion-computer drone architecture for real-time 3D terrain mapping and visual mocap fusion._

#### System Architecture Block Diagram

```mermaid
flowchart LR
  subgraph DRONE["Drone Sensor Node (Companion SBC + Autopilot)"]
    FC["ArduPilot / PX4 + RTK-GNSS"]
    LIDAR["Livox Mid-360 LiDAR (6.5 W)"]
    DCAM["Gimbal RGB + LWIR Thermal"]
    DSBC["Jetson Orin Nano: FAST-LIO2 + RTMPose + OctoMap"]
    FC --> DSBC
    LIDAR --> DSBC
    DCAM --> DSBC
  end

  subgraph LINK["Wireless Mesh + Time Sync"]
    RF1["OpenHD / Wi-Fi HaLow (Map Diffs + 3D Skeletons)"]
    RF2["Meshtastic / ExpressLRS (Fallback C2 + CoT)"]
    SYNC["GPS PPS / PTP Clock Sync"]
  end

  subgraph DECK["Body-Worn Cyberdeck (Chest / Belt Pack)"]
    CSBC["Jetson Orin NX 16 GB: ROS 2 + Zenoh + OpenVINS + nvblox"]
    TAK["ATAK / FreeTAKServer (CoT + Blue-Force Tracking)"]
    PWR["Dual 99 Wh V-Mount / 4S LiFePO4 (Hot-Swap Power Mux)"]
    CTL["3-Button Chest PTT + Rotary Encoder"]
    CSBC <--> TAK
    PWR --> CSBC
    CTL --> CSBC
  end

  subgraph HELMET["Helmet HUD + Wolf-Ear Sensor Pod"]
    POD["Stereo Global-Shutter + Synced IMU + Barometer"]
    IFF["UWB Ranging (DW3000) + IR Beacon + Chest IMU"]
    HUD["USB-C DP XR Glasses / North Star (Monado OpenXR)"]
    POD --> CSBC
    IFF --> CSBC
    CSBC --> HUD
  end

  DSBC <--> RF1
  FC <--> RF2
  RF1 <--> CSBC
  RF2 <--> TAK
  SYNC -.-> DSBC
  SYNC -.-> CSBC
```

#### Prototype Bill of Materials (BOM)

| Subsystem | Prototype Hardware | Role and Key Specs | Est. Power / Cost |
| --- | --- | --- | --- |
| **Body-Worn Compute** | NVIDIA Jetson Orin NX (`16 GB`) + compact carrier PCB + aluminum blower enclosure | Runs `ROS 2`, `OpenVINS`/`ORB-SLAM3`, `nvblox` occlusion mesh, `TensorRT` pose fusion, and `Monado` OpenXR HUD rendering | `15–25 W` / `~$650–$900` |
| **HUD Optics** | USB-C DP Alt Mode XR glasses (`XREAL`/`VITURE` + `XRLinuxDriver`) or `Project North Star` | `>= 90 Hz` world-locked AR overlay (`< 20 ms` motion-to-photon via OpenXR reprojection) | `2–5 W` / `~$300–$600` |
| **Helmet Sensor Pod** | `OAK-D Pro` or dual global-shutter cameras + hardware-synced `BMI088`/`BNO085` IMU + barometer | Drift-resistant `200+ Hz` VIO head tracking, local stereo depth, and floor-level `Z`-axis resolution | `4–6 W` / `~$250–$450` |
| **Positioning & IFF** | `u-blox ZED-F9P` RTK-GNSS + `DW3000` UWB transceiver + chest/weapon IMU | Outdoor global anchoring (`ENU`/`MGRS`), indoor GNSS-denied peer ranging, and friendly body posture | `2–3 W` / `~$250–$350` |
| **Drone Companion & LiDAR** | `ArduPilot`/`PX4` airframe + `Jetson Orin Nano` + `Livox Mid-360` LiDAR + RGB/LWIR gimbal | Onboard `FAST-LIO2` 3D mapping + `RTMPose`/`YOLO-Pose` 2D-to-3D skeleton lifting via LiDAR raycast | `20–25 W` (payload) / `~$1,600–$2,500` |
| **Comms / Mesh** | `OpenHD` (`5.8`/`2.4 GHz`) or `Wi-Fi HaLow` + `Meshtastic` (`LoRa`) / `ExpressLRS` | High-rate `Zenoh` voxel/skeleton stream with low-bandwidth `CoT`/C2 fallback | `5–8 W` / `~$150–$300` |
| **Power & Controls** | Dual `99 Wh` V-Mount or `LiFePO4` packs + ideal-diode hot-swap mux + 3-button PTT/encoder | `~1.5–2.5 hr` runtime per pack without resetting SLAM during battery swaps; zero-look tactile UI | `35–65 W` total deck / `~$250–$450` |

#### Key Integration Requirements

- **Coordinate and Extrinsic Calibration** - Calibrate `Drone Camera <-> LiDAR <-> IMU` and `Helmet Camera <-> IMU <-> HUD Eye Optics` accurately; even a `1°` angular error shifts a world-locked overlay by `1.7 m` at `100 m`.
- **DDIL Graceful Degradation** - Cache the merged 3D terrain mesh and predicted tracks locally on the chest pack so radio dropouts smoothly fade stale tracks by age instead of freezing the HUD.
- **Hardware Time Synchronization** - Lock drone and cyberdeck clocks via `GPS PPS` / `PTP` and hardware-trigger stereo cameras with the IMU so fast head turns and moving targets align cleanly across frames.
- **Semantic Payload Compression** - Never stream raw 4K video and raw point clouds over field radios; transmit incremental `OctoMap`/`nvblox` voxel diffs and compact 3D skeleton packets (`~250 bytes` per person per frame, `~25 KB/s` for 10 tracked people at `10 Hz`) over `Zenoh` and `CoT`.

</details>

</details>

<details>
<summary><h2 id="guides-and-tutorials">Guides and Tutorials</h2></summary>

_Reference articles covering display and input protocols, laptop part reuse, power budgeting, wiring, and assembly._

- [A Beginner's Guide To Lithium Rechargeable Batteries](https://hackaday.com/2020/06/11/a-beginners-guide-to-lithium-rechargeable-batteries/) - Hackaday primer covering lithium chemistries, protection boards, and `BMS` fundamentals for custom builds.
- [All About Laptop Display Reuse](https://hackaday.io/project/179868-all-about-laptop-display-reuse) - Reference database and guide to repurposing salvaged LVDS and eDP laptop panels, common pinouts, cables, and controller boards.
- [All About Laptop Keyboard Reuse](https://hackaday.io/project/166665-all-about-laptop-keyboard-reuse) - Theory and practical techniques for reverse-engineering diodeless laptop keyboard matrices and adapting FPC connectors.
- [All About USB-C](https://hackaday.com/series_of_posts/all-about-usb-c/) - Hackaday guide series covering USB-C Power Delivery (PD), CC resistor configurations, and high-speed differential interfaces.
- [An Exhaustive Guide To Building 18650 Packs](https://hackaday.com/2019/06/12/an-exhaustive-guide-to-building-18650-packs/) - Hackaday walkthrough of cell matching, nickel strips, spot welding, series/parallel wiring, and fusing considerations for custom `18650` packs.
- [Battery Fire Safety (USFA / FEMA)](https://www.usfa.fema.gov/prevention/home-fires/prevent-fires/batteries/) - U.S. Fire Administration checklist covering safe charging temperature limits (`0–40 °C` / `32–105 °F`) and lithium-ion fire prevention.
- [BU-304b: Making Lithium-ion Safe (Battery University)](https://www.batteryuniversity.com/article/bu-304b-making-lithium-ion-safe/) - Practical handling limits, failure modes, thermal warnings, and fire-response basics for lithium-ion cells.
- [BU-409: Charging Lithium-ion (Battery University)](https://www.batteryuniversity.com/article/bu-409-charging-lithium-ion/) - Technical reference covering CC/CV charging stages, voltage thresholds, and safe termination current (see also [BU-410: Charging at High and Low Temperatures](https://www.batteryuniversity.com/article/bu-410-charging-at-high-and-low-temperatures/)).
- [Displays We Love Hacking](https://hackaday.com/series_of_posts/displays-we-love-hacking/) - Multi-part Hackaday guide to display interfaces commonly used in DIY builds, including HD44780, SPI/I2C, Parallel RGB (DPI), LVDS, eDP, HDMI, and MIPI DSI.
- [Human-Interfacing Devices: HID Over I2C](https://hackaday.com/2024/04/17/human-interfacing-devices-hid-over-i2c/) - Arya Voronova's guide to laptop touchpad communication protocols (I2C-HID vs. PS/2, raw I2C, and USB HID) and reusing salvaged trackpads with microcontrollers or Linux SBCs.
- [Human-Interfacing Devices: Packing For The Descriptor Heist](https://hackaday.com/2024/02/06/human-interfacing-devices-packing-for-the-descriptor-heist/) - Step-by-step guide to capturing and modifying existing HID report descriptors to build custom USB touchscreens and touchpads.
- [Human-Interfacing Devices: The Descriptor Heist](https://hackaday.com/2024/01/30/human-interfacing-devices-the-descriptor-heist/) - Introduction to USB, Bluetooth, and I2C HID fundamentals, report descriptors, and Linux HID debugging tools.
- [I2C For Hackers: Digging Deeper](https://hackaday.com/2024/09/05/i2c-for-hackers-digging-deeper/) - Follow-up guide covering register transfers, clock stretching, 7-bit vs. 8-bit datasheet addressing, and logic analyzer debugging.
- [I2C For Hackers: The Basics](https://hackaday.com/2024/08/07/i2c-for-hackers-the-basics/) - Practical primer on wiring, addressing, pull-ups, and integrating I2C peripherals such as touchpads, displays, and GPIO expanders.
- [Index to Mooch's Blog (18650 / 21700 Test Tables)](https://www.e-cigarette-forum.com/blog/index-to-mooch%E2%80%99s-blog.7653/) - Independent bench tests exposing inflated/rewrapped cell ratings and verifying true continuous discharge ratings (`CDR`) for `18650` and `21700` cells.
- [joric/jorne Tracking Wiki](https://github.com/joric/jorne/wiki/Tracking) - Hardware pinout and wiring reference for integrating harvested ThinkPad TrackPoint modules into custom mechanical keyboards.
- [Li-Ion & LiPoly Batteries (Adafruit)](https://learn.adafruit.com/li-ion-and-lipoly-batteries?view=all) - Maker-focused guide covering protection circuitry, proper charging, connectors, and safe handling rules for single-cell LiPo and Li-ion packs.
- [Lithium-Ion Batteries: WHY They Demand Respect](https://hackaday.com/2025/11/04/lithium-ion-batteries-why-they-demand-respect/) - Hackaday safety essay on cell quality, mechanical protection, and conservative design margins for handheld electronics.
- [Lithium-Ion Battery Circuitry Is Simple](https://hackaday.com/2022/10/10/lithium-ion-battery-circuitry-is-simple/) - Hackaday walkthrough of `TP4056` charger/protection modules and safe integration pitfalls.
- [Lithium-Ion Battery Safety (NFPA)](https://www.nfpa.org/education-and-research/energy-transition/lithium-ion-batteries) - National Fire Protection Association guide on selecting listed cells/chargers, recognizing warning signs, safe storage, and recycling.
- [Lithium-ion Battery Safety (OSHA)](https://www.osha.gov/lithium-ion-battery-safety/control) - Workplace storage, hazard control, and thermal-runaway mitigation guidance referencing `NFPA 800` and `NFPA 855`.
- [Manna Harbour crkbd TrackPoint Guide](https://github.com/manna-harbour/crkbd/blob/master/trackpoint/readme.org) - Build guide for a hotswap TrackPoint module mounting a salvaged ThinkPad sensor under a Corne (`crkbd`) OLED cover.
- [N-O-D-E](https://n-o-d-e.net/) - Open-hardware project archive, zine, and build guides covering Raspberry Pi handheld Linux terminals (`Zero Terminal`), pocket servers, hardware pinout references, and cyberpunk Casio F-91W watch mods ([YouTube channel](https://www.youtube.com/@NODEtv)).
- [Pinkpad, A DIY Laptop You Must Print In Pink](https://hackaday.com/2024/04/01/pinkpad-a-diy-laptop-you-must-print-in-pink/) - Arya Voronova's Hackaday write-up on the [PinkPad](https://crafty.moe/pinkpad.htm) custom laptop build, including follow-up notes from creator `az4521` on battery pack reshaping, heatsink modification, and display backlight wiring.
- [RAM Fiddling Turns VGA Converter Into Video Synth (GBS-8100)](https://hackaday.com/2021/05/25/ram-fiddling-turns-vga-converter-into-video-synth/) - Hackaday overview of LoFi Future's classic hardware video-bending guide for wiring switches and potentiometers to the SRAM pins of an inexpensive `GBS-8100` arcade video scaler.
- [Single Cell LiPo Battery Care (SparkFun)](https://learn.sparkfun.com/tutorials/single-cell-lipo-battery-care/all) - Concise guide covering storage voltage, safe mounting (avoiding hot glue and heat), moisture/puncture hazards, and disposal.
- [USB-C Joins The Military (Hackaday)](https://hackaday.com/2026/12/16/usb-c-joins-the-military/) - Overview of the U.S. Army's draft Militarized USB-C (`USB-CM`) standard featuring environmentally sealed coated-aluminum shells, spring-indent and locking retention, panel-mount/right-angle variants, and 10,000-cycle field durability specs.

</details>

<details>
<summary><h2 id="glossary-and-acronyms">Glossary and Acronyms</h2></summary>

_Common protocols, interfaces, and hardware terms referenced in the guides above, grouped by what they are used for._

<details>
<summary><h3 id="input-and-peripheral-bus-protocols">Input and Peripheral Bus Protocols</h3></summary>

_Low-level serial buses and HID standards used to connect trackpads, keyboards, touchscreens, sensors, and IO expanders to an MCU or SBC._

- **HID** (*Human Interface Device*) - Bus-independent input protocol standard (tunneled over USB, Bluetooth, or I2C) used so keyboards, mice, trackpads, touchscreens, and gamepads work natively across operating systems without custom drivers.
- **HID Report Descriptor** - Compact binary schema exposed by a HID device that tells the host OS how to parse incoming packets (such as key presses, button states, or multi-touch finger coordinates).
- **I2C** (*Inter-Integrated Circuit*) - Two-wire (`SDA` data, `SCL` clock) shared serial bus requiring pull-up resistors; used for wiring trackpads, small OLED displays, environmental/IMU sensors, battery monitors, and GPIO expanders using minimal pins.
- **I2C-HID** (*HID over I2C*) - Standardized protocol for tunneling HID descriptors and input reports over an I2C bus plus an interrupt (`INT`) pin; used by most modern laptop touchpads and many tablet touchscreens.
- **PS/2** - Legacy two-wire (`CLK`/`DATA`) synchronous serial protocol used by older PC keyboards, mice, ThinkPad TrackPoints, and pre-I2C laptop touchpads.
- **SMBus** (*System Management Bus*) - Two-wire I2C-derived protocol used in laptops for smart battery fuel-gauge telemetry, thermal management sensors, and certain transitional touchpads (such as Synaptics RMI4).
- **SPI** (*Serial Peripheral Interface*) - High-speed synchronous serial bus (`SCK`, `MOSI`, `MISO`, `CS`) used where higher throughput than I2C is needed, such as small TFT/e-paper displays, optical mouse/trackball sensors, flash memory, and dual-mode trackpads (like Cirque GlidePoint).
- **UART** (*Universal Asynchronous Receiver-Transmitter*) - Point-to-point two-wire (`TX`/`RX`) serial protocol used for headless Linux serial consoles, microcontroller debugging, GPS receivers, and cellular/LoRa modules.

</details>

<details>
<summary><h3 id="display-interfaces-and-video-protocols">Display Interfaces and Video Protocols</h3></summary>

_Signaling standards and metadata protocols used to drive character LCDs, compact SBC screens, and salvaged laptop or mobile panels._

- **DPI** (*Display Pixel Interface / Parallel RGB*) - Parallel video interface used to stream raw RGB pixel data and sync clocks directly from an SBC's GPIO header to compact LCD panels (such as Raspberry Pi display HATs) without bridge chips.
- **DSI** (*MIPI Display Serial Interface*) - High-speed, low-power differential serial display protocol used by smartphone panels, tablet screens, and dedicated SBC touch displays.
- **EDID** (*Extended Display Identification Data*) - Metadata block stored on a monitor or laptop panel EEPROM (read over I2C or DisplayPort `AUX`) used to advertise supported resolutions and refresh timings to the video source.
- **eDP** (*Embedded DisplayPort*) - Packet-based differential display protocol (with an `AUX` sideband channel) used by modern internal laptop panels on 30-pin and 40-pin connectors, largely replacing LVDS.
- **HD44780** - Classic parallel character-LCD interface standard (often adapted to I2C via an IO-expander backpack) used for low-power status readouts and secondary system displays.
- **HDMI** (*High-Definition Multimedia Interface*) - Differential digital audio/video protocol output natively by most SBCs and used as the video input to universal LVDS/eDP LCD controller boards.
- **LVDS** (*Low-Voltage Differential Signaling*) - Older high-speed differential display protocol used in legacy laptop LCD panels, typically paired with an external HDMI-to-LVDS driver board (such as an MT6820) for cyberdeck reuse.

</details>

<details>
<summary><h3 id="camera-sensor-and-optical-terms">Camera, Sensor, and Optical Terms</h3></summary>

_Imaging interfaces, shutter modes, raw formats, lens-mount standards, and HUD optics encountered when building SBC camera rigs and head-mounted displays._

- **Birdbath Optics** - Compact AR/HUD optical combiner using a micro-OLED display, a 45° beam splitter, and a curved half-silvered reflector to project a crisp virtual screen in front of the eye (common in USB-C display glasses like XREAL and VITURE; brighter and cheaper than waveguides, but bulkier with lower real-world see-through transmission).
- **C / CS / M12 / MFT Mounts** - Common interchangeable lens mounts: `C`-mount (`17.526 mm` flange distance) and `CS`-mount (`12.526 mm`) share the same 1-inch thread (a `5 mm` spacer adapts `C` lenses to `CS` bodies); `M12` (`S`-mount) is a miniature `12 mm` threaded lens mount; `MFT` (*Micro Four Thirds*) supports larger mirrorless lenses with a `19.25 mm` flange distance.
- **CinemaDNG** (*cDNG*) - Open raw video format storing each frame as an uncompressed or losslessly compressed Digital Negative (`DNG`) still image plus metadata, preserving maximum dynamic range and color-grading flexibility on DIY cinema cameras like `CinePI`.
- **Global vs. Rolling Shutter** - Sensor readout modes: a *rolling shutter* exposes and reads lines sequentially (higher resolution, prone to motion skew/"jello"), while a *global shutter* exposes all pixels simultaneously to freeze fast motion and avoid flash banding.
- **libcamera** - Open-source Linux camera stack replacing legacy closed-source vendor pipelines, providing unified sensor drivers, ISP tuning, and `rpicam-apps`/`cinepi-raw` capture APIs across Raspberry Pi and ARM SBCs.
- **MIPI-CSI** (*MIPI Camera Serial Interface*) - High-speed differential ribbon interface connecting CMOS image sensors directly to an SBC's ISP; older Raspberry Pi boards expose 2-lane 15-pin `CSI`, whereas Raspberry Pi 5 and `CM4`/`CM5` expose 4-lane 22-pin `CSI` required by higher-bandwidth sensors like `IMX283` and `IMX585`.
- **Waveguide Display** - Ultra-thin transparent glass or plastic lens that guides light from a side-mounted micro-projector into the eye via diffractive or reflective gratings, enabling slim glasses-like daytime HUDs with high real-world transparency (used in HoloLens, Brilliant Labs Frame, and daytime tactical HUDs).

</details>

<details>
<summary><h3 id="usb-c-and-power-delivery-protocols">USB-C and Power Delivery Protocols</h3></summary>

_Signaling and negotiation protocols over USB-C connectors used for power budgeting, battery charging, and external video._

- **CC Pins** (*Configuration Channel*) - Dedicated control wires inside a USB-C connector used to detect plug orientation, advertise `5 V` current capability via pull-up/pull-down resistors (`Rp`/`Rd`), and carry USB-PD negotiation messages.
- **e-Marker** (*Electronically Marked Cable*) - Tiny chip inside high-current (`>3 A`) or high-speed USB-C cables that advertises voltage/current ratings (`5 A`, `240 W`) and data capabilities to the charger and sink.
- **EPR** (*Extended Power Range*) - USB-PD 3.1 extension raising maximum negotiated power from `100 W` (`20 V / 5 A`) up to `240 W` (`48 V / 5 A`) over EPR-rated cables and controllers.
- **PPS** (*Programmable Power Supply*) - Optional USB-PD mode letting a sink adjust voltage and current in fine steps (`20 mV` / `50 mA`), useful for efficient direct battery charging and custom DC rails.
- **USB-C Alt Mode** (*Alternate Mode*) - Negotiation protocol used to repurpose high-speed USB-C differential lanes for non-USB signals—most commonly DisplayPort video to portable monitors or head-mounted displays.
- **USB-CM** (*Militarized USB-C*) - Draft U.S. Army ruggedized USB-C connector specification adding environmentally sealed coated-aluminum shells, spring-indent/locking retention, panel-mount and right-angle housings, and 10,000-cycle sand/dust/water-jet durability.
- **USB-PD** (*USB Power Delivery*) - Bidirectional power-negotiation protocol over USB-C `CC` lines used by chargers, power banks, and PD trigger boards to supply higher voltages (`5 V`–`20 V+`, and up to `48 V` in EPR) for SBCs and laptop mainboards.

</details>

<details>
<summary><h3 id="hardware-connectors-and-firmware-terms">Hardware, Connectors, and Firmware Terms</h3></summary>

_Core components, cabling, matrix signals, and software layers encountered when wiring and programming custom inputs or salvaged parts._

- **18650 / 21700** - Standard cylindrical lithium-ion cell form factors (`18×65 mm` and `21×70 mm`) widely used in removable UPS HATs and custom rugged-case battery packs (always pair with proper cell matching, holders, and protection circuitry).
- **Binary Translation / Thunking** - On-the-fly dynamic recompilation of guest CPU instructions (such as `x86_64` to `ARM64` in `FEX-Emu` or `Box64`) paired with *thunking* (wrapping/forwarding heavy API calls like `Vulkan` or `OpenGL` straight to native host drivers) to run desktop software efficiently on ARM/RISC-V devices.
- **BMS** (*Battery Management System*) - Protection and monitoring board placed between rechargeable lithium cells and the load/charger to prevent overcharge, over-discharge, over-current, short circuits, and cell imbalance.
- **Castellated / Stamp-Hole Module** - Compact PCB lined with half-plated edge vias designed to be soldered flat directly onto a custom carrier board without mating connectors (used by `CM0`, `ESP32`, and `RP2040` modules).
- **CM4 Form Factor** (*Compute Module 4 Standard*) - Widely adopted `55 × 40 mm` module footprint using dual 100-pin high-density board-to-board (`B2B`) connectors, shared across Raspberry Pi `CM4`/`CM5` and third-party modules (`BPI-CM4`, `Mars CM`, `Orange Pi CM4`, `SOQuartz`).
- **DeviceTree** (*DT / DTS / DTB*) - Declarative hardware description files used by the Linux kernel on ARM/RISC-V SBCs to bind non-discoverable buses and peripherals (such as `i2c-hid` touchpads or SPI screens) to kernel drivers.
- **EC** (*Embedded Controller*) - Always-on laptop mainboard microcontroller used to scan the internal keyboard matrix, handle power sequencing, monitor batteries, and control fans and status LEDs.
- **FFC / FPC** (*Flat Flexible Cable / Flexible Printed Circuit*) - Thin ribbon cables and fine-pitch ZIF connectors (commonly 0.5 mm–1.0 mm pitch) used to wire internal laptop keyboards, touchpads, and displays in compact enclosures.
- **GPIO** (*General-Purpose Input/Output*) - Software-configurable digital pins on an MCU or SBC used to wire buttons, status LEDs, peripheral reset (`RST`) lines, and hardware interrupts (`INT`).
- **KMK / QMK / ZMK** - Open-source keyboard firmwares used on custom controllers to scan key matrices and integrate trackpads, trackballs, or encoders over USB or Bluetooth LE (QMK in C, ZMK on Zephyr RTOS, and KMK in CircuitPython).
- **KSI / KSO** (*Keyboard Scan Input / Keyboard Scan Output*) - Row and column signal lines used to scan a diodeless salvaged laptop keyboard matrix from an EC or GPIO expander.
- **LiPo vs. LiFePO4** - Common rechargeable cell chemistries: `LiPo` pouch cells offer high energy density in thin shapes (requires strict protection and venting clearance), while `LiFePO4` offers lower voltage (`3.2 V` nominal), longer cycle life, and superior thermal stability for rugged field decks.
- **MAVLink** (*Micro Air Vehicle Link*) - Compact binary messaging protocol used over serial, UDP, or radio telemetry links to connect `ArduPilot`/`PX4` flight controllers, companion SBCs, and ground control stations (`QGroundControl`, `Mission Planner`).
- **MCU** (*Microcontroller Unit*) - Compact single-chip processor (such as an RP2040, ESP32, or STM32) used for custom keyboards, protocol bridges (like I2C-HID to USB HID), and sensor/power co-processing.
- **OpenXR** - Royalty-free Khronos open standard API for VR/AR headsets, tracking, and controllers implemented on Linux by runtimes like `Monado` and `WiVRn` (with `xrizer`/`OpenComposite` bridging legacy `OpenVR` titles).
- **Pi Zero Form Factor** - Ultra-compact (`65 × 30 mm`) SBC footprint featuring a single 40-pin GPIO edge row and side-edge connectors, shared by the `Raspberry Pi Zero 2 W`, `Radxa ZERO 3W`, and similar pocket boards.
- **PWM / Tach Fan Control** - 3- or 4-pin cooling fan signaling (`5 V` or `12 V`, `GND`, `PWM` duty-cycle speed control, optional `Tach` RPM feedback) used with low-profile heatsinks and fans inside sealed or compact enclosures.
- **ROS 2** (*Robot Operating System 2*) - Open-source `DDS`-based robotics middleware and meta-OS providing standardized pub/sub topics, transforms, and drivers for autonomous rovers, drones, and companion SBCs.
- **SBC** (*Single-Board Computer*) - Complete Linux-capable computer on a single PCB (such as a Raspberry Pi, Orange Pi, or Radxa) used as the primary host system in most DIY cyberdecks.
- **SoC / SiP** (*System-on-Chip / System-in-Package*) - Single integrated circuit (`SoC`) or multi-die package (`SiP`, such as Raspberry Pi's `RP3A0` combining CPU and RAM) forming the core compute engine of an SBC or compute module.
- **SoM / CoM** (*System-on-Module / Computer-on-Module*) - Compact plug-in or solder-down board pairing an `SoC`, RAM, power management, and optional eMMC/wireless that requires a carrier PCB to break out full user I/O (e.g., `CM4`, `CM5`, `LattePanda Mu`, `SOQuartz`).

</details>

</details>

<details>
<summary><h2 id="communities">Communities</h2></summary>

_Forums, subreddits, chat servers, blogs, and video channels dedicated to cyberdeck builders._

<details>
<summary><h3 id="forums">Forums</h3></summary>

_Long-form discussion boards and open-hardware project communities for troubleshooting and build logs._

- [Adafruit Forums](https://forums.adafruit.com/) - Official technical support and project-help forums covering displays, Feather/RP2040 boards, PowerBoost/PD modules, CircuitPython, and wearable electronics.
- [EEVblog Forum](https://www.eevblog.com/forum/index.php) - Deep-dive electronics engineering community covering embedded computing, PCB/KiCad design, battery/power systems, RF/SDR, test equipment, and hardware repair.
- [Hackaday.io](https://hackaday.io/) - Collaborative open-hardware project hosting platform with build logs, schematics, and community feedback for thousands of DIY electronics and cyberdeck builds.
- [Level1Techs Forums](https://forum.level1techs.com/) - Active technical community covering Linux, networking, local AI/LLMs, homelabs, embedded projects, hardware troubleshooting, and custom PC/rig design.
- [Raspberry Pi Forums](https://forums.raspberrypi.com/) - Official Raspberry Pi discussion boards covering `Pi 5`, `CM4`/`CM5`, `Zero 2 W`, `Pico`/`RP2040`/`RP2350`, `DSI`/`DPI` displays, and cooling/power troubleshooting.
- [Scanlines.xyz](https://scanlines.xyz/) - Open community forum and wiki dedicated to DIY video synthesis, Raspberry Pi video gear (`VSERPI`, `r_e_c_u_r`), modular analog video, and hardware video circuit-bending.
- [ThinkPads Forum](https://forum.thinkpads.com/) - Long-running ThinkPad enthusiast community covering hardware modding, custom motherboard swaps, display and keyboard retrofits, and DIY laptop builds (including the [51nb and Other Modded ThinkPads](https://forum.thinkpads.com/viewforum.php?f=80) subforum).

</details>

<details>
<summary><h3 id="reddit">Reddit</h3></summary>

_Subreddits organized by category for cyberdeck hardware, fabrication, modding, and software._

<details>
<summary><h4 id="cyberdecks-portable-terminals-and-modular-laptops">Cyberdecks, Portable Terminals, and Modular Laptops</h4></summary>

- [r/ClockworkPi](https://www.reddit.com/r/ClockworkPi/) - Community for ClockworkPi modular handheld Linux kits (`uConsole`, `DevTerm`, `GameShell`), CM4/CM5 upgrades, and SDR/LoRa/GPS expansion mods.
- [r/cyberDeck](https://www.reddit.com/r/cyberDeck/) - Flagship Reddit community dedicated to DIY cyberdeck builds, ruggedized and handheld Linux terminals, HMD setups, and custom enclosures.
- [r/CyberdeckBuild](https://www.reddit.com/r/CyberdeckBuild/) - Builder-focused cyberdeck community for designing custom cases, inputs, displays, and wiring, sharing work-in-progress prototypes, and getting first-build advice.
- [r/ErgoMobileComputers](https://www.reddit.com/r/ErgoMobileComputers/) - Ergonomic portable and travel computing setups combining compact split keyboards, tenting mounts, and mobile displays.
- [r/framework](https://www.reddit.com/r/framework/) - Community for Framework Laptops, standalone Mainboard cyberdeck and handheld conversions, 3D-printed enclosures, and custom Expansion Cards.
- [r/GPDPocket](https://www.reddit.com/r/GPDPocket/) - Pocket-sized x86/Linux micro-laptops (`GPD Pocket`, `MicroPC`) and hardware/OS modifications.
- [r/hpcalc](https://www.reddit.com/r/hpcalc/) - Classic and modern HP RPN programmable calculators, open hardware/firmware projects, and pocket technical computing.
- [r/PinePhoneOfficial](https://www.reddit.com/r/PinePhoneOfficial/) - Mainline Linux mobile devices (`PinePhone`), `I2C` pogo-pin physical keyboard cases, and custom backplate expansions.
- [r/sffpc](https://www.reddit.com/r/sffpc/) - Ultra-compact Small Form Factor x86 PC builds, DC-ATX/PicoPSU power conversion, and dense thermal packaging.
- [r/thinkpad](https://www.reddit.com/r/thinkpad/) - ThinkPad hardware modding community covering classic T61/X61 keyboard and motherboard retrofits, screen upgrades, and salvaged-part projects.
- [r/umpc](https://www.reddit.com/r/umpc/) - Ultra-Mobile PCs, palmtops, pocket laptops, and DIY micro-laptop builds bridging handhelds and full desktop operating systems.
- [r/writerDeck](https://www.reddit.com/r/writerDeck/) - Single-purpose, distraction-free portable writing computers ("cyberdecks built for writing"), DIY e-paper/RLCD builds, and minimalist writing software.

</details>

<details>
<summary><h4 id="single-board-computers-microcontrollers-and-fpgas">Single-Board Computers, Microcontrollers, and FPGAs</h4></summary>

- [r/adafruit](https://www.reddit.com/r/adafruit/) - Open-source breakout boards, compact TFT/OLED/e-ink displays, `Feather`/RP2040 controllers, and CircuitPython hardware.
- [r/beneater](https://www.reddit.com/r/beneater/) - Community builds around Ben Eater's breadboard 8-bit and `6502` computers, discrete `VGA` cards, and bus logic.
- [r/embedded](https://www.reddit.com/r/embedded/) - Embedded systems engineering, board bring-up, real-time firmware, and hardware bus debugging (`I2C`, `SPI`, `UART`, `JTAG`).
- [r/esp32](https://www.reddit.com/r/esp32/) - ESP32-series wireless microcontroller builds, ultra-low-power pocket terminals, and Wi-Fi/BLE/LoRa peripherals.
- [r/FPGA](https://www.reddit.com/r/FPGA/) - FPGA and CPLD programmable logic design (`Verilog`/`VHDL`), custom high-speed LVDS/DPI display bridges, and open SoC cores.
- [r/fpgagaming](https://www.reddit.com/r/fpgagaming/) - FPGA hardware recreation of classic computers and consoles (`MiSTer`, `Analogue Pocket`, and open cores).
- [r/homebrewcomputer](https://www.reddit.com/r/homebrewcomputer/) - Scratch-built computers, custom CPU/SBC architectures, buses, and DIY hardware terminals.
- [r/microcontrollers](https://www.reddit.com/r/microcontrollers/) - Bare-metal microcontroller programming, board bring-up, and peripheral interfacing (`ARM`, `AVR`, `RISC-V`, `PIC`).
- [r/MiniPCs](https://www.reddit.com/r/MiniPCs/) - Compact x86 and ARM mini-PC systems (`N100`, Ryzen, NUC) frequently decased as high-performance cyberdeck mainboards.
- [r/MiSTerFPGA](https://www.reddit.com/r/MiSTerFPGA/) - `DE10-Nano` open-source FPGA computer and console builds, I/O expansion boards, and custom enclosures.
- [r/RASPBERRY_PI_PROJECTS](https://www.reddit.com/r/RASPBERRY_PI_PROJECTS/) - Showcase and troubleshooting community for Raspberry Pi SBC and Pico hardware projects, including portable Linux terminals and rugged case decks.
- [r/raspberryDIY](https://www.reddit.com/r/raspberryDIY/) - DIY Raspberry Pi hardware projects, portable Linux terminals, GPIO sensor/display wiring, and custom cases.
- [r/raspberrypipico](https://www.reddit.com/r/raspberrypipico/) - RP2040 and RP2350 Raspberry Pi Pico builds, PIO state-machine protocol bridges, and custom USB HID/display controllers.
- [r/SBCs](https://www.reddit.com/r/SBCs/) - Vendor-neutral discussions covering single-board computers (Raspberry Pi, Radxa, Orange Pi, LattePanda, RISC-V boards) and Linux distro support.
- [r/stm32](https://www.reddit.com/r/stm32/) - `STM32` ARM Cortex-M microcontroller PCB design, `USB`/display/DMA peripherals, and bare-metal/RTOS firmware.

</details>

<details>
<summary><h4 id="displays-keyboards-and-input-devices">Displays, Keyboards, and Input Devices</h4></summary>

- [r/customcontrollers](https://www.reddit.com/r/customcontrollers/) - Custom-wired, modified, and scratch-built gamepads, thumb controllers, and ergonomic input shells.
- [r/CustomKeyboards](https://www.reddit.com/r/CustomKeyboards/) - Custom mechanical keyboard case machining, gasket/plate mounting systems, keycaps, and PCB builds.
- [r/DIYGamingMice](https://www.reddit.com/r/DIYGamingMice/) - 3D-printed mouse shells, wireless sensor PCB conversions, and compact custom pointing hardware.
- [r/eink](https://www.reddit.com/r/eink/) - E-paper displays, DIY e-ink monitors and tablets, driver boards, and ultra-low-power portable screens.
- [r/ErgoMechKeyboards](https://www.reddit.com/r/ErgoMechKeyboards/) - Custom compact, split, and ergonomic mechanical keyboards (`QMK`/`ZMK`/`KMK`), PCB design, and integrated trackballs, TrackPoints, and trackpads.
- [r/HandwiredKeyboards](https://www.reddit.com/r/HandwiredKeyboards/) - Diode-matrix handwiring guides, microcontroller pinouts, and custom PCB-free keyboard builds.
- [r/HotasDIY](https://www.reddit.com/r/HotasDIY/) - Scratch-built flight sticks, throttles, Hall-effect gimbals, button boxes, and USB HID control panels.
- [r/KerbalControllers](https://www.reddit.com/r/KerbalControllers/) - Custom physical control consoles built with toggle switches, annunciators, displays, joysticks, and USB HID firmware.
- [r/MouseModding](https://www.reddit.com/r/MouseModding/) - Custom mouse shell modifications, weight reduction, microswitch and encoder swaps, and wireless sensor mods.
- [r/olkb](https://www.reddit.com/r/olkb/) - Ortholinear and compact grid-layout mechanical keyboards popular in tight cyberdeck enclosures.
- [r/PeripheralDesign](https://www.reddit.com/r/PeripheralDesign/) - Experimental custom input devices, thumb keyboards, controllers, joysticks, and rotary/encoder interfaces.
- [r/ploopy](https://www.reddit.com/r/ploopy/) - Open-source, 3D-printed `QMK`-powered trackballs, trackpads, rotary knobs, and DIY pointing peripherals.
- [r/Reflective_LCD](https://www.reddit.com/r/Reflective_LCD/) - Sunlight-readable, ultra-low-power Reflective LCD (RLCD) panels and frontlit portable displays.
- [r/Simpits](https://www.reddit.com/r/Simpits/) - DIY hardware cockpit panels, multi-function displays (MFDs), button boxes, and physical switch/encoder enclosures.
- [r/SimRacingHardware](https://www.reddit.com/r/SimRacingHardware/) - DIY force-feedback controllers, load-cell inputs, button boxes, and external USB telemetry dashboard displays.
- [r/SteamControllerMods](https://www.reddit.com/r/SteamControllerMods/) - Custom Steam Controller hardware mods, 3D-printed shells, trackpad and thumbstick hacks, and custom firmware.
- [r/switchmodders](https://www.reddit.com/r/switchmodders/) - Mechanical keyboard switch modding ("frankenswitches", spring swaps, stem tuning, and low-profile/tactile customization).
- [r/Trackballs](https://www.reddit.com/r/Trackballs/) - DIY, open-source, and modified optical/bearing trackball pointing devices frequently embedded in cyberdecks.
- [r/TrackPoint_Builders](https://www.reddit.com/r/TrackPoint_Builders/) - Custom keyboard and portable computer builds integrating ThinkPad-style TrackPoint pointing modules.

</details>

<details>
<summary><h4 id="electronics-pcb-design-reverse-engineering-and-repair">Electronics, PCB Design, Reverse Engineering, and Repair</h4></summary>

- [r/AskElectronics](https://www.reddit.com/r/AskElectronics/) - Component-level circuit design, schematic review, connector and IC identification, and board-level repair.
- [r/breadboard](https://www.reddit.com/r/breadboard/) - Solderless breadboard circuit prototyping, discrete logic layouts, and benchtop hardware bring-up.
- [r/CarHacking](https://www.reddit.com/r/CarHacking/) - Automotive CAN bus reverse engineering, OBD2 protocol sniffing, and embedded ECU/infotainment hardware hacking.
- [r/CustomCables](https://www.reddit.com/r/CustomCables/) - Custom-built sleeved and coiled USB, keyboard, aviator/LEMO, and internal power cables.
- [r/deadbug](https://www.reddit.com/r/deadbug/) - Freeform point-to-point ("dead-bug") brass-rod and bare-wire electronic circuit sculptures built without PCBs.
- [r/digitalelectronics](https://www.reddit.com/r/digitalelectronics/) - Digital logic gates, flip-flops, counters, bus address decoding, state machines, and discrete IC design.
- [r/DIY_tech](https://www.reddit.com/r/DIY_tech/) - DIY electronics projects, microcontroller gadgets, and custom desktop and portable tech builds.
- [r/diyelectronics](https://www.reddit.com/r/diyelectronics/) - Practical DIY circuit design, voltage regulation, level shifting, and peripheral and sensor wiring.
- [r/electronic_circuits](https://www.reddit.com/r/electronic_circuits/) - Analog and digital circuit schematics, signal conditioning, voltage regulation, and component selection.
- [r/ElectronicsRepair](https://www.reddit.com/r/ElectronicsRepair/) - Component-level electronics diagnostics, board rework, schematic tracing, and dead-hardware repair.
- [r/hardwarehacking](https://www.reddit.com/r/hardwarehacking/) - Probing `UART`/`JTAG`/`SPI`/`SWD` debug interfaces, extracting flash firmware, sniffing buses, and repurposing commercial electronics.
- [r/KiCad](https://www.reddit.com/r/KiCad/) - Open-source schematic capture, multi-layer PCB layout, custom footprints, and 3D STEP export for enclosure CAD fitment.
- [r/LiDAR](https://www.reddit.com/r/LiDAR/) - Time-of-flight and laser LiDAR sensors, point-cloud scanning, and portable mapping/robotics integration.
- [r/nicechips](https://www.reddit.com/r/nicechips/) - Curated discoveries of useful integrated circuits, including USB-PD controllers, power muxes, protocol bridges, and sensors.
- [r/PCB](https://www.reddit.com/r/PCB/) - Printed circuit board stackups, routing and DRC troubleshooting, fabrication specs, and SMD assembly.
- [r/PCSleeving](https://www.reddit.com/r/PCSleeving/) - Custom-crimped and sleeved PSU, USB, and internal power/data wiring harnesses for tight enclosures.
- [r/PrintedCircuitBoard](https://www.reddit.com/r/PrintedCircuitBoard/) - Schematic capture and custom PCB layout design and reviews (KiCad, adapter boards, and carrier PCBs).
- [r/ReverseEngineering](https://www.reddit.com/r/ReverseEngineering/) - Hardware, firmware, and communication protocol reverse engineering, binary analysis, and undocumented device teardown.
- [r/righttorepair](https://www.reddit.com/r/righttorepair/) - Repairable hardware advocacy, schematic and spare-part availability, and independent device repair resources.
- [r/soldering](https://www.reddit.com/r/soldering/) - Practical SMD and through-hole soldering, hot-air rework, drag soldering, microsoldering, flux, and iron tooling.

</details>

<details>
<summary><h4 id="power-batteries-usb-c-and-off-grid-energy">Power, Batteries, USB-C, and Off-Grid Energy</h4></summary>

- [r/18650masterrace](https://www.reddit.com/r/18650masterrace/) - Custom lithium-ion (`18650`/`21700`) battery pack building, cell testing, spot welding, and BMS wiring.
- [r/batteries](https://www.reddit.com/r/batteries/) - LiPo, LiFePO4, and Li-ion battery chemistry, charging circuits, fuel gauges, BMS selection, and portable power safety.
- [r/diybattery](https://www.reddit.com/r/diybattery/) - Custom Li-ion and `LiFePO4` battery pack assembly, BMS wiring, cell spot welding, and portable DC power.
- [r/diySolar](https://www.reddit.com/r/diySolar/) - Off-grid solar panels, MPPT charge controllers, and field-rechargeable portable battery systems.
- [r/EEPowerElectronics](https://www.reddit.com/r/EEPowerElectronics/) - DC-DC buck/boost converters, power path topologies, magnetics, layout thermal design, and voltage regulation.
- [r/LiFePO4](https://www.reddit.com/r/LiFePO4/) - High-cycle `LiFePO4` cells, BMS selection and wiring, and ruggedized portable power-box builds.
- [r/OffGrid](https://www.reddit.com/r/OffGrid/) - Off-grid DC power, solar and battery systems, and standalone field-deployed infrastructure.
- [r/SolarDIY](https://www.reddit.com/r/SolarDIY/) - Hands-on DIY solar charging setups, portable field power stations, and off-grid DC distribution wiring.
- [r/UsbCHardware](https://www.reddit.com/r/UsbCHardware/) - USB-C Power Delivery chargers, PD sink/trigger modules, cables, hubs, and DisplayPort Alt Mode hardware.

</details>

<details>
<summary><h4 id="radio-wireless-and-field-hardware">Radio, Wireless, and Field Hardware</h4></summary>

- [r/amateurradio](https://www.reddit.com/r/amateurradio/) - Amateur radio transceivers, portable HF/VHF/UHF field kits, APRS and packet/digital modes, and antenna builds.
- [r/diydrones](https://www.reddit.com/r/diydrones/) - Custom UAV and FPV electronics, compact telemetry radios, battery power distribution, and carbon-fiber frames.
- [r/flipperhacks](https://www.reddit.com/r/flipperhacks/) - Portable sub-GHz, RFID/NFC, IR, and GPIO multi-tool hardware, custom expansion boards, and firmware development.
- [r/GlInet](https://www.reddit.com/r/GlInet/) - Pocket `OpenWrt` travel routers (`GL.iNet`), portable WireGuard/Wi-Fi bridges, and embedded field-networking modules.
- [r/hackrf](https://www.reddit.com/r/hackrf/) - HackRF One and PortaPack software-defined radio transceivers, firmware (`Mayhem`), and portable RF field rigs.
- [r/meshtastic](https://www.reddit.com/r/meshtastic/) - Off-grid LoRa mesh networking nodes, antennas, Linux `meshtasticd`/TUI setups, and field-comms cyberdeck integrations.
- [r/proxmark3](https://www.reddit.com/r/proxmark3/) - Proxmark3 RFID/NFC hardware research, custom HF/LF antennas, and portable battery-powered field setups.
- [r/pwnagotchi](https://www.reddit.com/r/pwnagotchi/) - DIY e-ink + Raspberry Pi Zero portable wireless auditing builds, battery backpacks, and custom pocket enclosures.
- [r/rfelectronics](https://www.reddit.com/r/rfelectronics/) - RF circuit design, PCB transmission lines, impedance matching, filters, LNAs, and custom antenna engineering.
- [r/RTLSDR](https://www.reddit.com/r/RTLSDR/) - Software-defined radio receivers, antenna design, EMI mitigation, and portable RF/spectrum-monitoring cyberdecks.

</details>

<details>
<summary><h4 id="cad-3d-scanning-and-3d-printing">CAD, 3D Scanning, and 3D Printing</h4></summary>

- [r/3DScanning](https://www.reddit.com/r/3DScanning/) - Photogrammetry and structured-light/laser 3D scanning for reverse-engineering existing device shells and enclosure CAD fitment.
- [r/AdditiveManufacturing](https://www.reddit.com/r/AdditiveManufacturing/) - Engineering 3D printing processes (FDM, SLA, SLS, MJF), functional polymers, and production part design.
- [r/cadquery](https://www.reddit.com/r/cadquery/) - Python code-CAD (`CadQuery` and `Build123d`) for scriptable parametric STEP enclosures, brackets, and keycaps.
- [r/FreeCAD](https://www.reddit.com/r/FreeCAD/) - Open-source parametric 3D CAD/CAM modeling for custom enclosures, mounting brackets, and multi-part STEP assemblies.
- [r/functionalprint](https://www.reddit.com/r/functionalprint/) - Mechanical 3D-printed enclosures, hinges, panel-mount brackets, and structural hardware parts.
- [r/gridfinity](https://www.reddit.com/r/gridfinity/) - Modular open-source 3D-printed grid organizers, rugged case inserts, and electronics bench/field-kit storage.
- [r/HueForge](https://www.reddit.com/r/HueForge/) - Filament-painting multicolor 3D printing for custom backlit panels, textured faceplates, and enclosure badges.
- [r/Inkscape](https://www.reddit.com/r/Inkscape/) - Open-source vector graphics editor widely used for laser-cut cyberdeck panels, SVG faceplates, and PCB silkscreens.
- [r/openscad](https://www.reddit.com/r/openscad/) - Script-based parametric 3D CAD modeling popular for customizable 3D-printed enclosures, mounts, and brackets.
- [r/photogrammetry](https://www.reddit.com/r/photogrammetry/) - Camera-based 3D surface reconstruction for capturing existing hardware contours and modeling form-fitting shells.
- [r/resinprinting](https://www.reddit.com/r/resinprinting/) - High-detail `SLA`/`MSLA` resin 3D printing for custom keycaps, miniature bezels, gears, and precision housings.

</details>

<details>
<summary><h4 id="cnc-machining-laser-cutting-and-enclosure-fabrication">CNC, Machining, Laser Cutting, and Enclosure Fabrication</h4></summary>

- [r/3018CNC](https://www.reddit.com/r/3018CNC/) - Desktop 3018 CNC routers modified for home PCB isolation milling and acrylic, wood, and aluminum faceplates.
- [r/CNC](https://www.reddit.com/r/CNC/) - Computer numerical control milling, routing, CAM toolpaths, and precision enclosure and panel machining.
- [r/diycnc](https://www.reddit.com/r/diycnc/) - Scratch-built and open-source CNC routers and mills, motion controllers, and aluminum/PCB milling.
- [r/engineering](https://www.reddit.com/r/engineering/) - Multidisciplinary mechanical, electrical, thermal, and systems engineering design discussions.
- [r/hobbycnc](https://www.reddit.com/r/hobbycnc/) - Desktop and DIY CNC routers and mills for machining aluminum faceplates, bezels, heatsinks, and custom enclosures.
- [r/HobbyMachining](https://www.reddit.com/r/HobbyMachining/) - Home-shop manual and CNC milling, lathe turning, workholding, and custom metal and Delrin part fabrication.
- [r/hwstartups](https://www.reddit.com/r/hwstartups/) - Hardware prototyping, enclosure and PCB design-for-manufacturing (DFM), component sourcing, and small-batch production.
- [r/IndustrialDesign](https://www.reddit.com/r/IndustrialDesign/) - Hardware ergonomics, enclosure styling, CMF (color, material, finish), and physical product prototyping.
- [r/InjectionMolding](https://www.reddit.com/r/InjectionMolding/) - Benchtop and production plastic injection molding, mold tooling design, and custom enclosure manufacturing.
- [r/lasercutting](https://www.reddit.com/r/lasercutting/) - CO2, diode, and fiber laser cutting and engraving for acrylic, wood, and anodized metal cyberdeck panels and bezels.
- [r/machining](https://www.reddit.com/r/machining/) - Precision manual and CNC milling, lathe turning, metrology, tooling, and metal/plastic part fabrication.
- [r/Machinists](https://www.reddit.com/r/Machinists/) - Precision milling, lathe turning, fixturing, tight-tolerance metrology, and custom metal and plastic work.
- [r/manufacturing](https://www.reddit.com/r/manufacturing/) - Hardware production processes, DFM tolerances, CNC and sheet-metal fabrication sourcing, and assembly.
- [r/MetalFabrication](https://www.reddit.com/r/MetalFabrication/) - Structural and custom sheet/plate metal cutting, bending, welding, and chassis fabrication.
- [r/metalworking](https://www.reddit.com/r/metalworking/) - Sheet-metal forming, cutting, brazing, welding, and custom metal enclosure work.
- [r/mpcnc](https://www.reddit.com/r/mpcnc/) - Mostly Printed CNC (`MPCNC`) open-source 3D-printed routers for cutting enclosure panels, aluminum, and wood.
- [r/pcmods](https://www.reddit.com/r/pcmods/) - Custom computer case fabrication, scratch builds, panel cutouts, painting, and thermal/cooling modifications.
- [r/printnc](https://www.reddit.com/r/printnc/) - Open-source steel-frame DIY CNC mill capable of machining aluminum cyberdeck enclosures, plates, and heatsinks.

</details>

<details>
<summary><h4 id="handheld-and-console-modding">Handheld and Console Modding</h4></summary>

- [r/3DSMods](https://www.reddit.com/r/3DSMods/) - Nintendo 3DS hardware modifications, USB-C charging retrofits, video capture boards, shell swaps, and homebrew.
- [r/classicmods](https://www.reddit.com/r/classicmods/) - Hardware and UART/USB homebrew modifications for compact Linux-based mini and classic consoles.
- [r/consolemodding](https://www.reddit.com/r/consolemodding/) - Cross-platform game console hardware modifications, portabilizing, screen and USB-C retrofits, and custom shells.
- [r/consolerepair](https://www.reddit.com/r/consolerepair/) - Board-level console and handheld troubleshooting, microsoldering, trace repair, and display/connector replacement.
- [r/gameboymacro](https://www.reddit.com/r/gameboymacro/) - Converting damaged dual-screen Nintendo DS systems into custom single-screen `Game Boy Macro` portables.
- [r/gameboymods](https://www.reddit.com/r/gameboymods/) - Custom Game Boy hardware builds, IPS/OLED display retrofits, USB-C LiPo charging boards, and CNC/printed shells.
- [r/GamecubeHacks](https://www.reddit.com/r/GamecubeHacks/) - GameCube hardware modifications, optical-drive emulators, digital HDMI retrofits, and portable builds.
- [r/Handhelds](https://www.reddit.com/r/Handhelds/) - Portable handheld gaming and pocket computing hardware across retro and modern platforms.
- [r/ModdedSwitch](https://www.reddit.com/r/ModdedSwitch/) - Nintendo Switch hardware modding, modchips, microsoldering, thermal upgrades, and custom shells.
- [r/ModRetro](https://www.reddit.com/r/ModRetro/) - Retro handheld hardware modding and open-friendly FPGA portable gaming builds.
- [r/ModRetroChromatic](https://www.reddit.com/r/ModRetroChromatic/) - ModRetro Chromatic FPGA handheld hardware, magnesium/sapphire shell builds, and open firmware/cartridge mods.
- [r/NxSwitchModding](https://www.reddit.com/r/NxSwitchModding/) - Nintendo Switch hardware modifications, custom firmware, and Linux/Ubuntu/Android handheld setups.
- [r/RetroPie](https://www.reddit.com/r/RetroPie/) - Raspberry Pi portable and console emulation builds, GPIO button matrices, and small SPI/DPI/HDMI screen configuration.
- [r/SBCGaming](https://www.reddit.com/r/SBCGaming/) - Handheld gaming single-board computers, Linux/Android pocket consoles, custom firmware, and portable hardware teardowns.
- [r/SteamDeckModded](https://www.reddit.com/r/SteamDeckModded/) - Steam Deck hardware modifications, custom shells, cooling and battery upgrades, and handheld/cyberdeck conversions.
- [r/XboxModding](https://www.reddit.com/r/XboxModding/) - Xbox console hardware modding, custom enclosures, display/port retrofits, board mods, and homebrew software setups.

</details>

<details>
<summary><h4 id="watches-wearables-and-edc-modding">Watches, Wearables, and EDC Modding</h4></summary>

- [r/casiomods](https://www.reddit.com/r/casiomods/) - Custom Casio watch builds, display color filters and polarizer inversions, hydromods, and case/module modifications.
- [r/casioroyale](https://www.reddit.com/r/casioroyale/) - Modding the Casio AE-1200 "Casio Royale" world-timer watch with custom machined cases, faceplates, LED swaps, and LCD filters.
- [r/f91w](https://www.reddit.com/r/f91w/) - Casio F-91W modifications, open-source replacement PCBs (such as `Sensor Watch`), backlight upgrades, and custom cases.
- [r/gshockmodification](https://www.reddit.com/r/gshockmodification/) - Custom G-Shock and Casioak bezel/case conversions, module swaps, and negative/filter LCD modifications.
- [r/SAKmod](https://www.reddit.com/r/SAKmod/) - Custom Swiss Army Knife and compact EDC multi-tool machining, custom titanium/G10 scales, and tool-layer mods.
- [r/watchmodding](https://www.reddit.com/r/watchmodding/) - Custom wristwatch building, case and dial fabrication, and quartz/digital/mechanical module modifications.
- [r/wearables](https://www.reddit.com/r/wearables/) - Wearable electronics, wrist- and head-mounted computing, and body-worn displays, sensors, and power systems.

</details>

<details>
<summary><h4 id="diy-audio-synthesizers-and-portable-media-players">DIY Audio, Synthesizers, and Portable Media Players</h4></summary>

- [r/audiorepair](https://www.reddit.com/r/audiorepair/) - Component-level diagnostics, recapping, and board repair for amplifiers, DACs, and portable audio hardware.
- [r/CircuitBending](https://www.reddit.com/r/CircuitBending/) - Hardware-hacking and rewiring synths, audio toys, and video gear with custom switches, potentiometers, and patch bays.
- [r/DigitalAudioPlayer](https://www.reddit.com/r/DigitalAudioPlayer/) - Dedicated offline portable digital audio players (DAPs), custom firmware, and pocket media hardware.
- [r/diyaudio](https://www.reddit.com/r/diyaudio/) - DIY audio amplifiers, DACs, DSP crossovers, circuit schematics, and compact speaker builds.
- [r/DIYAudioCables](https://www.reddit.com/r/DIYAudioCables/) - Custom-soldered and sleeved TRS/TRRS, XLR, IEM, and shielded audio and interconnect cables.
- [r/diypedals](https://www.reddit.com/r/diypedals/) - DIY audio effects pedals, analog/DSP signal circuits, die-cast enclosure drilling, and front-panel graphics.
- [r/diysound](https://www.reddit.com/r/diysound/) - Compact speaker drivers, miniature acoustic enclosures, crossover circuits, and Class-D amplifier builds.
- [r/DIYSpeakers](https://www.reddit.com/r/DIYSpeakers/) - Custom speaker driver selection, compact acoustic enclosure design, and DIY loudspeaker fabrication.
- [r/headphonemods](https://www.reddit.com/r/headphonemods/) - Custom headphone and IEM cabling, driver and enclosure modifications, detachable jack retrofits, and portable audio.
- [r/iPodHacks](https://www.reddit.com/r/iPodHacks/) - Hardware and firmware hacks, flash storage and battery upgrades, and custom housings for classic iPods.
- [r/Modded_iPods](https://www.reddit.com/r/Modded_iPods/) - Flash-storage (`iFlash`), high-capacity LiPo battery, USB-C, Bluetooth, and Taptic hardware mods for classic iPods.
- [r/modular](https://www.reddit.com/r/modular/) - Modular synthesizer hardware, Eurorack power and bus cases, and patchable tactile control interfaces.
- [r/rockbox](https://www.reddit.com/r/rockbox/) - Open-source `Rockbox` firmware customization and hardware support for standalone portable audio players.
- [r/synthdiy](https://www.reddit.com/r/synthdiy/) - DIY analog and digital synthesizers, Eurorack modules, audio DSP circuits, and custom front-panel fabrication.

</details>

<details>
<summary><h4 id="retro-computing-and-vintage-hardware">Retro Computing and Vintage Hardware</h4></summary>

- [r/OldHandhelds](https://www.reddit.com/r/OldHandhelds/) - Classic palmtops, PDAs, pocket computers, and retro handheld Linux/DOS rigs.
- [r/OldTech](https://www.reddit.com/r/OldTech/) - Repurposing, repairing, and showcasing older consumer computers, handhelds, and legacy gadgets.
- [r/retrobattlestations](https://www.reddit.com/r/retrobattlestations/) - Vintage portable computers, luggables, serial terminals, and working retro hardware restorations.
- [r/retrogamedev](https://www.reddit.com/r/retrogamedev/) - Low-level assembly and C development targeting classic 8-bit/16-bit computers and handheld hardware.
- [r/sleeperbattlestations](https://www.reddit.com/r/sleeperbattlestations/) - Modern PCs and SBCs stealth-mounted inside vintage beige towers, luggables, and retro computer chassis.
- [r/VintageComputers](https://www.reddit.com/r/VintageComputers/) - Restoring, repairing, and interfacing classic personal computers, portable luggables, and serial terminals.
- [r/vintagecomputing](https://www.reddit.com/r/vintagecomputing/) - Retro computer architectures, vintage OS and software setups, and working hardware preservation.
- [r/VintageElectronics](https://www.reddit.com/r/VintageElectronics/) - Teardowns, schematics, and restoration of classic solid-state, CRT, test-gear, and RF electronics.
- [r/vintagetech](https://www.reddit.com/r/vintagetech/) - Classic portable electronics, cassette and CRT hardware, and retro computing devices.

</details>

<details>
<summary><h4 id="linux-firmware-cli-and-open-source-software">Linux, Firmware, CLI, and Open-Source Software</h4></summary>

- [r/androidafterlife](https://www.reddit.com/r/androidafterlife/) - Repurposing old Android phones and tablets into dedicated Linux terminals, hardware dashboards, and micro-servers.
- [r/commandline](https://www.reddit.com/r/commandline/) - Terminal UI (`TUI`) applications, shell utilities, `tmux` workflows, and keyboard-driven CLI setups suited to compact screens.
- [r/embeddedlinux](https://www.reddit.com/r/embeddedlinux/) - Custom Yocto and Buildroot Linux images, U-Boot bootloaders, DeviceTree configuration, and kernel driver bring-up.
- [r/fdroid](https://www.reddit.com/r/fdroid/) - `F-Droid` open-source Android app repository for offline and Google-free devices (`Termux`, `Kiwix`, `Meshtastic`).
- [r/foss](https://www.reddit.com/r/foss/) - Free and open-source software tools, ecosystems, licenses, and self-sovereign computing.
- [r/fossdroid](https://www.reddit.com/r/fossdroid/) - Free and open-source Android applications and workflows for repurposed phones, tablets, and handhelds.
- [r/freesoftware](https://www.reddit.com/r/freesoftware/) - Libre/free software, copyleft ecosystems, and user-controllable computing.
- [r/libreboot](https://www.reddit.com/r/libreboot/) - Open-source `Libreboot` and `Coreboot` boot firmware replacing proprietary BIOS/UEFI on ThinkPads and x86 boards.
- [r/linuxhardware](https://www.reddit.com/r/linuxhardware/) - Linux kernel compatibility, driver support, and Linux-friendly laptops, SBCs, Wi-Fi cards, and peripherals.
- [r/opensource](https://www.reddit.com/r/opensource/) - Open-source software and hardware releases, tools, and developer discussions.
- [r/opensourcealternative](https://www.reddit.com/r/opensourcealternative/) - Open-source replacements for proprietary desktop, embedded, CAD, and developer software.
- [r/OsmAnd](https://www.reddit.com/r/OsmAnd/) - Offline OpenStreetMap vector mapping, topographic maps, and `GPX` navigation for off-grid field devices.
- [r/PrivacyGuides](https://www.reddit.com/r/PrivacyGuides/) - Hardened operating systems, encryption, offline-first software, and secure communications guides.
- [r/suckless](https://www.reddit.com/r/suckless/) - Ultra-minimalist, low-RAM C window managers (`dwm`), terminals (`st`), and utilities suited to resource-constrained cyberdecks.

</details>

<details>
<summary><h4 id="self-hosting-homelabs-storage-and-local-ai">Self-Hosting, Homelabs, Storage, and Local AI</h4></summary>

- [r/AIProgrammingHardware](https://www.reddit.com/r/AIProgrammingHardware/) - Local AI inference hardware, compact high-VRAM compute nodes, and custom workstation/edge builds.
- [r/DataHoarder](https://www.reddit.com/r/DataHoarder/) - High-capacity local storage arrays, offline knowledge archives (`Kiwix`/ZIM), filesystems, and backup hardware.
- [r/HomeDataCenter](https://www.reddit.com/r/HomeDataCenter/) - High-density home server racks, enterprise storage and switching hardware, and power/airflow engineering.
- [r/homelab](https://www.reddit.com/r/homelab/) - Self-hosted servers, networking hardware, virtualization, and home lab infrastructure.
- [r/LowEndLocalAI](https://www.reddit.com/r/LowEndLocalAI/) - Running quantized local LLMs and on-device AI under real RAM, CPU, iGPU, SBC, or mobile hardware constraints.
- [r/minilab](https://www.reddit.com/r/minilab/) - Compact 10-inch and micro server racks, SBC and mini-PC clusters, and portable network lab builds.
- [r/selfhosted](https://www.reddit.com/r/selfhosted/) - Open-source self-hosted services and offline-capable software stacks for local and field-deployed servers.

</details>

</details>

<details>
<summary><h3 id="youtube-and-video-channels">YouTube and Video Channels</h3></summary>

_Hardware engineering, teardown, PCB layout, and DIY cyberdeck video channels._

- [Andreas Spiess (@AndreasSpiess)](https://www.youtube.com/@AndreasSpiess) - Practical tutorials and deep dives on `ESP32`, `LoRa`/Meshtastic, Raspberry Pi, low-power battery operation, sensors, and RF antennas.
- [Ben Eater (@BenEater)](https://www.youtube.com/@BenEater) - From-scratch hardware tutorials building breadboard 8-bit and `6502` computers, `VGA` video cards, and `SPI`/`USB`/serial interfaces at the logic-gate level.
- [bigclivedotcom (@bigclivedotcom)](https://www.youtube.com/@bigclivedotcom) - Component-level teardowns and hand-traced schematic reverse engineering of power modules, chargers, LED drivers, and consumer electronics.
- [Carl Bugeja (@CarlBugeja)](https://www.youtube.com/@CarlBugeja) - Experimental electronics engineering featuring flexible PCBs, planar PCB motors, miniature e-ink displays, and ultra-compact hardware design.
- [EEVblog (@EEVblog)](https://www.youtube.com/@EEVblog) - Electronics engineering fundamentals, PCB Design-for-Manufacture tutorials, test-equipment teardowns, and power/analog circuit design.
- [ElectroBOOM (@ElectroBOOM)](https://www.youtube.com/@ElectroBOOM) - Hands-on electrical engineering demonstrations covering power conversion, circuit protection, grounding, and failure modes.
- [Engineering Facts (@engineeringfacts)](https://www.youtube.com/@engineeringfacts) - Visual engineering explainers breaking down computer hardware internals, storage, displays, and mechanical/electrical systems.
- [GreatScott! (@greatscottlab)](https://www.youtube.com/@greatscottlab) - DIY electronics projects, Li-ion battery pack and BMS builds, DC-DC power circuits, and practical schematic/PCB tutorials.
- [Hackaday (@hackaday)](https://www.youtube.com/@hackaday) - Open-hardware project showcases, cyberdeck features, FPGA/reverse-engineering workshops, and Hackaday Supercon engineering talks.
- [iFixit (@iFixitYourself)](https://www.youtube.com/@iFixitYourself) - Detailed laptop, handheld, tablet, and smartphone hardware teardowns highlighting internal connectors, batteries, and repairability.
- [Jeff Geerling (@JeffGeerling)](https://www.youtube.com/@JeffGeerling) - Raspberry Pi, `CM4`/`CM5` carrier boards, ARM/RISC-V SBCs, PCIe hardware hacking, and compact mini-rack Linux builds.
- [N-O-D-E (@NODEtv)](https://www.youtube.com/@NODEtv) - DIY open-hardware and decentralized-tech video channel showcasing Raspberry Pi handheld Linux terminals (`Zero Terminal`), pocket servers, cyberpunk Casio F-91W "Data Runner" watch mods, and PCB/3D-print fabrication ([companion project archive](https://n-o-d-e.net/)).
- [Robert Feranec (@RobertFeranec)](https://www.youtube.com/@RobertFeranec) - Professional multi-layer PCB layout, high-speed signal integrity, `KiCad`/Altium tutorials, and custom keyboard and SBC board design.
- [Sean Hodgins (@SeanHodgins)](https://www.youtube.com/@SeanHodgins) - Open-source maker engineering covering custom PCBs, volumetric/OLED displays, wearable and handheld prototypes, and creative hardware builds.
- [stacksmashing (@stacksmashing)](https://www.youtube.com/@stacksmashing) - Hardware security and reverse engineering deep dives covering `JTAG`/`SWD` probing, fault injection, Ghidra firmware analysis, and handheld console hacking.
- [Strange Parts (@StrangeParts)](https://www.youtube.com/@StrangeParts) - Shenzhen electronics market tours, factory PCB/3D-printing walkthroughs, and custom smartphone and portable hardware modifications.

</details>

</details>

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
