<h1 align="center">Wolfram System Modeler 14 - Multi-Domain Modeling and Simulation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Wolfram System Modeler 14 - physical system modeling, simulation, Modelica, drag-and-drop schematics</i></p>

<p align="center"><img src="./assets/cover.png" alt="Wolfram System Modeler 14 on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://pilarpatterson.github.io/wolfram-system-modeler-14/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* It is a desktop modeling environment that builds multi-domain physical systems from a single schematic.
* On day one you drag components onto a canvas and wire them into a working model.
* After you press Simulate, you get plotted results from the built-in Wolfram Language engine.

## First 3 clicks
​
1. Click File > New > Model to open a blank schematic canvas.
2. Drag a component from the Class Browser on the left onto the canvas, then draw a connection line between two ports.
3. Press the Simulate button (or Ctrl+Shift+F5) to run the model and open the plot window.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New model |
| Ctrl+O | Open model file |
| Ctrl+S | Save model |
| Ctrl+Shift+S | Save model as |
| F5 | Simulate model |
| Ctrl+Shift+F5 | Simulate with current experiment settings |
| Ctrl+B | Build connection from selected port |
| Ctrl+E | Open experiment settings |
| Ctrl+F | Find component in Class Browser |
| Ctrl+Shift+L | Toggle line routing view |

## Next steps
​
* **Experiment settings** - Open the Experiment Setup dialog to set start time, stop time, and solver tolerance before your next run.
* **Custom components** - Create a new class in the Class Browser and save it to a personal package for reuse across models.
* **Result plotting** - Load a saved result file into the plot window and add a second variable to compare two signals side by side.

## FAQ

### Can I import an existing Modelica library?

Yes. Use File > Import or point the Class Browser at a package folder, and its components become available for drag-and-drop.

### Where do simulation results get saved?

Results land in the working directory of the model unless you change the output folder in Experiment Setup. Each run produces a result file you can reload later.

### Does it connect to Wolfram Language?
​
Yes. The installed link lets you evaluate model commands and pull simulation data into a Wolfram Language notebook for further analysis.

## Notes

Wolfram System Modeler is a product of Wolfram Research. Modelica is a registered trademark of the Modelica Association. Windows is a trademark of Microsoft Corporation. All other marks belong to their respective owners.

<!-- m:84a3cfc48d -->
