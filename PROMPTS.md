# Prompt Log

Every prompt used to build this project, and whether it worked.

| # | Date | Goal | Worked? |
|---|------|------|---------|
| 1 | 28 Nov 2026 | First version: grid, parts, nodal-analysis solver | ✏️ fill in |
| 2 | 30 Nov 2026 | Make the design modern and attractive | ✏️ fill in |
| 3 | 4 Dec 2026 | Make resistor and source values editable | ✏️ fill in |
| 4 | 5 Dec 2026 | Change colour to emerald green and font to Poppins | ✏️ fill in |
| 5 | 6 Dec 2026 | Improve it and make it very professional | ✏️ fill in |
| 6 | 6 Dec 2026 | Add a button that saves the output values as a PDF | ✏️ fill in |

---

## Prompt 1 – First version
**Date:** 28 Nov 2026
**AI used:** Claude

**Prompt:**
> Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.

**What the AI did:** Explained the structure (data, editor, drawing, solver), then wrote `index.html` with a grid editor and a modified nodal analysis solver.

**Test:** 12 V source, two 1 kΩ resistors in series.
- Hand calculation: I = 12 / 2000 = 6 mA, middle node = 6 V
- Simulator result: ✏️ fill in

**Worked?** ✏️ fill in (yes / no, and what you fixed)

---

## Prompt 2 – Visual redesign
**Date:** 30 Nov 2026
**AI used:** Claude

**Prompt:**
> Can make it more beautiful and attractive and modern if possible by updating the code u send

**What the AI did:** Restyled the page with cards, a segmented toolbar, copper wires, voltage badges on the circuit, result cards and dark mode. The solver maths did not change; `solve()` now returns data instead of text.

**Test:** Re-ran the 12 V series test.
- Simulator result: ✏️ fill in

**Worked?** ✏️ fill in

---

## Prompt 3 – Editable values
**Date:** 4 Dec 2026
**AI used:** Claude

**Prompt:**
> Can change it so that values resistors can be change able and same goes to every thing

**What the AI did:** Added a "Component values" panel. Every resistor and source gets a row with a name box, a number box, a unit dropdown (Ω / kΩ / MΩ or mV / V / kV) and a delete button. After pressing Run, changing any value re-solves the circuit live. Tapping a part with the Edit tool jumps to its row. The solver itself did not change.

**Test:** 12 V source with R1 = 1 kΩ and R2 = 1 kΩ, then changed R1 to 2 kΩ.
- Hand calculation: I = 12 / 3000 = 4 mA, N2 = 4 mA × 1 kΩ = 4 V
- Simulator result: ✏️ fill in

**Worked?** ✏️ fill in

---

## Prompt 4 – Colour and font
**Date:** 5 Dec 2026
**AI used:** Claude

**Prompt:**
> I want to do some changes like change in color and font (chose: emerald green, Poppins font)

**What the AI did:** Changed the accent colour to emerald green (with a green-tinted background in light and dark mode) and switched the font from Inter to Poppins. Only CSS and font names changed; the solver and editor code are untouched.

**Test:** Reload the site, tap 12 V test then Run.
- Expected: 6 mA, N2 = 6 V (unchanged)
- Simulator result: ✏️ fill in

**Worked?** ✏️ fill in

---

## Prompt 5 – Professional upgrade
**Date:** 6 Dec 2026
**AI used:** Claude

**Prompt:**
> Can u improve it more and make it very professional

**What the AI did:** Fixed the stretched canvas and made it sharp on phone screens, added undo / redo, save / load (circuit.json) and autosave, added a verification box after each solve (power supplied vs dissipated, and the KCL residual), made source power signed, and escaped names so loaded files cannot inject HTML. The nodal analysis itself did not change.

**Test:** Voltage Divider preset (12 V, 1 kΩ, 1 kΩ).
- Hand calculation: I = 12 / 2000 = 6 mA, N2 = 6 mA × 1 kΩ = 6 V, total power = 12 V × 6 mA = 72 mW
- Simulator result: ✏️ fill in

**Worked?** ✏️ fill in

---

## Prompt 6 – Save results as PDF
**Date:** 6 Dec 2026
**AI used:** Claude

**Prompt:**
> Can u add a button that save the output values as pdf

**What the AI did:** Added a "Save PDF" button next to "Export CSV" (it appears after you simulate). It uses the jsPDF library from cdnjs to build an A4 report with a picture of the circuit, a components table, node voltages, branch currents with power, and the verification result. The solver did not change.

**Test:** Voltage Divider preset, then Save PDF.
- Expected in the PDF: N1 = 12 V, N2 = 6 V, 6 mA through V1, R1 and R2, 72 mW supplied
- Result: ✏️ fill in

**Worked?** ✏️ fill in
