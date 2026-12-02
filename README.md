# Piston mechanism in Autodesk Inventor

A five-part slider-crank mechanism modeled in Autodesk Inventor from engineering drawings, then assembled with joints and constraints so that turning the crank slides the piston back and forth in its case.

![Finished assembly](images/assembly-isometric.png)

## About the assignment

This was the Week 13 in-class assignment for ME151 (Practicum in Engineering) at George Mason University, Fall 2026. The goal was to practice two skills that go together: reading a dimensioned drawing to model a part accurately, and defining how parts connect so the assembly behaves like the real machine.

I modeled each part from its drawing in its own .ipt file, starting from the Standard (in).ipt template. All dimensions are in inches. Where a drawing left a dimension open, I picked a reasonable value that let the parts fit together. I then built the assembly (.iam) and tested it by dragging the crank around its pivot.

## The parts

### Wrist pin

A solid cylinder, dia .50 and 1.88 long. It joins the piston to the link.

![Wrist pin](images/wrist-pin.png)

### Link

A flat bar, .25 thick, with rounded ends of dia .75. Two dia .50 holes sit 3.00 apart, center to center. One hole takes the wrist pin and the other takes the crank pin.

![Link](images/link.png)

### Crank

A flat plate, .25 thick, with rounded ends of dia 1.00 and 1.00 between the end centers. Each end has a dia .50 pin. One pin is .25 long on one face and the other is .50 long on the opposite face, so one pin fits the case arm and the other carries the link.

![Crank](images/crank.png)

### Piston case

A block 2.25 wide and 2.75 long with a dia 2.00 bore through it. A .75 thick arm on top brings the total height to 3.00 and runs out to 8.00 total length, ending in an R1.125 round with a dia .50 hole. The case is the fixed frame of the mechanism, and the crank pivots on its arm.

![Piston case](images/piston-case.png)

### Piston

A hollow cylinder, dia 2.00 and 2.00 long, with a closed top and a .10 wall. Inside are two bosses with a dia .50 hole through them, with a .75 gap between the bosses. The link sits in that gap and the wrist pin passes through all three.

![Piston](images/piston.png)

## The assembly

The assembly is built in the order the mechanism transmits motion.

1. The piston case goes in first. Inventor grounds the first component, so it stays fixed.
2. The piston goes in the bore with its closed end facing away from the arm.
3. The wrist pin goes through the piston bosses and the link, with the link in the .75 gap.
4. The link connects to the crank pin, and the crank connects to the hole in the case arm.

I added the joints and constraints one at a time and tested each before adding the next, so a mistake showed up right away. No part is positioned by eye. The only free motion left is rotation of the crank, so dragging the crank drives the link and slides the piston. A crank throw of 1.00 gives the piston a stroke of 2.00.

![Exploded view](images/assembly-exploded.png)

![Constraints in the model browser](images/constraints-browser.png)

### Motion check

The two positions below show the crank at opposite ends of its travel, with the piston at each end of its stroke.

| Crank at one end of travel | Crank at the other end |
| --- | --- |
| ![Position 1](images/motion-position-1.png) | ![Position 2](images/motion-position-2.png) |

## Tools

- Autodesk Inventor for part modeling, assembly, and motion testing
- The Standard (in).ipt template as the starting point for every part
- Engineering drawings (orthographic and isometric views with dimensions) as the source for each part

## Skills practiced

- Reading dimensioned drawings and turning them into 3D parts
- Building fully constrained sketches, and extruding, cutting, and adding holes from them
- Choosing reasonable values for dimensions the drawings leave open, so that parts fit
- Placing components in an assembly with joints and constraints instead of positioning by eye
- Testing an assembly by moving it, and tracing a part that moves wrongly back to a missing or conflicting constraint
- Organizing and naming files so an assembly that links to its parts opens correctly

## Files

The CAD files are in `cad/`:

- `Assembly1.iam` is the assembly
- `Part1.ipt`, `Part3.ipt`, `Part4.ipt`, `Part5.ipt` and `Part6.ipt` are the five parts

The assembly links to the part files, so keep them together in one folder. Open `Assembly1.iam` in Autodesk Inventor and drag the crank to see the motion. The free student version of Inventor can open these files.

Images are in `images/`.
