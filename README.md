# LED Torch PCB

A small coin-cell LED torch, designed in KiCad 10. I made it to learn the full process from schematic to board layout.

I started from a beginner KiCad tutorial made for KiCad 8 and followed it in KiCad 10.

**Status:** design only. The board has not been built or tested yet.

![3D render of the board](images/3d-render.png)

*The switch (SW1) has no 3D model in this render, so only its pads are shown.*

## How it works

The battery, switch, resistor and LED are in one series loop. Pressing the switch closes the loop and lights the LED.

Battery + → SW1 → R1 → LED → Battery –

![Schematic](images/schematic.png)

## Parts

| Ref | Part | Footprint |
|---|---|---|
| BT1 | CR2032 coin cell holder (3 V) | Keystone 1058 |
| SW1 | Push button | E-Switch KS01Q01 |
| R1 | 220 Ω resistor | Axial, through-hole |
| D1 | 5 mm red LED | Through-hole |

## Choosing the resistor

Assuming a red LED with a forward voltage of about 2 V:

I = (3 V − 2 V) / 220 Ω ≈ 4.5 mA

This stays under the switch's 10 mA rating.

## PCB layout

![PCB layout](images/pcb.png)

- All tracks are on the front copper layer
- Custom rounded board outline with a hole beside the LED
- LED polarity marked on the silkscreen

## Problems I fixed

- **Reversed LED:** the LED was backwards in the schematic. The design rule check (DRC) did not flag it because the layout matched the schematic. I found it by tracing the current path, then corrected the symbol, updated the PCB and rerouted the tracks.
- **Stray track:** a track joined two unused switch pads and caused solder mask errors. I removed it.
- **Text on the wrong layer:** the + and – labels were on Edge.Cuts, the layer that defines where the board is cut. I moved them to the silkscreen.

## What I learned

- The difference between a schematic symbol and a PCB footprint
- What the copper, silkscreen and Edge.Cuts layers are for
- How to use DRC, and that passing it does not prove the circuit works

## Before building

- Confirm on the switch datasheet that pads 1 and 2 only connect when pressed
- Consider a latching or slide switch, since this one is momentary and listed as obsolete

## Opening the project

Open `Projects.kicad_pro` in KiCad 10.
