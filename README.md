# Awesome Cyberdeck [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome cyberdeck builds, hardware components, enclosures, software, and community resources.

A **cyberdeck** is a custom-built, portable personal computer—often ruggedized, modular, or inspired by cyberpunk aesthetics—combining single-board computers, compact displays, mechanical keyboards, battery packs, and custom enclosures.

## Contents

- [Featured Builds](#featured-builds)
  - [Clamshell and Rugged Case Decks](#clamshell-and-rugged-case-decks)
  - [Handheld and Pocket Decks](#handheld-and-pocket-decks)
  - [Wearable and Modular Decks](#wearable-and-modular-decks)
- [Modular and Open-Hardware Laptops](#modular-and-open-hardware-laptops)
- [Hardware](#hardware)
  - [Single-Board Computers](#single-board-computers)
  - [Displays](#displays)
  - [Keyboards and Input](#keyboards-and-input)
  - [Power and Batteries](#power-and-batteries)
  - [Radio and Connectivity](#radio-and-connectivity)
- [Enclosures and Fabrication](#enclosures-and-fabrication)
- [Software and Operating Systems](#software-and-operating-systems)
- [Guides and Tutorials](#guides-and-tutorials)
- [Glossary and Acronyms](#glossary-and-acronyms)
  - [Input and Peripheral Bus Protocols](#input-and-peripheral-bus-protocols)
  - [Display Interfaces and Video Protocols](#display-interfaces-and-video-protocols)
  - [USB-C and Power Delivery Protocols](#usb-c-and-power-delivery-protocols)
  - [Hardware, Connectors, and Firmware Terms](#hardware-connectors-and-firmware-terms)
- [Communities](#communities)
  - [Forums](#forums)
  - [Reddit](#reddit)
  - [YouTube and Video Channels](#youtube-and-video-channels)
- [License](#license)

<details>
<summary><h2 id="featured-builds">Featured Builds</h2></summary>

_Complete DIY cyberdeck projects with build logs, schematics, bills of materials, or CAD files._

<details>
<summary><h3 id="clamshell-and-rugged-case-decks">Clamshell and Rugged Case Decks</h3></summary>

- [PinkPad](https://crafty.moe/pinkpad.htm) - Compact ~11-inch 3D-printed DIY clamshell laptop by `az4521` combining a Dell Vostro 5481/5485 motherboard, a ThinkPad X61 keyboard with TrackPoint ([custom USB controller](https://github.com/az4521/Pinkpad_Keyboard_Controller) / [OSH Park PCB](https://oshpark.com/shared_projects/3l395XbG)), a 10.4-inch LVDS display via a `PTN3460` eDP-to-LVDS bridge, and open `.stl`/`.skp` chassis files ([Hackaday feature](https://hackaday.com/2024/04/01/pinkpad-a-diy-laptop-you-must-print-in-pink/), [ThinkPads Forum thread](https://forum.thinkpads.com/viewtopic.php?t=133237)).

</details>

<details>
<summary><h3 id="handheld-and-pocket-decks">Handheld and Pocket Decks</h3></summary>

_Under construction._

</details>

<details>
<summary><h3 id="wearable-and-modular-decks">Wearable and Modular Decks</h3></summary>

_Under construction._

</details>

</details>

<details>
<summary><h2 id="modular-and-open-hardware-laptops">Modular and Open-Hardware Laptops</h2></summary>

_Repairable, modular, and open-source laptops whose documented mainboards, swappable modules, and CAD files bridge commercial laptops and DIY cyberdecks._

- [Framework Laptops](https://frame.work/) - Modular, repairable laptops (Framework Laptop 12, 13, and 16) featuring USB-C Expansion Cards, QMK-powered hot-swappable input modules, and standalone-capable x86 mainboards with [official CAD and pinout documentation](https://github.com/FrameworkComputer) popular in custom cyberdeck builds.
- [MNT Research Laptops](https://mntre.com/reform.html) - Fully open-source hardware Linux laptops (MNT Reform, 7-inch MNT Pocket Reform, and MNT Reform Next) built with swappable processor modules, mechanical keyboards, trackballs/trackpads, and publicly released KiCad schematics, firmware, and enclosure CAD files.

</details>

<details>
<summary><h2 id="hardware">Hardware</h2></summary>

_Core components commonly used when designing and assembling a cyberdeck._

<details>
<summary><h3 id="single-board-computers">Single-Board Computers</h3></summary>

_Under construction._

</details>

<details>
<summary><h3 id="displays">Displays</h3></summary>

_Under construction._

</details>

<details>
<summary><h3 id="keyboards-and-input">Keyboards and Input</h3></summary>

- [Framework Input Cover Controller](https://github.com/CRImier/framework_input_controller) - RP2040-based controller board for reusing a Framework Laptop palmrest (keyboard, backlight, touchpad, fingerprint sensor, and power button) over USB-C.
- [KeyboardWhiz](https://github.com/CRImier/KeyboardWhiz) - Open-source hardware helper and Python tooling for reverse-engineering salvaged laptop keyboard FPC pinouts and key matrices.
- [Pinkpad Keyboard Controller](https://github.com/az4521/Pinkpad_Keyboard_Controller) - Teensy LC-based USB controller schematics, firmware, and BOM created for the [PinkPad](https://crafty.moe/pinkpad.htm) (derived from [HDR's T61 controller](https://github.com/HDR/USB_Laptop_Keyboard_Controller) without a reset-generator IC, with a [ready-to-order OSH Park PCB](https://oshpark.com/shared_projects/3l395XbG)) to adapt ThinkPad X61/T61 40-pin FPC keyboards and TrackPoints.
- [Pinkpad ThinkPad T61/X61 Keyboard Controller PCB (OSH Park)](https://oshpark.com/shared_projects/3l395XbG) - Shared 2-layer OSH Park board (`teensy t61` by `az4521`, 17.9 × 35.7 mm) for ordering unpopulated PCBs of the [Pinkpad Keyboard Controller](https://github.com/az4521/Pinkpad_Keyboard_Controller).
- [USB Laptop Keyboard Controller (ThinkPad T61)](https://github.com/HDR/USB_Laptop_Keyboard_Controller) - Compact Teensy LC adapter board and BOM by HDR (miniaturized from `thedalles77`'s design with a `TLV810` reset generator and `BSS138` level shifters) for converting 40-pin FPC ThinkPad T61/X61 keyboards and TrackPoints to USB.

</details>

<details>
<summary><h3 id="power-and-batteries">Power and Batteries</h3></summary>

_Under construction._

</details>

<details>
<summary><h3 id="radio-and-connectivity">Radio and Connectivity</h3></summary>

_Under construction._

</details>

</details>

<details>
<summary><h2 id="enclosures-and-fabrication">Enclosures and Fabrication</h2></summary>

_Off-the-shelf cases, 3D-printable frames, mounting hardware, and CAD templates._

_Under construction._

</details>

<details>
<summary><h2 id="software-and-operating-systems">Software and Operating Systems</h2></summary>

_Lightweight Linux distributions, terminal user interfaces (TUIs), dashboards, and window managers tailored for small screens._

_Under construction._

</details>

<details>
<summary><h2 id="guides-and-tutorials">Guides and Tutorials</h2></summary>

_Reference articles covering display and input protocols, laptop part reuse, power budgeting, wiring, and assembly._

- [All About Laptop Display Reuse](https://hackaday.io/project/179868-all-about-laptop-display-reuse) - Reference database and guide to repurposing salvaged LVDS and eDP laptop panels, common pinouts, cables, and controller boards.
- [All About Laptop Keyboard Reuse](https://hackaday.io/project/166665-all-about-laptop-keyboard-reuse) - Theory and practical techniques for reverse-engineering diodeless laptop keyboard matrices and adapting FPC connectors.
- [All About USB-C](https://hackaday.com/series_of_posts/all-about-usb-c/) - Hackaday guide series covering USB-C Power Delivery (PD), CC resistor configurations, and high-speed differential interfaces.
- [Displays We Love Hacking](https://hackaday.com/series_of_posts/displays-we-love-hacking/) - Multi-part Hackaday guide to display interfaces commonly used in DIY builds, including HD44780, SPI/I2C, Parallel RGB (DPI), LVDS, eDP, HDMI, and MIPI DSI.
- [Human-Interfacing Devices: The Descriptor Heist](https://hackaday.com/2024/01/30/human-interfacing-devices-the-descriptor-heist/) - Introduction to USB, Bluetooth, and I2C HID fundamentals, report descriptors, and Linux HID debugging tools.
- [Human-Interfacing Devices: Packing For The Descriptor Heist](https://hackaday.com/2024/02/06/human-interfacing-devices-packing-for-the-descriptor-heist/) - Step-by-step guide to capturing and modifying existing HID report descriptors to build custom USB touchscreens and touchpads.
- [Human-Interfacing Devices: HID Over I2C](https://hackaday.com/2024/04/17/human-interfacing-devices-hid-over-i2c/) - Arya Voronova's guide to laptop touchpad communication protocols (I2C-HID vs. PS/2, raw I2C, and USB HID) and reusing salvaged trackpads with microcontrollers or Linux SBCs.
- [I2C For Hackers: The Basics](https://hackaday.com/2024/08/07/i2c-for-hackers-the-basics/) - Practical primer on wiring, addressing, pull-ups, and integrating I2C peripherals such as touchpads, displays, and GPIO expanders.
- [I2C For Hackers: Digging Deeper](https://hackaday.com/2024/09/05/i2c-for-hackers-digging-deeper/) - Follow-up guide covering register transfers, clock stretching, 7-bit vs. 8-bit datasheet addressing, and logic analyzer debugging.
- [N-O-D-E](https://n-o-d-e.net/) - Open-hardware project archive, zine, and build guides covering Raspberry Pi handheld Linux terminals (`Zero Terminal`), pocket servers, hardware pinout references, and cyberpunk Casio F-91W watch mods ([YouTube channel](https://www.youtube.com/@NODEtv)).
- [Pinkpad, A DIY Laptop You Must Print In Pink](https://hackaday.com/2024/04/01/pinkpad-a-diy-laptop-you-must-print-in-pink/) - Arya Voronova's Hackaday write-up on the [PinkPad](https://crafty.moe/pinkpad.htm) custom laptop build, including follow-up notes from creator `az4521` on battery pack reshaping, heatsink modification, and display backlight wiring.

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
<summary><h3 id="usb-c-and-power-delivery-protocols">USB-C and Power Delivery Protocols</h3></summary>

_Signaling and negotiation protocols over USB-C connectors used for power budgeting, battery charging, and external video._

- **CC Pins** (*Configuration Channel*) - Dedicated control wires inside a USB-C connector used to detect plug orientation, advertise 5V current capability via pull-up/pull-down resistors, and carry USB-PD negotiation messages.
- **USB-C Alt Mode** (*Alternate Mode*) - Negotiation protocol used to repurpose high-speed USB-C differential lanes for non-USB signals—most commonly DisplayPort video to portable monitors or head-mounted displays.
- **USB-PD** (*USB Power Delivery*) - Bidirectional power-negotiation protocol over USB-C `CC` lines used by chargers, power banks, and PD trigger boards to supply higher voltages (5V–20V+, and up to 48V in EPR) for SBCs and laptop mainboards.

</details>

<details>
<summary><h3 id="hardware-connectors-and-firmware-terms">Hardware, Connectors, and Firmware Terms</h3></summary>

_Core components, cabling, matrix signals, and software layers encountered when wiring and programming custom inputs or salvaged parts._

- **DeviceTree** (*DT / DTS / DTB*) - Declarative hardware description files used by the Linux kernel on ARM/RISC-V SBCs to bind non-discoverable buses and peripherals (such as `i2c-hid` touchpads or SPI screens) to kernel drivers.
- **EC** (*Embedded Controller*) - Always-on laptop mainboard microcontroller used to scan the internal keyboard matrix, handle power sequencing, monitor batteries, and control fans and status LEDs.
- **FFC / FPC** (*Flat Flexible Cable / Flexible Printed Circuit*) - Thin ribbon cables and fine-pitch ZIF connectors (commonly 0.5 mm–1.0 mm pitch) used to wire internal laptop keyboards, touchpads, and displays in compact enclosures.
- **GPIO** (*General-Purpose Input/Output*) - Software-configurable digital pins on an MCU or SBC used to wire buttons, status LEDs, peripheral reset (`RST`) lines, and hardware interrupts (`INT`).
- **KMK / QMK / ZMK** - Open-source keyboard firmwares used on custom controllers to scan key matrices and integrate trackpads, trackballs, or encoders over USB or Bluetooth LE (QMK in C, ZMK on Zephyr RTOS, and KMK in CircuitPython).
- **KSI / KSO** (*Keyboard Scan Input / Keyboard Scan Output*) - Row and column signal lines used to scan a diodeless salvaged laptop keyboard matrix from an EC or GPIO expander.
- **MCU** (*Microcontroller Unit*) - Compact single-chip processor (such as an RP2040, ESP32, or STM32) used for custom keyboards, protocol bridges (like I2C-HID to USB HID), and sensor/power co-processing.
- **SBC** (*Single-Board Computer*) - Complete Linux-capable computer on a single PCB (such as a Raspberry Pi, Orange Pi, or Radxa) used as the primary host system in most DIY cyberdecks.

</details>

</details>

<details>
<summary><h2 id="communities">Communities</h2></summary>

_Forums, subreddits, chat servers, blogs, and video channels dedicated to cyberdeck builders._

<details>
<summary><h3 id="forums">Forums</h3></summary>

- [ThinkPads Forum](https://forum.thinkpads.com/) - Long-running ThinkPad enthusiast community covering hardware modding, custom motherboard swaps, display and keyboard retrofits, and DIY laptop builds (including the [51nb and Other Modded ThinkPads](https://forum.thinkpads.com/viewforum.php?f=80) subforum).

</details>

<details>
<summary><h3 id="reddit">Reddit</h3></summary>

- [r/18650masterrace](https://www.reddit.com/r/18650masterrace/) - Custom lithium-ion (`18650`/`21700`) battery pack building, cell testing, spot welding, and BMS wiring.
- [r/amateurradio](https://www.reddit.com/r/amateurradio/) - Amateur radio transceivers, portable HF/VHF/UHF field kits, APRS and packet/digital modes, and antenna builds.
- [r/AskElectronics](https://www.reddit.com/r/AskElectronics/) - Component-level circuit design, schematic review, connector and IC identification, and board-level repair.
- [r/batteries](https://www.reddit.com/r/batteries/) - LiPo, LiFePO4, and Li-ion battery chemistry, charging circuits, fuel gauges, BMS selection, and portable power safety.
- [r/casiomods](https://www.reddit.com/r/casiomods/) - Custom Casio watch builds, display color filters and polarizer inversions, hydromods, and case/module modifications.
- [r/casioroyale](https://www.reddit.com/r/casioroyale/) - Modding the Casio AE-1200 "Casio Royale" world-timer watch with custom machined cases, faceplates, LED swaps, and LCD filters.
- [r/ClockworkPi](https://www.reddit.com/r/ClockworkPi/) - Community for ClockworkPi modular handheld Linux kits (`uConsole`, `DevTerm`, `GameShell`), CM4/CM5 upgrades, and SDR/LoRa/GPS expansion mods.
- [r/consolemodding](https://www.reddit.com/r/consolemodding/) - Cross-platform game console hardware modifications, portabilizing, screen and USB-C retrofits, and custom shells.
- [r/consolerepair](https://www.reddit.com/r/consolerepair/) - Board-level console and handheld troubleshooting, microsoldering, trace repair, and display/connector replacement.
- [r/customcontrollers](https://www.reddit.com/r/customcontrollers/) - Custom-wired, modified, and scratch-built gamepads, thumb controllers, and ergonomic input shells.
- [r/cyberDeck](https://www.reddit.com/r/cyberDeck/) - Flagship Reddit community dedicated to DIY cyberdeck builds, ruggedized and handheld Linux terminals, HMD setups, and custom enclosures.
- [r/CyberdeckBuild](https://www.reddit.com/r/CyberdeckBuild/) - Builder-focused cyberdeck community for designing custom cases, inputs, displays, and wiring, sharing work-in-progress prototypes, and getting first-build advice.
- [r/diyelectronics](https://www.reddit.com/r/diyelectronics/) - Practical DIY circuit design, voltage regulation, level shifting, and peripheral and sensor wiring.
- [r/eink](https://www.reddit.com/r/eink/) - E-paper displays, DIY e-ink monitors and tablets, driver boards, and ultra-low-power portable screens.
- [r/embedded](https://www.reddit.com/r/embedded/) - Embedded systems engineering, board bring-up, real-time firmware, and hardware bus debugging (`I2C`, `SPI`, `UART`, `JTAG`).
- [r/embeddedlinux](https://www.reddit.com/r/embeddedlinux/) - Custom Yocto and Buildroot Linux images, U-Boot bootloaders, DeviceTree configuration, and kernel driver bring-up.
- [r/ErgoMechKeyboards](https://www.reddit.com/r/ErgoMechKeyboards/) - Custom compact, split, and ergonomic mechanical keyboards (`QMK`/`ZMK`/`KMK`), PCB design, and integrated trackballs, TrackPoints, and trackpads.
- [r/ErgoMobileComputers](https://www.reddit.com/r/ErgoMobileComputers/) - Ergonomic portable and travel computing setups combining compact split keyboards, tenting mounts, and mobile displays.
- [r/esp32](https://www.reddit.com/r/esp32/) - ESP32-series wireless microcontroller builds, ultra-low-power pocket terminals, and Wi-Fi/BLE/LoRa peripherals.
- [r/f91w](https://www.reddit.com/r/f91w/) - Casio F-91W modifications, open-source replacement PCBs (such as `Sensor Watch`), backlight upgrades, and custom cases.
- [r/flipperhacks](https://www.reddit.com/r/flipperhacks/) - Portable sub-GHz, RFID/NFC, IR, and GPIO multi-tool hardware, custom expansion boards, and firmware development.
- [r/FPGA](https://www.reddit.com/r/FPGA/) - FPGA and CPLD programmable logic design (`Verilog`/`VHDL`), custom high-speed LVDS/DPI display bridges, and open SoC cores.
- [r/framework](https://www.reddit.com/r/framework/) - Community for Framework Laptops, standalone Mainboard cyberdeck and handheld conversions, 3D-printed enclosures, and custom Expansion Cards.
- [r/FreeCAD](https://www.reddit.com/r/FreeCAD/) - Open-source parametric 3D CAD/CAM modeling for custom enclosures, mounting brackets, and multi-part STEP assemblies.
- [r/functionalprint](https://www.reddit.com/r/functionalprint/) - Mechanical 3D-printed enclosures, hinges, panel-mount brackets, and structural hardware parts.
- [r/gameboymods](https://www.reddit.com/r/gameboymods/) - Custom Game Boy hardware builds, IPS/OLED display retrofits, USB-C LiPo charging boards, and CNC/printed shells.
- [r/GPDPocket](https://www.reddit.com/r/GPDPocket/) - Pocket-sized x86/Linux micro-laptops (`GPD Pocket`, `MicroPC`) and hardware/OS modifications.
- [r/gshockmodification](https://www.reddit.com/r/gshockmodification/) - Custom G-Shock and Casioak bezel/case conversions, module swaps, and negative/filter LCD modifications.
- [r/hackrf](https://www.reddit.com/r/hackrf/) - HackRF One and PortaPack software-defined radio transceivers, firmware (`Mayhem`), and portable RF field rigs.
- [r/HandwiredKeyboards](https://www.reddit.com/r/HandwiredKeyboards/) - Diode-matrix handwiring guides, microcontroller pinouts, and custom PCB-free keyboard builds.
- [r/hardwarehacking](https://www.reddit.com/r/hardwarehacking/) - Probing `UART`/`JTAG`/`SPI`/`SWD` debug interfaces, extracting flash firmware, sniffing buses, and repurposing commercial electronics.
- [r/hobbycnc](https://www.reddit.com/r/hobbycnc/) - Desktop and DIY CNC routers and mills for machining aluminum faceplates, bezels, heatsinks, and custom enclosures.
- [r/HobbyMachining](https://www.reddit.com/r/HobbyMachining/) - Home-shop manual and CNC milling, lathe turning, workholding, and custom metal and Delrin part fabrication.
- [r/homebrewcomputer](https://www.reddit.com/r/homebrewcomputer/) - Scratch-built computers, custom CPU/SBC architectures, buses, and DIY hardware terminals.
- [r/hwstartups](https://www.reddit.com/r/hwstartups/) - Hardware prototyping, enclosure and PCB design-for-manufacturing (DFM), component sourcing, and small-batch production.
- [r/KiCad](https://www.reddit.com/r/KiCad/) - Open-source schematic capture, multi-layer PCB layout, custom footprints, and 3D STEP export for enclosure CAD fitment.
- [r/lasercutting](https://www.reddit.com/r/lasercutting/) - CO2, diode, and fiber laser cutting and engraving for acrylic, wood, and anodized metal cyberdeck panels and bezels.
- [r/meshtastic](https://www.reddit.com/r/meshtastic/) - Off-grid LoRa mesh networking nodes, antennas, Linux `meshtasticd`/TUI setups, and field-comms cyberdeck integrations.
- [r/nicechips](https://www.reddit.com/r/nicechips/) - Curated discoveries of useful integrated circuits, including USB-PD controllers, power muxes, protocol bridges, and sensors.
- [r/OldHandhelds](https://www.reddit.com/r/OldHandhelds/) - Classic palmtops, PDAs, pocket computers, and retro handheld Linux/DOS rigs.
- [r/olkb](https://www.reddit.com/r/olkb/) - Ortholinear and compact grid-layout mechanical keyboards popular in tight cyberdeck enclosures.
- [r/PeripheralDesign](https://www.reddit.com/r/PeripheralDesign/) - Experimental custom input devices, thumb keyboards, controllers, joysticks, and rotary/encoder interfaces.
- [r/ploopy](https://www.reddit.com/r/ploopy/) - Open-source, 3D-printed `QMK`-powered trackballs, trackpads, rotary knobs, and DIY pointing peripherals.
- [r/PrintedCircuitBoard](https://www.reddit.com/r/PrintedCircuitBoard/) - Schematic capture and custom PCB layout design and reviews (KiCad, adapter boards, and carrier PCBs).
- [r/proxmark3](https://www.reddit.com/r/proxmark3/) - Proxmark3 RFID/NFC hardware research, custom HF/LF antennas, and portable battery-powered field setups.
- [r/pwnagotchi](https://www.reddit.com/r/pwnagotchi/) - DIY e-ink + Raspberry Pi Zero portable wireless auditing builds, battery backpacks, and custom pocket enclosures.
- [r/RASPBERRY_PI_PROJECTS](https://www.reddit.com/r/RASPBERRY_PI_PROJECTS/) - Showcase and troubleshooting community for Raspberry Pi SBC and Pico hardware projects, including portable Linux terminals and rugged case decks.
- [r/raspberrypipico](https://www.reddit.com/r/raspberrypipico/) - RP2040 and RP2350 Raspberry Pi Pico builds, PIO state-machine protocol bridges, and custom USB HID/display controllers.
- [r/Reflective_LCD](https://www.reddit.com/r/Reflective_LCD/) - Sunlight-readable, ultra-low-power Reflective LCD (RLCD) panels and frontlit portable displays.
- [r/retrobattlestations](https://www.reddit.com/r/retrobattlestations/) - Vintage portable computers, luggables, serial terminals, and working retro hardware restorations.
- [r/ReverseEngineering](https://www.reddit.com/r/ReverseEngineering/) - Hardware, firmware, and communication protocol reverse engineering, binary analysis, and undocumented device teardown.
- [r/rfelectronics](https://www.reddit.com/r/rfelectronics/) - RF circuit design, PCB transmission lines, impedance matching, filters, LNAs, and custom antenna engineering.
- [r/RTLSDR](https://www.reddit.com/r/RTLSDR/) - Software-defined radio receivers, antenna design, EMI mitigation, and portable RF/spectrum-monitoring cyberdecks.
- [r/SBCGaming](https://www.reddit.com/r/SBCGaming/) - Handheld gaming single-board computers, Linux/Android pocket consoles, custom firmware, and portable hardware teardowns.
- [r/SBCs](https://www.reddit.com/r/SBCs/) - Vendor-neutral discussions covering single-board computers (Raspberry Pi, Radxa, Orange Pi, LattePanda, RISC-V boards) and Linux distro support.
- [r/sffpc](https://www.reddit.com/r/sffpc/) - Ultra-compact Small Form Factor x86 PC builds, DC-ATX/PicoPSU power conversion, and dense thermal packaging.
- [r/SteamControllerMods](https://www.reddit.com/r/SteamControllerMods/) - Custom Steam Controller hardware mods, 3D-printed shells, trackpad and thumbstick hacks, and custom firmware.
- [r/SteamDeckModded](https://www.reddit.com/r/SteamDeckModded/) - Steam Deck hardware modifications, custom shells, cooling and battery upgrades, and handheld/cyberdeck conversions.
- [r/switchmodders](https://www.reddit.com/r/switchmodders/) - Mechanical keyboard switch modding ("frankenswitches", spring swaps, stem tuning, and low-profile/tactile customization).
- [r/thinkpad](https://www.reddit.com/r/thinkpad/) - ThinkPad hardware modding community covering classic T61/X61 keyboard and motherboard retrofits, screen upgrades, and salvaged-part projects.
- [r/Trackballs](https://www.reddit.com/r/Trackballs/) - DIY, open-source, and modified optical/bearing trackball pointing devices frequently embedded in cyberdecks.
- [r/TrackPoint_Builders](https://www.reddit.com/r/TrackPoint_Builders/) - Custom keyboard and portable computer builds integrating ThinkPad-style TrackPoint pointing modules.
- [r/umpc](https://www.reddit.com/r/umpc/) - Ultra-Mobile PCs, palmtops, pocket laptops, and DIY micro-laptop builds bridging handhelds and full desktop operating systems.
- [r/UsbCHardware](https://www.reddit.com/r/UsbCHardware/) - USB-C Power Delivery chargers, PD sink/trigger modules, cables, hubs, and DisplayPort Alt Mode hardware.
- [r/watchmodding](https://www.reddit.com/r/watchmodding/) - Custom wristwatch building, case and dial fabrication, and quartz/digital/mechanical module modifications.
- [r/wearables](https://www.reddit.com/r/wearables/) - Wearable electronics, wrist- and head-mounted computing, and body-worn displays, sensors, and power systems.
- [r/writerDeck](https://www.reddit.com/r/writerDeck/) - Single-purpose, distraction-free portable writing computers ("cyberdecks built for writing"), DIY e-paper/RLCD builds, and minimalist writing software.
- [r/XboxModding](https://www.reddit.com/r/XboxModding/) - Xbox console hardware modding, custom enclosures, display/port retrofits, board mods, and homebrew software setups.

</details>

<details>
<summary><h3 id="youtube-and-video-channels">YouTube and Video Channels</h3></summary>

- [N-O-D-E (@NODEtv)](https://www.youtube.com/@NODEtv) - DIY open-hardware and decentralized-tech video channel showcasing Raspberry Pi handheld Linux terminals (`Zero Terminal`), pocket servers, cyberpunk Casio F-91W "Data Runner" watch mods, and PCB/3D-print fabrication ([companion project archive](https://n-o-d-e.net/)).

</details>

</details>

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).