# ECU S2: a new main controller for the VanMoof S2

I'm Edy Grigore, an Electrical Engineering student at the University of Twente
and a freelance electrical engineer for Segreto E-Bikes NL, a two-person e-bike
start-up. This is the board I designed to keep the VanMoof S2 on the road after
VanMoof's bankruptcy. It's a new main controller that runs the bike's original
display, lights, buttons, speaker and kick lock, and works with a standard
e-bike motor controller instead of VanMoof's own electronics.

![The ECU S2 board in the bike's electronics cartridge, under the original display](images/ecu-in-cartridge.jpg)

*The board in the S2's own electronics cartridge, under the original display,
with the motor controller below it. Everything goes back into the frame the way
it came out.*

> **This repository is a showcase, not an open-source project.** It shows what
> I built, how I worked and what I learned. The schematic, the board and
> production files, the firmware and the details of the bike's interfaces
> belong to the Segreto E-Bikes NL project and stay private. All rights
> reserved, see [LICENSE](LICENSE). I'm happy to walk through the design in
> detail in an interview.

More detail: [the display story](docs/display.md) ·
[bring-up and debugging](docs/bring-up.md) · [photos of the board](#pictures)

## Where the project stands (December 2026)

| Part | State |
|---|---|
| Board | designed and checked; 5 boards ordered at JLCPCB on 16 November 2026 and assembled there; every block tested on the bench |
| Bike | the board sits in the original cartridge and the bike works fully. Everything was tested on the bench and on the bike, and the bike matches the bench |
| Display | VanMoof's original display, reverse-engineered, repaired and running firmware I wrote from scratch |
| Next | delivery; updates will follow here |

## Why this board exists

VanMoof went bankrupt in 2023. The S2 is a good bike, but its electronics are
VanMoof's own design. When the main board, the battery or the motor electronics
fail, there are no spare parts and no documentation, and the bike becomes a very
heavy normal bike.

Segreto E-Bikes NL gives these bikes a second life: a new battery pack, a
standard motor controller, and my board in place of VanMoof's main board. The
board sits where the original sat, plugs into the bike's original connectors and
keeps everything the rider knows: the LED matrix in the top tube, the lights,
the boost and bell buttons, the sounds and the kick lock.

It's the kind of project I enjoy most. It's a real product with hard limits: a
fixed space, a small budget, and a bike that has to work every day. There was
almost no documentation to lean on, and the board covers everything from 36 V
power to sound and animation.

## What the board does

```mermaid
flowchart LR
    BAT["36 V battery"] --> PWR["5 V, 3.3 V and 12 V supplies"]
    PWR --> ECU["ESP32-S3"]
    BAT --> MC["Motor controller"]
    ECU -->|"on/off, commands"| MC
    MC -->|"speed, current, battery"| ECU
    MC --> MOT["Hub motor"]
    ECU -->|"I²C"| DSP["Display controller<br/>(my firmware)"]
    DSP --> LED["166-LED matrix"]
    ECU --> LAMP["Front lamp"]
    ECU --> REAR["Rear light"]
    ECU -->|"I²S"| AMP["Amplifier"]
    AMP --> SPK["Speaker"]
    BTN["Boost and bell buttons"] --> ECU
    ECU <--> LOCK["Kick lock"]
    APP["Phone, Wi-Fi app"] <--> ECU
```

- **Power:** runs from the 36 V battery (42 V when full). A switching regulator
  makes 5 V, a linear regulator makes 3.3 V for the logic, and a second
  switching regulator gives the front lamp its 12 V.
- **Brain:** an ESP32-S3 module with Wi-Fi and Bluetooth LE.
- **Motor controller:** the board switches the controller on and off and talks
  to it over its display link. Assist level, speed limit and lights go out;
  speed, motor current, battery level and error codes come back.
- **Display:** drives the original 166-LED matrix through the display's own
  microcontroller, which runs my firmware.
- **Lights, sound, buttons, lock:** front lamp, rear light, a class-D amplifier
  for the speaker, the boost and bell buttons, and the kick lock's coil and
  position switch.
- **Phone app:** a Wi-Fi page for the bike's settings, with a test tab for every
  block, used during bring-up and in the bike.

## Key numbers

| | |
|---|---|
| Board | 40 × 104 mm, 2 layers, with the original board's outline, mounting holes and connector positions |
| Assembly | about 40 parts placed by JLCPCB, all on one side; two connectors on the other side soldered by hand |
| Input | 36 V battery, 42 V when full (bench-tested from 30 V) |
| Idle | about 30 mA at 31 V with Wi-Fi on (0.9 W) |
| Asleep | about 2 mA at 31 V (0.06 W), about 0.3 % of the battery per day |
| Motor-controller link | 156 of 156 packets valid in the first long test |
| Time | about ten weeks from the first teardown to a working bike |

## How it went

| When (2026) | What happened |
|---|---|
| 30 September | Took the S2 apart. Its display turned out to be a matrix of 166 LEDs with its own microcontroller, no documentation and, on our bike, no light. |
| October | Reverse-engineered the display, found its fault and wrote new firmware for it ([the display story](docs/display.md)). Measured the motor controller and every plug in the bike. |
| 27 October to 9 November | Designed a full-featured board: 4 layers, about 200 parts on both sides, 27 revisions, every decision logged. |
| 7 November | The quote for assembling a double-sided 4-layer board came back too expensive for a prototype. |
| 10 to 16 November | Started over from the same outline and plug positions: 2 layers, about 40 parts on one side, 6 revisions in a week. Ordered on 16 November. |
| 24 November | First board alive on USB. |
| 26 November | From a 30 V lab supply: rails, lamp supply, rear light, speaker, buttons and the motor-controller switch all pass. |
| 1 and 2 December | The motor-controller link works, the display runs on the board, and the board fits the cartridge. |
| December | In the bike: everything works, and the bike matches the bench. |

| The 4-layer design (revision 25, never built) | The 2-layer board that was built |
|---|---|
| ![The 4-layer design, revision 25](images/v25-four-layer-top.jpg) | ![The 2-layer board, 3D view](images/render-esp32-end.jpg) |

## Engineering highlights

### The display: reverse-engineered, repaired, reprogrammed

The display was dark and undocumented. I mapped its connector with a small
ESP32 test program and identified every chip on its buses. The two LED-driver
chips never answered. A visible crease in the flex cable looked guilty, but the
conductors under it carried signals that demonstrably worked, so I ruled it out.
The real fault was invisible: cracked solder joints where the flex meets the
board. After the repair I erased the display's microcontroller and wrote new
firmware from scratch, which turned the display into a small graphics
co-processor. [The full story](docs/display.md)

### "TX" is a point of view

At first the board and the motor controller wouldn't talk. Instead of trying
wiring combinations, I went back to measurements and to the open documentation
of the controller's display protocol. It showed two things. The data lines on
the harness are named from the display's side, so ours were swapped. And the
controller only speaks after it receives valid frames. The board already had
solder jumpers for exactly this doubt, so the fix took minutes and no new board.
The first long test gave 156 of 156 packets valid.
[Details](docs/bring-up.md#tx-is-a-point-of-view)

### Measure, don't guess: the kick lock

On the bench the lock output gave the right voltage; in the bike the lock did
nothing. I measured VanMoof's original board to see how it drove the lock. That
showed the plug order I had taken from a community note was wrong, and I
re-wired the plug to match the original.
[Details](docs/bring-up.md#measure-dont-guess-the-kick-lock)

### 2 mA asleep

Deep sleep looked like the obvious choice, but it would have let some outputs
float, and a floating enable could switch the lamp supply on and drain the
battery. Light sleep holds every pin and draws about 2 mA from the battery,
about 0.3 % of the pack per day. [Details](docs/bring-up.md#power-and-sleep)

### Two boards, one dead amplifier

One board's speaker amplifier failed short while the other board worked. A
single DC measurement on both boards showed which part had failed. The cause
isn't proven, but the likeliest one changed how I lay out connectors.
[Details](docs/bring-up.md#two-boards-one-dead-amplifier)

## How I work

- **Every decision on paper.** More than 70 design decisions are logged with a
  date and a reason. I can always answer "why is it like this?", and undo a wrong
  one quickly.
- **The board is generated by code.** Python scripts on KiCad 10's own API
  produce the schematic and the layout. Parts and nets come from one source
  file, power and 36 V copper are routed by rule, signals go through
  Freerouting, and the production files and pictures are written at the end.
  Every revision can be rebuilt from scratch, and a change is a diff instead of
  an afternoon of clicking.
- **Checks before money is spent.** ERC and DRC are clean. The exported netlist
  was compared with the intended circuit (0 differences), and every footprint
  pad by pad with the assembler's library. Independent design reviews found
  real faults before ordering:
  - 36 V copper missing its clearance rule;
  - a MOSFET gate without a pull-down resistor;
  - an inductor rated for 30 V across its coil in a spot that sees 36 V.

  After ordering I checked the assembler's placement preview part by part: all
  40 were right.
- **A way out on the board.** Solder jumpers sit on every link whose direction
  couldn't be measured before ordering, a jumper in series with the riskiest
  load, and test pads on the rails and buses. One of those jumpers saved the
  motor-controller link without a new board.
- **A test app with live readings.** A Wi-Fi page has a tab for each block and
  live counters, such as valid and invalid packets per link.
- **Fit before fab.** A 3D-printed model of the board checked every part height
  against the cartridge. The display socket has to pass through a 13 × 5 mm
  hole, which ruled out a stand-in socket that was 0.2 mm too long.

## What I learned

- **Labels describe a point of view.** "TX" on a cable can be named from the
  other device's side. Measure first, and keep a way to swap until the
  direction is proven.
- **A "known fact" is a hypothesis.** Two pieces of community knowledge were
  wrong on this project. Each one now gets a planned measurement before the
  layout is frozen.
- **Every gate and enable pin needs a defined level in every power state,**
  sleep included.
- **Ratings hide in unexpected places.** Moulded power inductors have a maximum
  voltage across the coil, not only a current rating.
- **Design for the assembly price, not only the parts price.** The 4-layer
  board's parts were affordable; assembling two sides was not. The 2-layer
  board keeps the same functions with parts on one side.
- **Mechanics are part of the circuit.** A flex cable cracks where it is folded
  next to a solder joint. A part that passes through a hole must be modelled as
  its real housing. A 5 V pin next to amplifier outputs is one slip away from a
  dead chip.
- **Write the test tool first.** The live test app found faults faster than any
  meter on the bench.
- **Next time: a battery-voltage sense.** This board can only read the battery
  level the motor controller reports.

## Pictures

![An assembled board, parts side up](images/board-angle.jpg)

*An assembled board. JLCPCB placed every part on this side; I soldered the two
connectors on the other side by hand.*

| Bottom side: the assembled parts | Top side: the display socket |
|---|---|
| ![The bottom side of an assembled board](images/board-bottom.jpg) | ![The top side of an assembled board](images/board-top.jpg) |

*The ESP32-S3 module sits at the antenna end, with the 5 V and 12 V converters in
the middle. The display plugs into the socket on the top side, and the main
cable into the connector at the other end. The silkscreen has a few words of its
own.*

### 3D views from KiCad

| Bottom side, ESP32 end | Bottom side, USB end |
|---|---|
| ![3D view of the bottom side from the ESP32 end](images/render-esp32-end.jpg) | ![3D view of the bottom side from the USB end](images/render-usb-end.jpg) |

![3D view of the top side, where the display plugs in](images/render-top.jpg)

*Photos of the display are in [the display story](docs/display.md).*

## Tools and skills

- **Design:** KiCad 10 driven by Python scripts (pcbnew API), Freerouting,
  3D-printed fit models.
- **Firmware:** the ESP32-S3 in C++ (Arduino core) with a web app served by the
  board (HTML, JavaScript); the display's PIC microcontroller in C (MPLAB X,
  XC8), programmed with a PICkit 3.
- **Production:** JLCPCB assembly with LCSC parts; production files and the
  assembler's placement checked part by part.
- **Bench:** multimeter, current-limited bench supply, ESP32 test programs.
- **Skills:** power electronics at 36 V, mixed-signal PCB design, embedded
  firmware, reverse engineering, hardware bring-up and fault finding, design
  for assembly.

## Credits

- Built for and with Segreto E-Bikes NL. Julius Faber and I installed, tested
  and debugged the boards in the bikes together.
- Thanks to a lecturer at the University of Twente who resoldered the display's
  cracked ribbon joints.
- VanMoof is a trademark of its owner. This is an independent project, not made,
  endorsed or supported by VanMoof, and the board says so on its silkscreen. The
  display firmware is my own, written from scratch; no VanMoof code is used.

## License

Copyright © 2026 Edy Grigore. All rights reserved. See [LICENSE](LICENSE).

Edy Grigore
