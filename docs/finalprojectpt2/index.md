# Final Project Pt. 2 – Rotary Medical Tube Cutter

<img src="cad_side_view.png" alt="side view of the second prototype: barrel riding on rollers inside the frame, with the carriage housing on the right" style="display:block; max-width:100%; max-height:600px; margin:1em auto; border-radius:4px;">

## Objective

Week 2 is refinement and the final presentation. The goal is to take what we learned from the first prototype, fix what didn't work, and manufacture a finished prototype that uses at least two of the three processes from class. This version uses all three: FDM, SLA on the Form 4, and the laser cutter.

The problem, research, and first prototype are covered in [Final Project Pt. 1](../finalprojectpt1/index.md). In short, we are building a rotary cutter for medical tubing used in quality control. The existing pneumatic cutter chops straight down, so it crushes thin, soft tubes, and its blade is exposed. Our design spins an enclosed razor blade around a fixed tube and feeds it slowly into the wall, so only a small section of the wall is being cut at any moment.

There are two ways to cut around a tube: spin the tube against a fixed blade, or spin the blade around a fixed tube. We chose to spin the blade. Spinning the tube would put the whole length of the tube in torsion, which takes a lot of torque with soft tubing, and a long tube would flop around as it spins.

## Peer Feedback

<!-- TODO: add images of the peer feedback from the worksheet. -->

<!-- TODO: individual reflection on the feedback: what was said, what we agreed with, and what we changed because of it. -->

## Refinement

The first prototype showed that the barrel could rotate on rollers and that a lobe could drive the blade inward. It had no way to feed a tube through or hold it, though, so the main goal of this iteration was to build on that motion and turn it into something that can actually cut a tube.

### What Changed

| Area | Prototype 1 | Prototype 2 | Why |
|---|---|---|---|
| Tube path | None, motion demo only | Tube feeds through the center of the barrel | Needed to make a real cut |
| Tube holding | None | Geared clamp based on a four-bar linkage | Holds the tube centered so it can't spin with the blade |
| Blade depth | Sliding depth slide pushed by a lobe | Flexure that bends to move the blade | Printed sliding parts can't hold the tolerances a slide needs |
| Carriage mounting | Bolted into the side of the barrel | Two laser-cut plates that fit into the barrel and hold the parts together | Uses the laser cutter's precision for the tight-fit parts |
| Blade clamp | FDM | SLA (Form 4) | Small, precise part that holds the razor blade |

**Flexure instead of a slide.** The first prototype pushed a depth slide along a printed track. For a slide to move smoothly without play it needs a tight, consistent clearance, and that isn't achievable with printed parts. A flexure removes the problem because there is no gap at all: the part bends elastically to move the blade toward the tube and springs back when released. It would not be ideal in a production version, where a machined slide would be stiffer and more repeatable, but it works far better for a printed prototype.

**Tube clamp.** We considered many approaches to holding the tube and settled on a mechanism similar to a four-bar linkage. Gears link the two sides of the clamp so both jaws always sit the same distance from the center of rotation. This makes the clamp self-centering: any tube in the 0.21 to 0.40 in range ends up on the barrel's axis. That matters because the blade depth is set relative to the axis, so an off-center tube would get cut deeper on one side of the revolution than the other.

**Plate-mounted carriage.** Instead of bolting the carriage into the side of the barrel, two plates now fit into the barrel and sandwich the parts between them. The plates are laser cut from 1/4 in plywood. The laser cuts much more accurate outlines and hole positions than an FDM print, and the sliding parts need those tight tolerances.

<!-- TODO: any other changes from testing the first prototype, e.g. did the 15° lobe bind, was the roller layout changed because of it? -->

### CAD

<div style="display:flex; gap:12px; align-items:stretch; margin:1em 0;">
  <img src="cad_front_view.png" alt="front view of the assembly: square frame around the barrel ring, with a cross-shaped plate and center hole for the tube" style="flex:1 1 0; min-width:0; height:350px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
  <img src="cad_upright_v2.png" alt="updated upright with a semicircular cradle for the barrel and a center post with a split block on top" style="flex:1 1 0; min-width:0; height:350px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
</div>

<div style="display:flex; gap:12px; align-items:stretch; margin:1em 0;">
  <img src="cad_roller_layout.png" alt="roller layout sketch: four rollers spaced 30 degrees apart under the barrel, dimensions in inches" style="flex:1 1 0; min-width:0; height:400px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
</div>

The barrel sits on eight rollers around the frame, four in each half. The layout sketch shows the four in the lower half, spaced 30° apart. The sketch dimensions (in inches) set the roller pin holes, roller diameter, and the two barrel diameters the rollers are located from.

<!-- TODO: CAD views of the flexure, the tube clamp with its gears, and the carriage plates. Add a download link to the final STL/STEP like in Pt. 1. -->

### Parametric Design

The carriage and clamp were modeled entirely around parameters, so almost every dimension can be changed from a variable table instead of editing sketches. There are dozens of them. One example is the set of variables for the threaded insert holes:

| Variable | Controls |
|---|---|
| `#tap_d` | Tap hole diameter |
| `#hs_d` | Insert hole diameter |
| `#hs_dep` | Insert hole depth |

<!-- TODO: confirm the descriptions above match what each variable actually drives. -->

Every insert hole in the carriage and clamp references these variables. If the first test fit showed the holes were too tight or too loose for the inserts, changing one value would update every hole at once, and the parts could be re-exported and reprinted without editing each one.

<!-- TODO: screenshot of the variable table. -->

## Manufacturing

### Laser Cutting

<div style="display:flex; gap:12px; align-items:stretch; margin:1em 0;">
  <img src="laser_inkscape_layout.png" alt="Inkscape layout with three rectangular tabbed plates and two round plates with slots and a center hole" style="flex:1 1 0; min-width:0; height:300px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
  <img src="laser_epilog_job.png" alt="Epilog job manager with the cut paths overlaid on the camera view of the plywood, vector process at 15 percent speed, 100 percent power, 3 cycles" style="flex:1 1 0; min-width:0; height:300px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
</div>

The flat parts were laid out in Inkscape: two round plates that fit into the barrel and three rectangular plates with tabs. The drawing was sent to the Epilog laser (LA 3) and lined up on the camera view of the plywood sheet.

| Setting | Value |
|---|---|
| Machine | Epilog, LA 3 |
| Material | Plywood, 0.25 in |
| Process | Vector |
| Speed / Power / Frequency | 15% / 100% / 100% |
| Cycles | 3 |
| Vector sorting | Inside-out |
| Focus | Plunger |
| Estimated run time | 22 min 37 s |

Inside-out sorting cuts the holes and slots before the outlines, so each part is still held in the sheet while its inner features are cut and can't shift. The job ran three passes at low speed to get through the full 1/4 in of plywood.

<!-- TODO: was kerf compensated in the drawing? The job offset is 0, so if the fit-critical slots were not adjusted for kerf (see Pt. 1 research), note how the fit turned out. -->

<video src="laser_cut_1.mp4" controls muted loop playsinline preload="metadata" style="display:block; max-width:100%; max-height:600px; margin:1em auto; border-radius:4px;">
  Your browser doesn't support HTML5 video.
</video>

<div style="display:flex; gap:12px; align-items:stretch; margin:1em 0;">
  <video src="laser_cut_2.mp4" controls muted loop playsinline preload="metadata" style="flex:1 1 0; min-width:0; max-height:500px; border-radius:4px;">
    Your browser doesn't support HTML5 video.
  </video>
  <video src="laser_cut_3.mp4" controls muted loop playsinline preload="metadata" style="flex:1 1 0; min-width:0; max-height:500px; border-radius:4px;">
    Your browser doesn't support HTML5 video.
  </video>
</div>

### SLA Printing

<div style="display:flex; gap:12px; align-items:stretch; margin:1em 0;">
  <img src="sla_preform_blade_clamp.png" alt="PreForm with the blade clamp plate on supports and a raft on the Form 4 build plate, 27 minute print" style="flex:1 1 0; min-width:0; height:400px; object-fit:contain; background:#f5f5f5; border-radius:4px;">
</div>

The blade clamp plate on the carriage is the SLA part. It is small and has to hold the razor blade flat and in the right place, so it benefits from SLA's fine detail and even strength in every direction. It takes up a small corner of the Form 4 build plate, well under the one-quarter limit.

| Setting | Value |
|---|---|
| Printer | Formlabs Form 4 |
| Material | Grey V5 |
| Layer thickness | 0.100 mm |
| Layers | 159 |
| Print time | 27 min |
| Volume (model / supports / raft) | 0.76 / 0.43 / 1.84 mL (3.03 mL total) |
| Support touchpoints | 52 |

**Shrinkage.** As covered in the [Pt. 1 research](../finalprojectpt1/index.md#sla-shrinkage), SLA parts shrink about 0.5% to 2% during post-cure. PreForm compensates for this by default, but only if the wash and cure steps are followed. For the clamp plate, the fit that matters is the screw holes that hold the blade, so those are what need to be checked against the hardware after curing.

<!-- TODO: describe the wash/cure that was done and the fit check, and add the measured result, e.g. hole diameter or plate length before vs. after cure compared to CAD. -->

### FDM Printing

<!-- TODO: which parts were FDM printed (barrel, rollers, uprights, flexure, clamp, gears?), printers, material, layer height, infill, print times. A table like the one in Pt. 1 works well. Add slicer screenshots. -->

## Final Prototype

<!-- TODO: photos of the assembled prototype from a few angles, plus a close-up of the clamp holding a tube and the blade carriage. -->

<!-- TODO: test results: did it cut a tube? Photo of a cut face compared to one from the pneumatic cutter would be ideal. -->

## Assembly and Use Instructions

### Replacing the Blade

1. Rotate the barrel 90° to reach the blade mounting hardware.
2. Unscrew the two screws holding the blade in place and remove the blade. The carriage takes a Derby Professional single-edge razor blade.
3. Install the new blade, reinstall the two screws, and make sure the blade is held securely before use.

### Making a Cut

1. Insert the tube through the center of the barrel.
2. Release the clamp so it closes on and secures the tube.
3. Rotate the barrel while slowly applying pressure to the push rod to bring the blade into the cutting zone.
4. Once the blade contacts the tube, keep the pressure light and consistent and let the slicing motion make the cut. Pushing harder just squeezes the tube, which is what this design is meant to avoid.

<!-- TODO: assembly steps for building the cutter from its parts, if needed beyond the CAD. -->

## Presentation

<img src="presentation_slide.png" alt="one-slide project summary: why the blade rotates instead of the tube, what the cutter does, its three components (carriage, cylinder, clamp), and CAD figures of the section view, clamp, carriage, roller layout, and full assembly" style="display:block; max-width:100%; margin:1em auto; border-radius:4px;">

The slide covers the main design decision, what the cutter does, and the three main assemblies:

- **Carriage:** holds the razor mechanism and the structure inside the cylinder.
- **Cylinder:** the rotating barrel, which sits on eight rollers around the frame.
- **Clamp:** holds the tube centered while the blade spins around it.

## Final Video

<!-- TODO: 1–2 minute video covering the problem and motivation, the manufactured solution, and how FDM and SLA were used. -->

## Deliverables

| Requirement | Where |
|---|---|
| Clearly defined problem solved with 3D printing | [Pt. 1: Problem Selection](../finalprojectpt1/index.md#problem-selection) |
| Uses both FDM and SLA (Form 4) | [SLA Printing](#sla-printing), [FDM Printing](#fdm-printing) |
| SLA print about a quarter of the Form 4 plate or less | [SLA Printing](#sla-printing) |
| Refined 3D model | [CAD](#cad) |
| Printed prototype | [Final Prototype](#final-prototype) |
| SLA shrinkage research | [Pt. 1: SLA Shrinkage](../finalprojectpt1/index.md#sla-shrinkage) |
| Modifications based on testing and feedback | [Refinement](#refinement) |
| Final 3D model with design improvements | [CAD](#cad) |

## Lessons Learned

The biggest lesson from this iteration was designing around what the process can actually do. A sliding fit looks simple in CAD, but printed parts can't hold the clearance it needs, so we replaced the slide with a flexure that doesn't need a clearance at all. The parts that do need tight tolerances moved to the laser cutter and the Form 4, which are better suited to them.

<!-- TODO: anything else learned from assembly and testing, and what would change in the next loop of the spiral (e.g. a machined slide, motorized rotation and feed). -->

**Time:** <!-- TODO --> hours were spent on this assignment.
