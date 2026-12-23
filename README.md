# Cartesian pick-and-place machine

![Cartesian pick-and-place assembly rendered in Autodesk Fusion](https://raw.githubusercontent.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/main/assembly-render.png)

A two-axis gantry for moving a small rigid part between two fixed stations. A timing belt drives horizontal travel, a lead screw raises the gripper, and custom plates connect the guides, motors and gripper.

This is a digital mechanical-design project in Autodesk Fusion. The machine has not been fabricated or load-tested.

[Portfolio PDF](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/Cartesian_PickPlace_Portfolio.pdf) · [Full motion video](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/pick-place-cycle.mp4) · [Assembly drawing PDF](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/Assembly.pdf)

## Motion preview

![Animated preview of the pick, lift, transfer, place and return sequence](https://raw.githubusercontent.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/main/pick-place-cycle.gif)

The preview loops through the full cycle. The [original MP4](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/pick-place-cycle.mp4) is available at 1280 × 960 resolution. Workpiece motion is manually keyed; this is a kinematic demonstration, not a contact simulation.

## Design targets

| Item | Design value |
|---|---:|
| Horizontal travel | 300 mm |
| Vertical lift | 150 mm |
| Payload used for sizing | 0.5 kg |
| Horizontal speed | 100 mm/s |
| Lift speed | 50 mm/s |
| Overall envelope | 520 × 527 × 320 mm |
| Calculated sequential cycle | 19.8 s |

The payload is an analytical design case, not a tested capacity. The cycle calculation excludes sensing, settling and brake sequencing. Global **+Y is upward** in the CAD model; the base lies in the XZ plane.

## Mechanical layout

- **Horizontal drive:** GT2 belt, 20-tooth pulley and StepperOnline 17HS19-2004S1 stepper motor.
- **Lift:** Tr8×8(P2) lead screw, with 8 mm travel per revolution, driven by an Oriental Motor PKP244D15M.
- **Guides:** MGN12 rails and MGN12H blocks on both axes.
- **Gripper:** DH Robotics PGEA-100-26 without brake, with custom offset fingers and friction pads.
- **Frame:** 6061 aluminium tube and plate, designed for TIG-welded construction.

The lift motor's power-off brake is intended for static holding after the axis stops. It is not a qualified dynamic or safety brake, and the screw is not assumed to be self-locking.

## Engineering checks

The portfolio summarizes the moving masses, motor torque and gripping force. Inputs and limitations are stated alongside the sizing results.

The main sizing results are:

| Check | Calculated selection requirement | Reference or proposed setting |
|---|---:|---:|
| Horizontal motor at 150 rpm | 0.076 N·m | 0.42 N·m reference torque |
| Lift motor at 375 rpm | 0.181 N·m | About 0.30 N·m from the reference curve |
| Gripping force | 50.4 N per jaw | Proposed 60 N per jaw |

Motor selection requirements include a factor of two on estimated operating torque. The lift assumes 30% screw efficiency. The grip requirement includes a fourfold handling allowance and assumes a pad friction coefficient of 0.20. These assumptions need physical checks before confirming performance.

## Assembly drawing

[![Annotated assembly drawing with orthographic and isometric views](https://raw.githubusercontent.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/main/assembly-drawing.png)](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/Assembly.pdf)

Click the drawing to open the [full-size vector PDF](https://github.com/AkulVerma404/Cartesian-Pick-and-Place-Robot-CAD/blob/main/Assembly.pdf). This is the revised native Fusion assembly sheet, preserved as exported. It is an engineering reference, not a manufacturing release. Custom plate views are included in the portfolio.

## Motion and verification

The demonstration uses recorded CAD poses. Workpiece movement is manually keyed rather than solved through contact or friction. The 21.4 s clip includes presentation time before and after the nominal 19.8 s cycle.

The native and STEP exports were reopened during project verification. Clearance was checked at 127 sampled poses with intended fits and contacts treated separately. Sampling does not establish continuous collision clearance.

The portfolio PDF contains its own video and has no links to local files. Use desktop Adobe Acrobat Reader for embedded playback; browser previews may show only the poster. The separate MP4 provides direct access to the clip.

## Work still required before a physical build

- Finish belt tension adjustment, end clamps and working-tension checks.
- Confirm screw, nut, support and coupling fits, speed limits and load ratings.
- Test pad friction and obtain limits for the custom fingers.
- Detail welds, rail mounting datums, tolerances and fastener engagement.
- Add cable routing, limit switches, homing, guards and power-loss measures.
- Measure complete-machine deflection and positioning performance.

The beam and backplate calculations cover only simplified parts of the load path. They do not establish full-machine stiffness, positioning accuracy or safety. No FEA or physical performance testing is claimed.

## Component references

- [HIWIN miniature linear guides](https://hiwin.co.uk/wp-content/uploads/2017/05/CRD-Hiwin-Linear-guides-MG-series.pdf)
- [StepperOnline 17HS19-2004S1 torque curve](https://files.omc-stepperonline.com/17HS19-2004S1_Torque_Curve.pdf)
- [Oriental Motor PKP series](https://www.orientalmotor.com/products/pdfs/2023-2024/610_PKP_Series.pdf)
- [DH Robotics PGEA/PGIA catalogue](https://en.dh-robotics.com/wp-content/uploads/2025/06/DH_PGEAPGIA-catalog_V255.pdf)

## Role and scope

Akul Verma. AI tools assisted the CAD development, calculations and documentation. This repository records the digital design and its engineering assumptions; it does not represent a fabricated or certified machine.
