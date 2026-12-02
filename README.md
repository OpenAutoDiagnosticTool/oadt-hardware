# Open Auto Diagnostic Tool: Assembly Guide

**USF Capstone, Fall 2026**

This guide walks you through soldering the Open Auto Diagnostic Tool PCB from a bare board to a working unit. Every part on this board is through-hole (THT) and can be soldered with a standard 1-2mm soldering tip.

If you've never soldered before, read [Part 1: Soldering Primer](#part-1-soldering-primer) first. If you have, skip to [Part 2: Parts List](#part-2-parts-list).

---

## Table of Contents

- [Part 1: Soldering Primer](#part-1-soldering-primer)
  - [Tools you need to provide](#tools-you-need-to-provide)
  - [Safety](#safety)
  - [How to make a good joint](#how-to-make-a-good-joint)
  - [What good and bad joints look like](#what-good-and-bad-joints-look-like)
  - [Fixing mistakes](#fixing-mistakes)
- [Part 2: Parts List](#part-2-parts-list)
- [Part 3: Orientation Guide](#part-3-orientation-guide)
- [Part 4: Assembly Steps](#part-4-assembly-steps)
- [Part 5: Checks Before Power-On](#part-5-checks-before-power-on)
- [Part 6: First Power-On](#part-6-first-power-on)

---

## Board orientation used in this guide

All directions (**top / bottom / left / right**) assume you're holding the board **component side up** with the silkscreen text readable:

- The **DE-9 connector (J1)** is at the **bottom-left**.
- The **Raspberry Pi Pico 2 (A1)** is on the **right half**, with its USB port at the **bottom edge**.
- The **POWER / CAN ACT / ERROR** LEDs are along the **right edge**.

---

## Part 1: Soldering Primer

### Tools you need to provide

The kit includes only the board and the components. You'll need the following:

| Tool | Notes |
|---|---|
| **Temperature-controlled soldering iron** | A cheap uncontrolled "pencil" iron will make this much harder. Use a conical or small chisel tip (about 1–2 mm). |
| **Solder** | 0.6–0.8 mm rosin-core wire. 63/37 or 60/40 leaded solder is the easiest to learn with. Lead-free (SAC305) works but needs more heat. |
| **Flux** | A flux pen or no-clean flux paste. The solder has some flux in its core, but extra flux makes everything easier. |
| **Flush cutters** | For trimming component legs after soldering. |
| **Tip cleaner** | Brass wool (preferred) or a damp sponge. |
| **Desoldering braid (wick) and/or a solder sucker** | For fixing mistakes. |
| **Multimeter** | Needed for the pre-power checks in Part 5. |
| **Safety glasses** | Clipped legs and solder can fly. |
| **Helping hands, a PCB holder, or some Blu-Tack** | Holds the board while you work. |
| **Isopropyl alcohol (90%+) and an old toothbrush** | Optional. For cleaning flux residue. |
| **Bench power supply (12 V, current-limited)** | Recommended for first power-on (Part 6). |

**Iron temperature:**

- Leaded solder: about **320–350 °C** (600–660 °F)
- Lead-free solder: about **350–380 °C** (660–715 °F)

### Safety

- The iron tip is hot enough to burn you instantly. **Always put the iron back in its stand.** Never set it down on the bench.
- Work in a ventilated area, or use a small fan to blow flux fumes **away** from your face.
- Wear safety glasses, especially when clipping legs.
- If you use leaded solder, **wash your hands and workspace** afterward, and don't eat or drink at the bench.
- Turn the iron off when you walk away.

### How to make a good joint

For each through-hole joint:

1. **Tin the tip.** Melt a little solder onto a clean tip so it's shiny. A shiny tip transfers heat; a dull, black tip doesn't.
2. **Insert the part** from the component (silkscreen) side. Bend the legs outward slightly on the back side so it doesn't fall out when you flip the board.
3. **Heat the pad and the leg together.** Touch the iron tip so it contacts **both** the copper pad and the component leg. Hold for about 1–2 seconds.
4. **Feed solder into the joint** on the side opposite the iron, not onto the iron tip. The solder should melt and flow around the leg and across the pad.
5. **Remove the solder wire first, then the iron.** Keep the board still for a couple of seconds while the joint cools. Do not blow on the joint to cool it faster.
6. **Trim the leg** with flush cutters, just above the solder joint.

Total time on a joint should be about **2–4 seconds**. If the solder won't flow, add a dab of flux and try again instead of holding the iron longer. Long heating can damage pads and components.

### What good and bad joints look like

| Joint | What it looks like | Fix |
|---|---|---|
| **Good** | Shiny (leaded) or satin (lead-free), smooth, concave "volcano" or cone shape that covers the whole pad and hugs the leg. | Nothing! |
| **Cold joint** | Dull, grainy, lumpy, or a ball sitting on the leg without wetting the pad. | Add flux, reheat until it flows. |
| **Too much solder** | A round blob or ball that hides the pad's outline. | Remove some with wick, then reheat. |
| **Too little solder** | The pad isn't fully covered, or there's a visible gap around the leg. | Add a bit more solder. |
| **Solder bridge** | Solder connects two neighbouring pads. Very common on IC and header pins. | Add flux and drag the iron between the pins, or use wick. |
| **Lifted pad** | The copper ring has peeled off the board. Caused by too much heat or force. | Ask for help. This can sometimes be repaired with a jumper wire. |

### Fixing mistakes

- **Removing solder:** lay desoldering braid on the joint, press the iron on top of the braid, and let the braid soak up the solder. Use a fresh section of braid each time.
- **Removing a two-legged part:** heat one leg while gently pulling that side, then do the other side. Rock it out a little at a time.
- **Removing an IC or header:** this is very difficult and may not be possible if there are too many incorrectly soldered pins. Use a solder sucker on each pin. That's why it's important to **check orientation before soldering** ICs and multi-pin parts.

---

## Part 2: Parts List

⚠️ = **this part is polarized and must go in the correct way around.** See [Part 3](#part-3-orientation-guide).

| Ref | Part | Value / Part # | Qty | Polarized? |
|---|---|---|:---:|:---:|
| R2, R3, R4 | Resistor, ¼ W axial | 120 Ω (brown-red-brown-gold) | 3 | No |
| R1 | Resistor, ¼ W axial (CAN termination) | 120 Ω | 1 | No. **See warning below** |
| D2 | Rectifier diode | 1N4007 | 1 | ⚠️ Yes |
| D4 | Schottky diode | 1N5819 | 1 | ⚠️ Yes |
| D1 | TVS diode (unidirectional) | 1.5KE20A | 1 | ⚠️ Yes |
| C2, C5, C6 | Ceramic capacitor | 0.1 µF (often marked `104`) | 3 | No |
| C3, C4 | Ceramic capacitor | 30 pF (often marked `300` or `30`) | 2 | No |
| Y1 | Crystal | 16 MHz, HC-49/US | 1 | No |
| U1 | CAN controller, 18-pin DIP | MCP2515-I/P | 1 | ⚠️ Yes |
| U2 | CAN transceiver, 8-pin DIP | MCP2562-E/P | 1 | ⚠️ Yes |
| F1 | PTC resettable fuse | Bourns MF-R050 (500 mA) | 1 | No |
| D3, D5, D6 | 3 mm LED (POWER, CAN ACT, ERROR) | | 3 | ⚠️ Yes |
| C1 | Electrolytic capacitor | 100 µF, 50 V | 1 | ⚠️ Yes |
| U3 | 5 V buck converter module, 3-pin SIP | Murata OKI-78SR-5/1.5-W36-C | 1 | ⚠️ Yes |
| J1 | DE-9 male connector | | 1 | Keyed (fits one way) |
| A1 | Raspberry Pi Pico 2 | SC1632 | 1 | ⚠️ Yes |
| — | 2× 20-pin male headers, 2.54 mm | For the Pico (if not pre-soldered) | 2 | No |

**Optional (recommended for beginners, not in the kit):**

- 1× **18-pin DIP socket** and 1× **8-pin DIP socket**, for U1 and U2. Sockets protect the chips from heat and let you swap them out if one gets damaged.

**Not soldered to the board:**

- OBD-II to DE-9 cable (for connecting to the car)
- DE-9 to terminal block adapter (for bench testing)

> [!WARNING]
> **R1 (the 120 Ω resistor next to D2, labelled "120 Ω" on the silkscreen) is for bench testing only.**
> A car's CAN bus already has 120 Ω termination resistors at each end (60 Ω total). Adding R1 drops that to about 40 Ω, which is outside the CAN specification. It will often still work, but it reduces signal margin and can cause communication errors on some vehicles. It isn't worth the risk on someone's car.
> **Recommendation: do not solder R1 to the PCB.** For bench testing, put the 120 Ω resistor across the **CAN-H and CAN-L** screw terminals of the DE-9 terminal block adapter instead (DE-9 pin 7 = CAN-H, pin 2 = CAN-L). That way it can never end up in a car by accident.

---

## Part 3: Orientation Guide

Polarized parts only work one way round. If one goes in backwards, the board won't work and the part may be damaged. Here's how to match each one to the board.

**General rule:** on this board, **pin 1 / cathode / negative-side pads are square or rounded-square**. All other pads are round.

### Diodes: D1, D2, D4

Diodes have a **painted band** at one end. That's the **cathode**. Match the band to the **square pad** and to the band drawn on the silkscreen outline.

| Ref | Part | Where the band goes |
|---|---|---|
| **D2** | 1N4007 (small, black, silver band) | Band on the **right**, away from the PTC fuse |
| **D4** | 1N5819 (small, black, grey/white band) | Band on the **right**, toward the Pico |
| **D1** | 1.5KE20A TVS (large, vertical, on the left side) | Band at the **top**, toward C1 |

### LEDs: D3, D5, D6

An LED has a **long leg (anode, +)** and a **short leg (cathode, −)**. The rim of the LED also has a **flat edge** on the cathode side.

- **Short leg / flat side → square pad**, on the **left** (toward the POWER / CAN ACT / ERROR text).
- **Long leg → round pad**, on the **right** (toward the board edge).

> [!TIP]
> Insert the LED, but **solder only one leg** first. Check the LED sits straight and flat, then solder the second leg.

### Electrolytic capacitor: C1

The can has a **stripe** (usually with `−` symbols) along one side. That's the **negative** leg. The **long leg is positive**.

- The **`+` on the silkscreen** marks the positive hole. It's the **right** hole, toward the buck converter (U3).
- The **stripe faces left**, toward the board edge.

> [!CAUTION]
> An electrolytic capacitor soldered backwards can bulge, leak or pop when powered. Double-check this one.

### ICs: U1 (MCP2515) and U2 (MCP2562)

DIP chips have a **notch** (half-moon cut-out) at one end. Match the components to the notch drawn on the silkscreen and to the **dot (`.`) printed next to pin 1** on the board. Pin 1's pad is the rounded-square one.

| Ref | Chip | Notch / pin 1 points… |
|---|---|---|
| **U1** | MCP2515 (18-pin, centre of board) | **Up**, toward the top edge of the board. Pin 1 is **top-left**. |
| **U2** | MCP2562 (8-pin, left of centre) | **Down**, toward the bottom of the board and the DE-9. Pin 1 is **bottom-right**. |

> [!IMPORTANT]
> **U1 and U2 face opposite directions.** Don't assume they point the same way. Check each against the dot on the board.

If you're using DIP sockets, the socket also has a notch. Put the socket in with its notch matching the silkscreen, then put the chip in with its notch matching the socket.

### Buck converter: U3

U3 is a small 3-pin module that stands upright. Its pins are **1 = +Vin, 2 = GND, 3 = +Vout (5 V)**.

- **Pin 1 → square pad**, on the **left** (toward C1).
- Check the pin numbering against the module's marking and its datasheet before soldering. A backwards regulator can destroy itself and the components downstream.
- The tall board part of the component should face the back of the board and line up with the silkscreen component shape. The word "Murata" should face forward towards the round, black portion of the component and the white label.

### Raspberry Pi Pico 2: A1

- The Pico's **USB port faces the bottom edge** of the board, matching the "USB" text on the silkscreen.
- The Pico's own components and the Raspberry Pi logo face **up**.
- The dot (`.`) on the board next to the bottom-right pad marks **Pico pin 1 (GP0)**.

### DE-9 connector: J1

The D-shaped shell only fits one way, so you can't get it backwards. Just make sure it sits **flat** against the board before soldering.

---

## Part 4: Assembly Steps

**The golden rule: solder the shortest parts first and the tallest last.** When you flip the board over to solder, the board rests on the parts you've already fitted. If the tall parts went in first, the short ones would fall out.

Tick each box as you go.

### Step 1: Resistors (R2, R3, R4)

- [ ] Bend the legs to fit the 10 mm hole spacing (bend them right at the body).
- [ ] Insert **R2, R3 and R4** (next to the three LEDs). Direction doesn't matter.
- [ ] Solder, then trim the legs.
- [ ] **Skip R1.** See the warning in [Part 2](#part-2-parts-list).

### Step 2: Small diodes (D2, D4)

- [ ] **D2 (1N4007)**: band on the **right**. ⚠️
- [ ] **D4 (1N5819)**: band on the **right**. ⚠️
- [ ] Double-check the bands match the square pads, then solder and trim.

### Step 3: TVS diode (D1)

- [ ] **D1 (1.5KE20A)**: the large diode on the left side. Band at the **top**. ⚠️
- [ ] Its legs are thicker than the others, so it needs a bit more heat. Hold the iron a second or two longer.
- [ ] Solder and trim.

### Step 4: IC sockets (if using)

- [ ] Insert the **18-pin socket for U1**, notch **up**.
- [ ] Insert the **8-pin socket for U2**, notch **down**.
- [ ] Solder **two opposite corner pins** of each socket first. Check that it sits flat, then solder the remaining pins.
- [ ] Check for solder bridges between pins.

*If you aren't using sockets, skip this step and do the ICs in Step 7 instead.*

### Step 5: Ceramic capacitors (C2–C6)

Direction doesn't matter for these. Don't mix up the values!

- [ ] **C2, C5, C6**: **0.1 µF** (marked `104`).
- [ ] **C3, C4**: **30 pF** (marked `300`/`30`). These sit either side of the crystal.
- [ ] Solder and trim.

### Step 6: Crystal (Y1)

- [ ] Insert **Y1** (the silver oval can) between C3 and C4. Direction doesn't matter.
- [ ] Push it down so it sits flat. Solder and trim.

### Step 7: ICs (U1, U2)

**If you used sockets in Step 4:** do this step **at the very end** (after Part 5), so the chips aren't in the board during the first checks. See [Part 6](#part-6-first-power-on).

**If you're soldering the ICs directly:**

- [ ] New DIP chips have legs that splay outward slightly. Gently press each row against a flat table to bend them in until they're straight down.
- [ ] **U1 (MCP2515)**: notch **up**, pin 1 top-left. ⚠️
- [ ] **U2 (MCP2562)**: notch **down**, pin 1 bottom-right. ⚠️
- [ ] **Check orientation one more time.** ICs are very hard to remove.
- [ ] Solder two opposite corners, check the chip is flat, then solder the rest. Don't linger: about 2 seconds per pin.
- [ ] Check every pin for bridges.

### Step 8: PTC fuse (F1)

- [ ] Insert **F1** (the yellow disc near the DE-9, labelled "PTC Fuse"). Direction doesn't matter.
- [ ] Solder and trim.

### Step 9: LEDs (D3, D5, D6)

- [ ] **D3** = POWER, **D5** = CAN ACT, **D6** = ERROR.
- [ ] Short leg / flat side → **square pad (left)**. ⚠️
- [ ] Solder one leg, check it's straight, then solder the other. Trim.

### Step 10: Electrolytic capacitor (C1)

- [ ] **C1 (100 µF)**: long leg into the **`+` hole (right)**, stripe facing **left**. ⚠️
- [ ] Push it down flat, solder and trim.

### Step 11: Buck converter (U3)

- [ ] **U3**: pin 1 (+Vin) into the **square pad (left)**. ⚠️
- [ ] Make sure it stands straight up. Solder one pin, adjust if needed, then solder the other two.

### Step 12: DE-9 connector (J1)

- [ ] Push **J1** fully down so it sits flat and the two mounting posts go through the board.
- [ ] Solder the **9 signal pins**, then the **two large mounting/shield tabs**. The tabs are connected to ground and need extra heat. Hold the iron longer and use plenty of solder. You may need to switch to a larger chisel-style tip if your soldering tip is too small.

### Step 13: Raspberry Pi Pico 2 (A1)

**If your Pico already has headers soldered on (Pico 2 H):** skip to the last checkbox.

**If you need to solder the headers onto the Pico:**

- [ ] Insert the two 20-pin headers into the **PCB**, **long pins down** (into the PCB) and **plastic strip on top**. Don't solder them to the PCB yet. Using the PCB as a jig keeps the headers perfectly straight and parallel.
- [ ] Lay the Pico on top of the headers, **USB facing the bottom edge**, components facing up. ⚠️
- [ ] Solder **one pin at each corner** of the Pico first. Check the Pico is sitting flat on the plastic strips, then solder all 40 pins on the Pico.
- [ ] Check for bridges between neighbouring pins.

**Then solder the Pico to the board:**

- [ ] With the Pico in place (USB facing the bottom edge), flip the board over.
- [ ] Solder all 40 header pins on the **back of the PCB**. Again, do the corners first and check everything is flat.
- [ ] Trim any long pins on the back if needed.

> [!NOTE]
> The 3-pin debug header at the top of the Pico ("DEBUG") is not used by this board and doesn't need to be soldered.

### Step 14: Clean up (optional)

- [ ] Scrub the back of the board with isopropyl alcohol and a toothbrush to remove flux residue. This makes inspection much easier.

---

## Part 5: Checks Before Power-On

**Don't skip this.** Five minutes with a multimeter can save the whole board.

### Visual inspection

- [ ] Look at every joint on the back of the board (a magnifying glass or phone camera zoom helps). Each should look like the **good joint** in the [primer table](#what-good-and-bad-joints-look-like).
- [ ] Look especially closely at **U1, U2, J1 and the Pico** for solder bridges between neighbouring pins.
- [ ] Check that no clipped leg is stuck to the board.
- [ ] Re-check every ⚠️ polarized part against [Part 3](#part-3-orientation-guide):
  - [ ] D1 band up, D2 and D4 bands right
  - [ ] LED flats/short legs on the left
  - [ ] C1 stripe on the left
  - [ ] U1 notch up, U2 notch down
  - [ ] U3 pin 1 on the left
  - [ ] Pico USB at the bottom edge
- [ ] Confirm **R1 is NOT fitted**.

### Multimeter short-circuit checks

Set your multimeter to **continuity** (beep) mode. With **no power connected**, check that there is **no short** (no continuous beep) between each power rail and ground:

| Check | Probe 1 | Probe 2 (GND) | Expected |
|---|---|---|---|
| 12 V input | U3 **pin 1** (left, square pad) | U3 **pin 2** (middle) | No continuous beep |
| 5 V rail | U3 **pin 3** (right) | U3 **pin 2** (middle) | No continuous beep |
| 3.3 V rail | Pico **pin 36** (3V3) | Pico **pin 38** (GND) | No continuous beep |

A **brief chirp** that stops is normal: that's the capacitors charging. A **continuous beep** means there's a short. Find and fix it before going any further.

---

## Part 6: First Power-On

### Power from a bench supply (recommended)

1. Connect the **DE-9 to terminal block adapter** to J1.
2. Set the bench supply to **12 V** with the current limit at about **100 mA**.
3. Connect **+12 V to DE-9 pin 9** and **GND to DE-9 pin 3** on the terminal block.
4. Turn the supply on and watch the current:
   - **Normal:** current settles at a small value.
   - **Problem:** current jumps straight to the limit. **Turn off immediately** and recheck Part 5.
5. With the multimeter on **DC volts**, measure:
   - U3 pin 3 to GND: about **5 V**
   - Pico pin 36 (3V3) to GND: about **3.3 V**
6. The **POWER LED (D3)** should light up.

### If you used IC sockets

Turn the power **off**, then insert U1 and U2 into their sockets:

- **U1 notch up**, **U2 notch down**. ⚠️
- Straighten the legs first (see Step 7), line up every pin with its hole, and press down evenly with your thumb.

Power on again and repeat the checks above.

### Bench testing the CAN bus

For testing on the bench without a car, fit the **120 Ω termination resistor across CAN-H (pin 7) and CAN-L (pin 2)** on the terminal block adapter. **Remove it before plugging into a vehicle.**

---

**Done!** Load the firmware onto the Pico and move on to software testing.
