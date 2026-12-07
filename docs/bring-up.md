# Bring-up and debugging

[Back to the overview](../README.md)

The boards arrived in late November. I brought them up one block at a time and
only moved on when a block passed:

1. **USB power only:** the ESP32-S3 module, flash, PSRAM and Wi-Fi, then the rear
   light and the speaker.
2. **30 V from a current-limited lab supply:** the 5 V and 3.3 V rails, with no
   heat anywhere.
3. **Every block on the bench:** the 12 V front-lamp supply, the
   motor-controller power switch, the boost and bell buttons, and the lock's
   switch input.
4. **Links:** the motor controller and the display, then the fit in the
   cartridge.
5. **The bike.**

Each step got a small test program. Later these became one Wi-Fi test app with
a tab per block and live counters. Below are the problems that taught me the
most.

## "TX" is a point of view

**Symptom.** The motor controller switched on, but no data came back, and the
line from the board to the controller sat at 0 V.

**What I ruled out.** Resistance checks of the board's side of the link were
right. A quick load test on the controller's output (a known resistor across the
line) showed a driven output behind a series resistor, not an open collector
waiting for a pull-up.

**What I changed in my approach.** After a few quick tries I stopped testing at
random and went back to sources: the open documentation of the controller
family's display protocol, published by the open-source e-bike community.

**What it showed.**
- The data lines on the harness are named from the display's point of view, so
  "TX" on the cable is the controller's receive line. Ours were swapped.
- The controller's input has no pull-up of its own, so a quiet line reads 0 V.
- The controller only speaks after it receives valid display frames. No frames
  in means nothing out, which is why the return line looked dead too.

**The fix.** I had put solder jumpers on this link because its direction
couldn't be measured before ordering, and moving two of them swapped the lines.
The pull-up now runs from the controller's own 5 V, so the board can't feed the
controller while it's switched off. The firmware sends valid frames from the
moment the controller switches on.

**Result.** 156 of 156 packets were valid in the first long test. After that the
board showed live speed, motor current and battery level from the controller.

## Measure, don't guess: the kick lock

On the bench the lock output gave the expected average voltage at the plug. In
the bike, the lock didn't move.

Instead of trying wire orders until something happened, I measured VanMoof's
original board, which had driven this lock for years:

![VanMoof's original main board](../images/original-board.jpg)

- the lock's supply came from a small transistor on the high side;
- one pin ran through a thin trace and a small resistor to the microcontroller,
  so it was a switch input, not a drive;
- two pins were ground.

The plug order I had used came from a community note, and it was wrong. The
original drive also suggested a much smaller coil current than we had been
told. With the plug matched to the original board, the lock works in the bike.

The lesson: a "known fact" from the internet or from a friend is a hypothesis.
It gets a planned measurement before the layout is frozen. Until then the board
gets a way out, such as a jumper, a spare footprint or a plug that can be
re-pinned.

## Power and sleep

Measured from a 31 V supply:

| State | Current | Power |
|---|---|---|
| Idle, Wi-Fi on | about 30 mA | 0.93 W |
| Motor controller switched on | about 30 mA more | the controller's own electronics |
| Rear light on | about 20 mA more | |
| Asleep, everything off | about 2 mA | 0.06 W |

The area around the 5 V converter runs warm while the inductors stay cool. The
heat comes from the converter chip's own supply current at a high input voltage
and from its diode, which is expected; the original board ran warm too.

Sleep needed a decision. Deep sleep is the obvious choice, but some of this
board's outputs sit on pins the ESP32-S3 can't hold in deep sleep. A floating
enable could switch the 12 V lamp supply on and drain the battery. Light sleep
holds every pin. With Wi-Fi off it draws about 2 mA, about 0.3 % of the battery
per day, and the boost or bell button wakes the bike.

For the next board:
- a pull resistor on every enable, so the deepest sleep is safe too;
- a converter with a lower quiescent current;
- a battery-voltage sense, because this board can only read the battery level
  the controller reports.

## Two boards, one dead amplifier

After a firmware upload, board 1's speaker went silent while board 2 played
fine. One DC measurement at the amplifier outputs told the two boards apart:

- board 2 sat at half the supply on both outputs, as an idle bridge-tied
  amplifier should;
- board 1 sat at the full 5 V on both outputs, and its amplifier ran hot even
  when disabled.

The chip had failed short.

The cause isn't proven. The likeliest one is a slip while moving the speaker
plug between boards with the power on: a 5 V pin sits close to the speaker
outputs on that connector. That changed my rules:
- keep supply pins away from outputs on a connector, or key the connector;
- power off before re-plugging;
- cap the software volume at what the speaker is rated for.

## The best tool on the bench

The test app turned out to be the most useful instrument I had. A counter of
valid and invalid packets, and a live reading of how often a line sits high,
found the link fault faster than a multimeter. It's now the first thing I'd write
for any new board.

[Back to the overview](../README.md)
