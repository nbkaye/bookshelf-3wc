# Crossover: soldering order and meter tests

The circuit, component values and board arrangement are by Troels Gravesen. The soldering order, joint numbers and test tables come from my build. The [step-by-step page](https://nbkaye.github.io/bookshelf-3wc/crossover/) shows the same steps with a drawing for each one.

Published with Troels' consent, without component values. Parts carry the same numbers as Troels' schematic. Take the values from the sheet in your own kit.

C3a and C3b are both C3 on Troels' schematic. They are two capacitors in parallel, soldered in separate steps here.

**Never measure a board that is connected to an amplifier.**

## Parts per board

| Ref | Value from your kit sheet | Coil DC resistance |
|---|---|---|
| R1 |  | n/a |
| R2 |  | n/a |
| R3 |  | n/a |
| R4 |  | n/a |
| R5 |  | n/a |
| C1 |  | n/a |
| C2 |  | n/a |
| C3a |  | n/a |
| C3b |  | n/a |
| C4 |  | n/a |
| C5 |  | n/a |
| C6 |  | n/a |
| L1 |  |  |
| L2 |  |  |
| L3 |  |  |
| L4 |  |  |

Also: a solder tag strip, 14 AWG solid copper for the ground bar, and the kit's PTFE wire.

## Soldering order

### Before you start

1. Turn the board so L4 is at the upper left and C3 at the lower left. The strip runs left to right between the rows, eyelets pointing up toward the top row.
2. Pins are numbered 1 to 24 from the left. Mark pins 1, 7, 10, 16, 17, 19 and 21. Every other pin stays empty.
3. Fix each part to the board before you bend its leads. Bare leads of different nodes stay 5 mm apart where they pass or cross.
4. A joint is two leads laid side by side about 10 mm, or one turn around the other. Trim only after it cools. No part on this board has polarity.

### Step 1. L4 (upper left, standing)

1. Lead A, the lead nearer the left end: down into pin 1 and through it. Continue over the strip to the C3 side, then right along the C3 side until just past where C3b's strip-end lead will come out. This is the IN+ spine. Not yet: step 18 at pin 1, steps 4 to 6 on the spine.
2. Lead B: down into pin 7. Not yet: step 3.

### Step 2. Ground bar (14 AWG solid, pin 10 to pin 17)

1. Cut about 85 mm of 14 AWG solid wire and straighten it. Pin 10 to pin 17 is about 68 mm center to center.
2. Lay it along the tops of the eyelets from pin 10 to pin 17, as in Troels' build photo. Turn the left end down through pin 10 and the right end down through pin 17. It rests on pins 11 to 16.
3. **SOLDER** at pin 16 (J18). Pins 10 and 17: Not yet, steps 3 and 16. Soldering it to pins 11 to 15 as well only adds support.
4. From here on every ground lead lands on this bar. Non-ground leads stay 5 mm from it.

### Step 3. C5 (right of L4)

1. Strip-end lead: straight into pin 10 beside the bar's left end. **SOLDER** at pin 10 (J1: bar, C5).
2. Far-end lead: back along the face of C5 that faces L4, through the gap, into pin 7 beside L4 lead B. **SOLDER** at pin 7 (J2).

### Step 4. C3a (lower left)

1. Strip-end lead: to the spine, one turn around it. **SOLDER** (J3).
2. Far-end lead: right along the bottom edge, past R3, to where C3b's far-end lead will come out. Not yet: steps 5 and 7.

### Step 5. R3 (between the two C3)

1. Strip-end lead: to the spine. **SOLDER** (J4).
2. Far-end lead: to C3a's far-end lead where it passes. **SOLDER** (J5).

### Step 6. C3b

1. Strip-end lead: to the end of the spine. **SOLDER** (J6).
2. Far-end lead: meet the end of C3a's far-end lead. Not yet: step 7.

### Step 7. L2 (standing, right of C3b)

1. Lead G: up to the strip, over the strip body between two empty eyelets (about pin 13), onto the ground bar. **SOLDER** (J7).
2. Lead N: to the bottom edge and left along it to the C3a and C3b far-end leads. **SOLDER** (J8).

### Step 8. C4

1. Strip-end lead: up and over the strip body onto the ground bar, near pin 15. **SOLDER** (J9).
2. Far-end lead: toward R5's far end. Not yet: step 9.

### Step 9. R5 (right of C4)

1. Far-end lead: to C4's far-end lead. **SOLDER** (J10).
2. Strip-end lead: right along the C3 side, 5 mm from the bar's right end at pin 17, past R4's strip end, into pin 19. Not yet: step 12.

### Step 10. R4

1. Strip-end lead: toward C6's left-end lead. Not yet: step 11.
2. Far-end lead: toward the bottom edge. Not yet: step 12.

### Step 11. C6 (between L3 and the strip)

1. Left-end lead: to R4's strip-end lead. **SOLDER** (J11). Keep this joint 15 to 20 mm from the strip so R5's lead passes with room.
2. Right-end lead: toward L3. Not yet: step 12.

### Step 12. L3 (flat, lower right)

1. Inner lead: to C6's right-end lead. **SOLDER** (J12). Continue toward the strip, then left along the C3 side, clear of the C6 and R4 joint, into pin 19 beside R5's lead. **SOLDER** at pin 19 (J13).
2. Outer lead: to the bottom edge, left along it to R4's far-end lead. **SOLDER** (J14). Continue left, 5 mm from the C4 and R5 joint, to L2 lead N where it leaves L2. **SOLDER** (J15).

### Step 13. R1 (right of C5)

1. Strip-end lead: bend it right toward C1, 5 mm off the eyelets and the ground bar. Not yet: step 14.
2. Far-end lead: point it at the top edge for the jumper. Not yet: step 18.

### Step 14. C1

1. Strip-end lead: left to R1's strip-end lead, joint between the two bodies, about 10 mm from the ground bar. **SOLDER** (J16).
2. Far-end lead: slide a sleeve over it first (grey band); it crosses L1's ground lead in step 16. Bend it toward C2, along C1's right side to about 20 mm from the top edge, then right across the gap to about 16 mm right of C1. Not yet: step 16.

### Step 15. C2 (upper right, along the strip)

1. Left-end lead: left about 6 mm, then up to meet the end of C1's far-end lead. Not yet: step 16.
2. Right-end lead: toward R2's right end. Not yet: step 17.

### Step 16. L1 (on edge along the top edge, axis toward the strip)

1. Stand L1 on edge along the top edge, flat faces toward the top edge and the strip, left end about 4 mm right of C1. Bend both leads down toward the strip: lead 2 about 6 mm right of C1, lead 1 about 16 mm right of C1.
2. Lead 1: down to where C1's far-end lead meets C2's left-end lead. **SOLDER** (J17).
3. Lead 2: straight down the gap, 6 mm from C1 and 5 mm from J17, over the sleeved part of C1's lead, to the bar, then along the bar into pin 17 beside its end. **SOLDER** at pin 17 (J19: bar, L1).

### Step 17. R2 (along the strip under C2)

1. Right-end lead: up to C2's right-end lead. **SOLDER** (J20).
2. Left-end lead: bend it back at once along R2's body toward the right, 5 mm from pin 17, the bar's end and L1's lead, into pin 21. **SOLDER** (J21).

### Step 18. Jumper, IN+ to R1

1. Cut about 180 mm of the kit's red PTFE wire. One end into pin 1 with L4 lead A. **SOLDER** (J22).
2. Run it over L4 and C5 to R1's far-end lead. **SOLDER** (J23).

### Step 19. Input and driver wires

1. Reheat each pin and add the wire: input + pin 1, input - pin 10, woofer + pin 7, woofer - pin 10, mid + pin 16, mid - pin 19, tweeter + pin 17, tweeter - pin 21.
2. Input -, woofer -, mid + and tweeter + all land on the ground bar's pins. That is Troels' inverted connection for both drivers.
3. Then run the meter tests before any driver is connected.

## Meter tests

Work out the expected figure for each row from your kit sheet and write it in before you measure. A plus sign means add the resistances. For a coil, use its DC resistance. For two paths in parallel, use (A x B) / (A + B).

Use the lowest ohms range that shows the value. Touch the probe tips together first and subtract that reading. OL means open.

### Quick tests: board soldered, drivers not connected

Start here. A few readings per section at the strip pins. Go part by part only where one is off.

**Ground**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 10 and pin 17 | 0 ohm | Ground bar end to end | 0 ohm |  |


**Woofer**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 7 | L4, kit sheet DC resistance | L4 and its joints at pins 1 and 7 |  |  |
| Pin 7 and pin 10 | L4 + R3 + L2 | No short from woofer + to ground |  |  |


**Midrange**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 19 | R3 + L3 | R3 and L3, the signal path to mid - |  |  |
| Pin 19 and pin 10 | L3 + L2 | L3 and L2 to ground |  |  |


**Tweeter**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 21 and pin 17, ohms | OL | No short from tweeter - to ground | OL |  |
| Pin 21 and pin 1, ohms | OL | No DC path from IN+ to the tweeter | OL |  |
| Pin 21 and pin 17, capacitance range | about the value of C2 | R2, C2 and L1 in one chain. An open joint reads near 0. R2 in the chain may move the reading a little |  |  |

OL readings may start low and creep up for a few seconds.

**What these cannot see**

DC does not pass through a capacitor, so an open capacitor or an open part in a capacitor branch does not show: C5; C3a and C3b; R4 with C6; R5 with C4; R1 and C1. A shorted capacitor does show (C3 shorted: pin 1 to pin 19 reads only L3; C5 shorted: pin 7 to pin 10 near 0). Each capacitor can be measured on its own only before soldering (Round 1).

### Quick tests: drivers wired

All three drivers connected. Amplifier off and disconnected.

**Whole speaker**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 10, or the input terminals | (L4 + woofer) in parallel with (R3 + L2) | Woofer and its wires. With the woofer open this reads R3 + L2 |  |  |
| Pin 21 and pin 17 | tweeter, datasheet figure | Tweeter and its wires |  |  |

The mid barely changes any board reading, because L3 and L2 sit across it. Check the mid and its wires at the wire ends (Round 3).

### Round 1. Each part on its own

Before soldering only, while the leads are free. Probe the part's own two leads.

**Resistors**

| Part | Section | Value | Expect | Your figure | Your reading |
|---|---|---|---|---|---|
| R1 | Tweeter | on your kit sheet | within 1%, plus meter error |  |  |
| R2 | Tweeter | on your kit sheet | within 1%, plus meter error |  |  |
| R3 | Mid | on your kit sheet | within 1%, plus meter error |  |  |
| R4 | Mid | on your kit sheet | within 1%, plus meter error |  |  |
| R5 | Mid | on your kit sheet | within 1%, plus meter error |  |  |


**Coils, DC resistance**

| Part | Section | Value | Expect | Your figure | Your reading |
|---|---|---|---|---|---|
| L1 | Tweeter | DC resistance on your kit sheet | close to the kit sheet figure, plus meter error |  |  |
| L2 | Mid | DC resistance on your kit sheet | close to the kit sheet figure, plus meter error |  |  |
| L3 | Mid | DC resistance on your kit sheet | close to the kit sheet figure, plus meter error |  |  |
| L4 | Woofer | DC resistance on your kit sheet | close to the kit sheet figure, plus meter error |  |  |

L2 and L4 are not interchangeable. Confirm each one against its label before you mount it.

**Capacitors, only with a capacitance range**

| Part | Section | Value | Expect | Your figure | Your reading |
|---|---|---|---|---|---|
| C1 | Tweeter | on your kit sheet | within 5%, plus meter error |  |  |
| C2 | Tweeter | on your kit sheet | within 5%, plus meter error |  |  |
| C3a | Mid | on your kit sheet | within 5%, plus meter error |  |  |
| C3b | Mid | on your kit sheet | within 5%, plus meter error |  |  |
| C4 | Mid | on your kit sheet | within 5%, plus meter error |  |  |
| C6 | Mid | on your kit sheet | within 5%, plus meter error |  |  |
| C5 | Woofer | on your kit sheet | within about 10%. No published tolerance found |  |  |

Short the two leads for a second first. Measure capacitance only now; once soldered, other parts sit across each capacitor. Without a capacitance range, on ohms a good capacitor reads low for an instant, then climbs to OL. A steady low reading means a shorted capacitor.

### Round 2. Soldered, point to point

Driver wires off the pins, or their driver ends loose.

**Ground bar**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 10 and pin 16 | 0 ohm | Bar joined at pin 16 | 0 ohm |  |
| Pin 10 and pin 17 | 0 ohm | Bar unbroken end to end | 0 ohm |  |


**Woofer**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 7 | L4, kit sheet DC resistance | L4, IN+ to woofer + |  |  |
| Pin 7 and pin 10 | L4 + R3 + L2 | Woofer + not shorted to ground. Near 0: bridge at pin 7 or 10, or shorted C5 |  |  |

A bridge between pin 1 and pin 7 also reads near 0. Check that one by eye.

**Midrange**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 10 | R3 + L2 | R3 plus L2. Near 0: IN+ shorted to ground |  |  |
| J11 and J14 | R4 | R4 |  |  |
| J10 and pin 19 | R5 | R5 |  |  |
| J15 and pin 10 | L2 | L2 to ground |  |  |
| J15 and pin 19 | L3 | L3 |  |  |
| Pin 19 and pin 10 | L3 + L2 | L3 plus L2, mid - to ground |  |  |
| Pin 19 and pin 1 | R3 + L3 | L3 plus R3 |  |  |


**Tweeter**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| J16 and pin 1 | R1 | R1 and the jumper |  |  |
| J17 and pin 17 | L1 | L1 to ground |  |  |
| J20 and pin 21 | R2 | R2 |  |  |
| Pin 21 and pin 17 | OL | Tweeter - not shorted to ground | OL |  |
| Pin 21 and pin 1 | OL | No DC path from IN+ to the tweeter | OL |  |
| Pin 21 and pin 19 | OL | No bridge between the mid - and tweeter - pins | OL |  |

C1 and C2 block DC. Round 1 checked them. OL readings may start low and creep up for a few seconds.

### Round 3. Each driver on its own

Probe the driver's own terminals, or the far ends of its wires once they are on the driver.

**Drivers (Scan-Speak datasheet DC resistance)**

| Driver | Expect | Your figure | Your reading |
|---|---|---|---|
| Woofer 22W/8534G00 | datasheet DC resistance |  |  |
| Mid 12W/8524G00 | datasheet DC resistance |  |  |
| Tweeter D2608/913000 | datasheet DC resistance |  |  |

Expect each within a few tenths of an ohm. A cone may twitch from the meter's test current. Check every wire against the step 19 list before soldering it; that sets polarity.

### Round 4. Drivers wired to the board

All three drivers connected. Amplifier off and disconnected.

**Whole speaker**

| Between | Expect | Shows | Your figure | Your reading |
|---|---|---|---|---|
| Pin 1 and pin 10 | (L4 + woofer) in parallel with (R3 + L2) | Whole network: woofer path in parallel with the mid path. The input terminals read the same |  |  |
| Pin 7 and pin 10 | woofer in parallel with (L4 + R3 + L2) | Woofer connected |  |  |
| Pin 19 and pin 10 | mid in parallel with (L3 + L2) | Mid connected. L3 and L2 sit across it, so the change from Round 2 is small |  |  |
| Pin 21 and pin 17 | tweeter, datasheet figure | Tweeter connected. OL: a tweeter wire is open |  |  |
| Pin 21 and pin 1 | tweeter + the pin 1 to pin 10 reading | Tweeter, ground return and woofer path |  |  |


## Result

Both boards passed these tests. I did not write down the individual readings.
