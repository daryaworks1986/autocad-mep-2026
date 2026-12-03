<h1 align="center">Autocad Mep 2026 - Building Services Design Software on Windows 10/11</h1>

<p align="center"><i>Autocad Mep 2026 is a building services design application from Autodesk for mechanical, electrical, and plumbing engineering work on Windows. It combines ductwork layout, piping, and electrical circuiting in one drafting environment so teams can model systems and check them for clashes before construction begins.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-1668b0?style=flat" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Autocad Mep 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://daryaworks1986.github.io/autocad-mep-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Autocad Mep 2026

Autocad Mep 2026 is a discipline-specific edition of AutoCAD built for mechanical, electrical, and plumbing design. Autodesk layers building services tools on top of the familiar AutoCAD drafting engine, so ductwork, piping, and circuitry are drawn as intelligent objects rather than loose linework. Unlike plain AutoCAD, which treats every pipe and wire as generic geometry, this edition understands what those objects are and how they connect.

The program was made for engineering teams who produce coordinated construction documents: HVAC layouts, domestic water and drainage runs, and electrical distribution plans. It reads and writes standard DWG files, so drawings move freely between architects, structural engineers, and contractors working in other Autodesk tools. On a typical Windows workstation it sits beside Revit, Navisworks, and a PDF markup tool, and it is usually where the detailed system drawings are drafted before coordination review.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (version 1809 or later) | Windows 11 64-bit |
| CPU | 2.5 GHz dual-core processor | 3.0 GHz or faster, 4 cores |
| RAM | 8 GB | 16 GB or more |
| GPU | 1 GB VRAM, DirectX 11 capable | 4 GB VRAM, DirectX 12 capable |
| Storage | 10 GB free space for installation | SSD with 20 GB free space |
| Clash detection | Single-discipline models only | Multi-discipline model coordination with Navisworks |

## What It Does

* Draws HVAC ductwork with sized fittings, transitions, and dampers that stay connected when the layout changes.
* Routes plumbing and piping systems with slope, elevation, and system type carried on each segment.
* Places electrical devices and wires into circuits, then totals connected loads per panel.
* Checks models for clashes between ducts, pipes, and structural elements before drawings are issued.
* Labels systems automatically with tags, schedules, and annotation that update as the design changes.
* Exports and imports DWG files so drawings open cleanly in other Autodesk products and viewer tools.
* Publishes sheet sets to PDF and DWF for review and construction issue.

## Why It's Useful

Anyone who has tried to coordinate mechanical and electrical drawings in plain AutoCAD knows the problem: a duct looks like it misses a beam on screen, but nothing in the file actually knows that. Because Autocad Mep 2026 stores ducts, pipes, and circuits as real objects with dimensions and connectivity, the drawing itself carries the engineering information. A duct resize propagates to its fittings, and a moved pipe keeps its slope.

Clash detection is the part that saves the most rework. Running a check before a drawing set goes out catches the beam that crosses a supply main or the conduit that passes through a drain stack, problems that are expensive to find on site and cheap to find on screen. Teams that coordinate in Navisworks can bring MEP models in directly and see the same conflicts from a combined view.

Schedules and annotation are the quieter benefit. Circuit load totals, pipe lengths, and duct sizes are pulled from the objects rather than counted by hand, so a late design change does not leave a stale schedule on the sheet. For small MEP firms and in-house engineering departments, that removes a whole category of documentation errors.

## Getting Started

1. Run the installer from your Autodesk account, sign in when prompted, and let it finish registering the MEP toolset.
2. Launch Autocad Mep 2026 and choose the MEP template that matches your discipline (mechanical, electrical, or plumbing).
3. Open Options > Files and point the support and template paths at your office standards folder so title blocks and layers load automatically.
4. Draw a short duct or pipe run using the MEP workspace ribbon, then connect a fitting to confirm the object snaps and joins correctly.
5. Save the drawing as DWG and reopen it to verify that the objects, tags, and schedules survived the round trip.

## Common Tasks

**Lay out a duct run.** On the Home ribbon, open the HVAC workspace, pick a duct tool, and draw from a diffuser to the air handler. Fittings and transitions are inserted as you turn corners, and the Properties palette lets you set size and system type afterward.

**Route a plumbing line between floors.** Select the pipe tool, set the system (domestic cold water, sanitary, and so on), and draw from fixture to riser. Use the elevation field in the Properties palette to step the run up or down, and the slope is applied to the whole segment.

**Add devices to an electrical circuit.** Place receptacles or light fixtures from the Electrical palette, then use the circuit command to tie them to a panel. The panel schedule fills in connected load as devices are added.

**Run a clash check.** Open the Interference Checking tool, select the MEP model and the structural or architectural reference, and run the check. Results list each conflict with a zoom link so you can inspect and resolve it in the drawing.

## FAQ

### Can Autocad Mep 2026 open drawings made in plain AutoCAD?

Yes. DWG files from standard AutoCAD open directly, and any MEP objects in the file are recognized. Generic linework stays as linework until you convert it, which you can do with the object conversion tools.

### Does it work with Revit models?

It can link and import Revit files for reference and coordination, though editing happens on the DWG side. For full model federation, exports go through Navisworks or the standard IFC and DWG exchange paths.

### What is the difference between the MEP toolset and plain AutoCAD?

Plain AutoCAD draws lines, arcs, and blocks. The MEP edition adds objects that understand they are ducts, pipes, or circuits, plus the schedules, sizing tools, and interference checking that depend on that understanding.

### How do I keep my office layer standards consistent across drawings?

Save your layer and style setup into a template file (DWT) and set it as the default in Options > Files. New drawings then inherit the same layers, annotation styles, and title blocks without manual setup.

## Notes

Autocad and AutoCAD MEP are trademarks of Autodesk, Inc. This page describes the Windows edition of the product for general reference. Feature availability and system requirements are set by Autodesk and may change between releases.