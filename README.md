# DC Circuit Simulator

A browser-based DC circuit simulator built with plain HTML, CSS and JavaScript using an AI coding assistant.

**Live demo:** https://fahad2212-arch.github.io/Dc-circuit-simulator

## Features
- Place DC sources, resistors, wires and ground on a grid
- Edit every resistor and source value (with units) in a values panel; results update live
- Solves the circuit with modified nodal analysis (G·V = I)
- Shows every node voltage and branch current
- Clear errors for a missing ground, a shorted source and a floating node
- Undo / redo, save and load circuits as files, and automatic saving in the browser
- Built-in checks: power balance and KCL residual after every solve
- Preset circuits (voltage divider, Wheatstone bridge, parallel split)
- Save a PDF report (circuit picture, component values, node voltages, currents, power) or export CSV
- Light and dark mode, works with mouse, touch and keyboard shortcuts
- Rotate tool (turns a part 90° clockwise) and a switch you can flip (Inspect tool or the button in the value panel), even while the simulation is running
- Move tool: drag a part, or drag the dot at the end of a wire to stretch it (connected parts follow)
- Animated current flow: dots move along wires and parts in the direction of current, faster and larger for more current; Flow button turns it off
- Zoom (buttons, wheel, pinch, + / − keys) and a Pan tool
Ammeter, voltmeter and an ideal op amp (inverting amplifier preset)
- AC source and inductor: a phasor AC analysis at the source frequency (peak values and phase), shown next to the DC result; the inductor is a short circuit for DC

## How to use
1. Pick a tool and tap two grid points to place a part (tap once for ground)
2. Change any value in the **Component values** panel, or tap a part with **Edit** to jump to it; use **Delete** to remove a part
3. Press **Run** to solve
4. Tap **12 V test** to load the series test circuit (expected current: 6 mA)

## How the solver works
1. Grid points joined by wires are merged into nodes; ground is node 0
2. The circuit is checked for a missing ground, shorted sources and floating nodes
3. Each resistor adds its conductance (1/R) to the G matrix; each voltage source adds one extra row
4. The system is solved with Gaussian elimination
5. Branch currents are found from I = (V₁ − V₂) / R

## Files
- `index.html` – the simulator
-  PROMPTS.md – every prompt used and whether it worked
## Roadmap
- [x] Setup and series circuit
- [x] Solver checked against 10 hand calculations
- [x] Full editor (undo, save and load done; rotate and switch still to do)
- [x] Current animation and live labels
- [x] Two extras
Demo checklist
[x]Rotate, delete and undo; save, reload and load give the same circuit and the same answer
[x]Switch: open = 0 mA, closed = 6 mA, flips while running (preset: Switch Circuit)
[x]Moving current dots (direction, faster for more current) and live voltage / current labels
[x]Extras: ammeter and voltmeter, power table, PDF report, CSV export, preset circuits
Semester project for Habib Wajid's course.
