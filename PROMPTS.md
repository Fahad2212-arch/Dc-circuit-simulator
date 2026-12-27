# Prompt Log

AI assistant used: **Claude** (the code in prompt 5 came from another AI assistant, see below).
Dates are approximate; check them against the commit history.

| # | Date | What I asked for | Worked? |
|---|------|------------------|---------|
| 1 | 28 Nov | First version: grid, parts, nodal analysis solver | Yes, after one fix |
| 2 | 30 Nov | Make it look modern and attractive | Yes |
| 3 | 4 Dec | Make resistor and source values editable | Yes |
| 4 | 5 Dec | Change colour and font | Yes, later replaced by #5 |
| 5 | 6 Dec | Save another AI's version as `index.html` | Yes |
| 6 | 6 Dec | Make it more professional | Yes, but preset gave wrong value (see #7) |
| 7 | 6 Dec | Fix the voltage divider preset | Yes |
| 8 | 6 Dec | Add a button that saves results as PDF | ✏️ confirm |
| 9 | Dec | Add movable wires and current flow animation | ✏️ confirm |
| 10 | Dec | Add zoom, voltmeter, ammeter and op amp | ✏️ confirm |
| 11 | Dec | Also add AC supply and inductor | ✏️ confirm |
| 12 | 22 Dec | Check my demo checklist and add what is missing | ✏️ confirm |

---

## 1. First version
**Prompt (from the course brief):**
> Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.

**Result:** Got `index.html` with a grid editor and a nodal analysis solver (modified nodal analysis, because of the voltage source).
**Test:** 12 V with two 1 kΩ resistors. By hand: I = 12 / 2000 = 6 mA, middle node = 6 V.
**Bug found:** my GitHub Pages site showed only the README. The file had been uploaded as `index (1).html`. Renaming it to `index.html` fixed it.

## 2. Modern look
**Prompt:** "Can make it more beautiful and attractive and modern if possible by updating the code u send"
**Result:** New card layout, toolbar, result cards, dark mode. The solver was not changed.

## 3. Editable values
**Prompt:** "Can change it so that values resistors can be change able and same goes to every thing"
**Result:** Added a component values panel: every resistor and source has a name box, a number box and a unit dropdown. Results update live after Run.
**Test:** 12 V, R1 = 2 kΩ, R2 = 1 kΩ. By hand: I = 4 mA, N2 = 4 V. The simulator matched.

## 4. Colour and font
**Prompt:** "I want to do some changes like change in color and font" (I chose emerald green and Poppins)
**Result:** Emerald green theme and Poppins font. Only CSS changed. This version of the file was replaced in #5.

## 5. Another AI's version
**Prompt:** "Can u convert it to index .html file" (I pasted code for "CircuitLab DC")
**Note:** This code was written by another AI assistant, not by me. It uses the same modified nodal analysis idea and added presets, a theme button and CSV export.
**Result:** Saved as `index.html` without changes.

## 6. More professional
**Prompt:** "Can u improve it more and make it very professional"
**Result:** Fixed the stretched grid on phones and made it sharp, added undo / redo, save / load (`circuit.json`) with autosave, and a verification box (power supplied = power dissipated, KCL residual). Names are now escaped so a loaded file cannot inject HTML.
**Problem:** the Voltage Divider preset used R2 = 2 kΩ and gave 4 mA, not the 6 mA I expected from the course test.

## 7. Fix the preset
**Prompt:** "In voltage divider R 2 is 1k ohm becuz value should be 6ma"
**Result:** Changed R2 in the preset to 1 kΩ.
**Test:** N1 = 12 V, N2 = 6 V, 6 mA, 72 mW supplied = 72 mW dissipated. Matches my hand calculation.

## 8. PDF report
**Prompt:** "Can u add a button that save the output values as pdf"
**Result:** Added a Save PDF button (uses jsPDF from cdnjs). The report has a picture of the circuit, component values, node voltages, branch currents with power, and the verification result.
**Test:** ✏️ write what you saw after opening the PDF on your phone.

## 9. Movable wires and current flow animation
**Prompt:** "I need to update my file it should include these features movable wires and current flowing animations."
**Result:** Added a Move tool (key M): drag a part to move it, or drag the dot at the end of a wire or part to stretch it, and everything joined at that point follows. Added animated dots along every wire and part that show the direction of current (faster and bigger for more current), the current value next to each part, and a Flow On/Off button. The solver now also works out the current in each wire using KCL.
**Test:** Voltage Divider preset (12 V, 1 kΩ, 1 kΩ). By hand: 6 mA everywhere in the loop, so the dots should move from the + of V1 through R1, down through R2 and back along the bottom wire.
- What I saw: ✏️ fill in

## 10. Zoom, voltmeter, ammeter, op amp
**Prompt:** "I want to add a thing in my code like it can zoom in or out the circuit also add Ac supply,inductor,op amp ,voltmeter and ammeter"
**Result:** Zoom in/out/fit buttons, mouse wheel, pinch and a Pan tool. Ammeter (modelled as a 0 V source in series, so it adds one extra row to the matrix), voltmeter (reads the voltage between two nodes, draws no current) and an ideal op amp (extra equation V+ = V−, output current is a free unknown). Added an Inverting Op Amp preset (gain −10).
**Test:** Inverting op amp preset: 1 V in, Rin = 1 kΩ, Rf = 10 kΩ. By hand: Vout = −10 V and the ammeter reads 1 mA.
- What I saw: ✏️ fill in

## 11. AC supply and inductor
**Prompt:** "I am including it because now I need these too"
**Note:** The course brief says DC only (no AC, no inductors). I added these because I decided I need them. Check with the teacher that this is allowed.
**Result:** AC source (peak voltage and frequency) and inductor. When the circuit has an AC source the solver runs a second analysis with complex numbers (phasors): the inductor is j·ω·L and the DC sources are set to 0 V. The complex system is solved as a real system of twice the size, using the same Gaussian elimination. The DC result is unchanged, and the inductor is a short circuit in DC. Added an AC RL preset. The flow dots swing back and forth for AC current (slowed down so you can see it).
**Test:** AC RL preset: 5 V peak, 1 kHz, R = 100 Ω, L = 10 mH. By hand: XL = 2π·1000·0.01 = 62.83 Ω, |Z| = 118.1 Ω, I = 5 / 118.1 = 42.3 mA at −32.1°, and the inductor voltage = 42.3 mA × 62.83 Ω = 2.66 V.
- What I saw: ✏️ fill in

## 12. Demo checklist
**Prompt:** "Check the picture and check the website you made the things which are not in website update it with this one" (a photo of the demo checklist)
**Result:** Compared the checklist with the site. Delete, undo, save / load, moving dots, live labels and the extras were already there. Rotate and Switch were missing and are now in `index.html`: the Rotate tool turns a part 90° clockwise about its first terminal; the Switch is a part that is a 0 V link when closed and no connection when open, and it flips with the Inspect tool or its button in the value panel while the simulation keeps running.
**Test:** Switch Circuit preset (12 V, 1 kΩ + 1 kΩ). By hand: closed = 12 / 2000 = 6 mA, open = 0 mA.
- What I saw: ✏️ fill in

---

## What I checked myself
- 12 V with 1 kΩ + 1 kΩ: 6 mA and N2 = 6 V (by hand, then in the simulator)
- 12 V with 2 kΩ + 1 kΩ: 4 mA and N2 = 4 V
- Error messages: removed the ground and got "Reference ground missing"

## Other help (not code)
Asked the AI how to set up the GitHub repo and Pages, why my site was blank, how modified nodal analysis works, and how to prepare for the viva.
