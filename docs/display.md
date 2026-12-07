# The display: reverse-engineered, repaired and reprogrammed

[Back to the overview](../README.md)

The S2's top tube carries a matrix of 166 LEDs behind a glossy cover. It shows
speed, battery level and assist level, and it's a big part of what makes an S2
feel like an S2. Keeping it was a requirement from day one. It was also the
first problem: there is no public documentation of how it works, and the
display on our bike was dark.

![The LED matrix behind its glossy cover](../images/display-matrix.jpg)

## 1. Opening it up (30 September)

The display module is a small board with a flexible printed circuit. On it are a
microcontroller, two LED-matrix driver chips, an ambient-light sensor and a
10-pin header that plugs straight into the main board.

![The display module, opened](../images/display-opened.jpg)

*The opened module. The LEDs, their two driver chips and the light sensor sit
on the orange flex inside the cover. The microcontroller and the header are on
the green board.*

## 2. Mapping it without a datasheet (4 October)

- I wrote a small ESP32 program, a "pin mapper". It found which header pins are
  supplies, grounds, buses and programming pins without putting anything at
  risk.
- Then I scanned the display's buses and identified every chip from its address
  and its ID register. The light sensor answered and gave sensible readings. The
  two LED drivers didn't answer at all.

## 3. Finding the fault: ruling out the obvious suspect (5 to 14 October)

Two chips silent at the same time, with good power, pointed to something they
share. I listed every cause that fit all the measurements and ranked them:

- an open conductor in the shared bus path;
- cracked joints under the chips;
- static damage;
- a wrong address.

The obvious suspect was a sharp crease across the flex cable:

![A sharp crease across the display's flex cable](../images/display-ribbon-crease.jpg)

But the conductors under the crease carried ground and a bus that demonstrably
worked: the light sensor answered over it. So the crease couldn't explain the
fault, and I left it alone.

The real fault was invisible: cracked solder joints where the flex cable is
soldered to the board. A lecturer at the university resoldered them, and both
driver chips answered, 10 times out of 10. A few days later one bus line cracked
again at the fold. A thin 30 AWG bridge wire with strain relief fixed it, and
the scratched traces were sealed.

## 4. New firmware, written from scratch (25 October)

There were three ways to drive the display:

1. decode VanMoof's undocumented protocol and speak it;
2. bypass the microcontroller and drive the LED chips straight from the main
   board;
3. replace the microcontroller's firmware.

I chose the third. I erased the chip and wrote my own firmware in C, which made
the display a small graphics co-processor:

- stored animations, such as a heart at power-up, play on a short command from
  the main board;
- the main board can also send whole frames, for example ones drawn in the phone
  app;
- brightness is one command, and the main board reads the light sensor itself;
- every one of the 166 LEDs is mapped to its driver channel, so the firmware
  only ever writes LEDs that exist.

Getting the first byte onto the chip was a small puzzle of its own. The budget
PICkit 3 programmer wouldn't connect from Microchip's current tools. An older,
stand-alone Microchip programmer app reloaded the programmer's own firmware and
then programmed the chip on the first try.

The main board is wired so that it can update the display's firmware in place,
without opening the cartridge.

One more observation from the bench was a faint buzz that grew with the
brightness. The LED matrix scan draws current in short pulses, and the ceramic
capacitors on the flex vibrated with them ("singing capacitors"). It's harmless,
but it became a requirement for the main board: enough low-ESR bulk capacitance
on the display supply.

## 5. December: the flex cracks again

While I was fitting the finished board into the cartridge, the flex cable
cracked again at the same fold. After a first repair the test app reported:
display firmware found, both LED drivers missing, light sensor silent.

The microcontroller answered, so its power, ground and bus were fine. The three
silent chips all sit on the LED side of the cable. Three chips failing at once
pointed to one conductor they share in the cable, not to the chips. After the
repair, the display works in the bike.

**Lesson for the next design:** mount the display so its flex cable is never
folded next to a solder joint, and give it strain relief.

[Back to the overview](../README.md)
