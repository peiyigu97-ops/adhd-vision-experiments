# Module A: PCB, fit and optical-design follow-up

This note summarizes the later local design appendices for the November 2026 Module A plan. It supplements the [original plan](../261106/module-a-pcb-design.md) and distinguishes proposed dimensions, CAD reasoning and physical verification.

## Why the board arrangement changed

A conventional spectacle temple has little free inner volume. In the paper design, an illustrative single-sided stack of 0.6 mm FR4, a 0.5 mm component and 0.1 mm solder allowance is about 1.2 mm high; a double-sided stack is about 1.8 mm. The assumed usable temple height of 1–2 mm has not been confirmed for the actual frame. A standard USB-C receptacle and a 0.96-inch OLED module were independently identified as larger than this packaging allowance. The OLED belongs near the front display optics rather than buried in a temple.

Three options were considered:

| Direction | Design intent | Principal risk |
| --- | --- | --- |
| R1: board-as-temple | A thin temple main board and front daughterboard connected with a flexible transition across the hinge | Mechanical bending of the board and durability of the hinge transition |
| R2: thicker custom temple | Keep a structural shell around the electronics | Greater volume and potential fit and balance compromise |
| R3: distribute into three modules | Fit modules around distinct sections of the frame | Extra interconnects, assembly complexity and reliability risks |

The proposal favored a two-board R1 arrangement, but the actual frame geometry, component selection, assembly tolerance, durability, total mass and weight distribution need measurement. The local materials include design schematics and a STEP/NX PCB export. They are not evidence of a fabricated or tested final PCB. The wireless route remains an optional later design direction, not a completed implementation.

## Proposed model-driven workflow

- **NX:** maintain dimensional source geometry, PCB outlines, assemblies, clearance checks and section drawings; compare measured real component dimensions against the model.
- **Rhino + Grasshopper:** iterate parameterized ray geometry, viewing cone and eye-box hypotheses using geometry imported from the dimensional source model.
- **KeyShot:** present components, materials and an explodable design view. A render is presentation evidence only.
- Transfer geometry through STEP from the source model and a DXF outline to EDA where appropriate. Verify units, component orientation, fit and assembly relationships after transfer.

This workflow is a proposal documented in the follow-up appendices; it does not establish completed interference analysis, optical performance or manufacturing verification. Neither geometric ray construction nor a render measures image quality, ghosting, distortion, brightness or contrast. The actual optical alignment and wearing experience require physical validation before a wearable design could be considered.

## Next checks

1. Measure free temple dimensions and hinge movement on the chosen frame; inspect bend clearance and cable passage.
2. Establish component keep-outs from actual package dimensions; verify EDA-to-CAD transfer.
3. Bench-test the proposed wired control path, then assemble and measure the front display. Only proceed to a custom board and flexible transition once fit and electronics are confirmed.
4. Independently evaluate optical mapping, projected image quality, comfort, safe use and mechanical durability. Do not infer these from CAD or the earlier display bench test.

Reference examples such as Arduglasses inform the structural exploration; reference images and third-party fabrication files are not republished here.

