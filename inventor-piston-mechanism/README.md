<h1 align="center">Piston Mechanism in Autodesk Inventor</h1>

<p align="center">
  A five-part slider-crank mechanism modeled from engineering drawings and assembled with joints and constraints.
</p>

<p align="center">
  <img alt="CAD: Autodesk Inventor" src="https://img.shields.io/badge/CAD-Autodesk%20Inventor-orange">
  <img alt="Course: ME151" src="https://img.shields.io/badge/Course-ME151-blue">
  <img alt="School: George Mason University" src="https://img.shields.io/badge/School-George%20Mason%20University-green">
</p>

<p align="center">
  <img src="images/parts-overview.png" alt="The five parts: wrist pin, link, crank, piston case, and piston" width="900">
</p>

## Overview

This was the Week 13 in-class assignment for ME151 (Practicum in Engineering) at George Mason University, Fall 2026. The goal was to practice two skills that go together: reading a dimensioned drawing to model a part accurately, and defining how parts connect so the assembly behaves like the real machine.

I modeled each part from its drawing in its own .ipt file, starting from the Standard (in).ipt template. All dimensions are in inches. Where a drawing left a dimension open, I picked a reasonable value that let the parts fit together. I then built the assembly (.iam) and tested it by dragging the crank around its pivot. Turning the crank moves the link, and the link slides the piston back and forth in the case bore.

## Parts

| Part | Preview | Description | CAD file |
| --- | --- | --- | --- |
| Wrist pin | <img src="images/wrist-pin.png" alt="Wrist pin" width="110"> | Solid cylinder, dia .50 and 1.88 long. Joins the piston to the link. | [Part1.ipt](cad/Part1.ipt) |
| Link | <img src="images/link.png" alt="Link" width="110"> | Flat bar, .25 thick, with rounded ends of dia .75. Two dia .50 holes sit 3.00 apart, center to center. One takes the wrist pin and the other takes the crank pin. | [Part3.ipt](cad/Part3.ipt) |
| Crank | <img src="images/crank.png" alt="Crank" width="110"> | Flat plate, .25 thick, with rounded ends of dia 1.00 and 1.00 between the end centers. A dia .50 pin on each end, one .25 long on one face and one .50 long on the opposite face. | [Part4.ipt](cad/Part4.ipt) |
| Piston case | <img src="images/piston-case.png" alt="Piston case" width="110"> | Block 2.25 wide and 2.75 long with a dia 2.00 bore. A .75 thick arm on top brings the total height to 3.00 and runs out to 8.00 total length, ending in an R1.125 round with a dia .50 hole. This is the fixed frame, and the crank pivots on its arm. | [Part5.ipt](cad/Part5.ipt) |
| Piston | <img src="images/piston.png" alt="Piston" width="110"> | Hollow cylinder, dia 2.00 and 2.00 long, with a closed top and a .10 wall. Two internal bosses with a dia .50 hole and a .75 gap between them. The link sits in the gap and the wrist pin passes through all three. | [Part6.ipt](cad/Part6.ipt) |

## Assembly

The assembly, [Assembly1.iam](cad/Assembly1.iam), is built in the order the mechanism transmits motion.

1. The piston case goes in first. Inventor grounds the first component, so it stays fixed.
2. The piston goes in the bore with its closed end facing away from the arm.
3. The wrist pin goes through the piston bosses and the link, with the link in the .75 gap.
4. The link connects to the crank pin, and the crank connects to the hole in the case arm.

I added the joints and constraints one at a time and tested each before adding the next, so a mistake showed up right away. No part is positioned by eye. The only free motion left is rotation of the crank, so dragging the crank drives the link and slides the piston. A crank throw of 1.00 gives the piston a stroke of 2.00.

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

## Repository structure

```
inventor-piston-mechanism/
├── README.md
├── .gitignore
├── .gitattributes
├── cad/
│   ├── Assembly1.iam
│   ├── Part1.ipt
│   ├── Part3.ipt
│   ├── Part4.ipt
│   ├── Part5.ipt
│   └── Part6.ipt
└── images/
    ├── parts-overview.png
    ├── wrist-pin.png
    ├── link.png
    ├── crank.png
    ├── piston-case.png
    └── piston.png
```

## Opening the project

Download or clone the repository and open `cad/Assembly1.iam` in Autodesk Inventor. The assembly links to the part files, so keep everything in `cad/` together. Drag the crank to see the motion. The free student version of Inventor can open these files.
