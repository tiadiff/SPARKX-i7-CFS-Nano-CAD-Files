# Creality SPARKX i7 CAD and STL files, with or without CFS Nano

Compare the **Creality SPARKX i7 3D printer** with and without the **CFS Nano**. These unofficial FreeCAD models and STL meshes share the same origin, so you can overlay them to see how much space the spool holders, four spools and tubing add to the printer. Use them to plan a workbench layout, design accessories or build a scene in Blender.

![Creality SPARKX i7 3D printer on the left, and the same printer with the CFS Nano, spool holders, four spools and PTFE tubes on the right](preview.png)

## Models and dimensions

Each file contains a complete configuration. You only need one file to get started.

| Configuration | FreeCAD | Binary STL | STL triangles | Static dimensions, X × Y × Z (mm) |
| :--- | :--- | :--- | ---: | :--- |
| SPARKX i7 without CFS Nano | [Printer](i7/SPARKX-i7.FCStd) | [Printer mesh](i7/SPARKX-i7.stl) | 556,653 | 469.6 × 431.3 × 456.3 |
| SPARKX i7 with CFS Nano | [Assembly](i7-cfs-nano/SPARKX-i7-CFS-Nano.FCStd) | [Assembly mesh](i7-cfs-nano/SPARKX-i7-CFS-Nano.stl) | 751,957 | 547.9 × 537.9 × 648.5 |

> [!IMPORTANT]
> **The CFS Nano assembly is a reconstruction, not an official Creality CAD model.** The module, supports, tubing and cable routes were modeled from an assembly guide and photographs. The source project estimates an uncertainty of **±20 mm** for this assembly.
>
> The dimensions describe the models in the pose shown, not the space needed to operate the printer. Allow extra room for full bed and toolhead travel, moving tubes and cables, and maintenance. Check critical dimensions and mounting points on the physical printer before making parts.

## Open the models

### FreeCAD

Open either FreeCAD document with **File → Open**. The printer is a mesh, not a parametric solid. In the CFS Nano assembly, 14 objects are organized into five groups: module and bracket, spool holders, four spools, PTFE tubes and cables. Select a group in the tree and press **Space** to toggle its visibility. For example, hide just the four spools to see the holders.

### Blender

The STL coordinates are in **millimeters**. For a metric Blender scene with **Unit Scale** set to `1.0` (one meter per Blender unit):

1. Choose **File → Import → STL** and select the printer or assembly mesh.
2. Set **Scale** to `0.001`, turn **Scene Unit** off and use **Y Forward** and **Z Up**.
3. Check the imported object's X dimension. It should be about **469.6 mm** without the CFS Nano or **547.9 mm** with it.

If you import both meshes, leave their origins unchanged to keep the printers aligned. See the [Blender STL importer settings](https://docs.blender.org/manual/en/5.2/files/import_export/stl.html) for other scene units.

### Autodesk Fusion and other mesh tools

In Fusion, use **Insert Mesh** and set the import unit to **millimeters**. In other tools, import the STL at its original size in millimeters. STL files do not preserve the FreeCAD groups or colors. These are spatial references, not print-ready parts or guaranteed watertight solids.

For the manufacturer's CAD geometry of the printer alone, see [Creality's original STEP assembly](https://github.com/CrealityOfficial/SPARKX_I7/blob/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/mechanical/step/sparkx-i7-assembly.stp). You do not need that file to use these models.

## Coordinates and sources

The XY origin is centered between the four feet. The support plane is at **Z = 0**, positive Z points up and the printer faces negative Y. Both configurations were lowered by 66.7 mm to remove the height of the Atlante base without changing the original orientation.

- **Printer:** The `SagomaI7` object from the Atlante B64 base project was derived from [Creality's SPARKX i7 mechanical model](https://github.com/CrealityOfficial/SPARKX_I7/tree/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/mechanical). It retains all 277,560 vertices and 556,653 triangles of the original reference mesh. The simplified mesh from the frame project was not used.
- **CFS Nano:** The `CFSeBobine` group comes from the B64.2 frame project, modules 77–79. The workstation base, frame, add-on modules, clearance envelopes and jigs are not included. Neither model depends on the original project files.
- **Verification:** The embedded printer mesh matches the source mesh byte for byte in both FreeCAD documents. The first 556,653 triangles of the two STL files have identical coordinates and ordering. The CFS Nano assembly adds 195,304 triangles.

## More for the Creality SparkX i7

[**Awesome SparkX i7**](https://github.com/tiadiff/awesome-sparkx-i7) collects the tools, models and guides that everybody has made for this printer. These are mine:

| Project | What it is for |
| :--- | :--- |
| [CronoPrint](https://github.com/tiadiff/Creality-SparkX-CronoPrint) | Print history, costs, filament spools, statistics and maintenance |
| [Vision AI](https://github.com/tiadiff/Creality-Print-VisionAI) | Spaghetti detection and a sharper camera inside Creality Print |
| [Tray widget](https://github.com/tiadiff/creality-sparkx-widgety) | The state of the print next to the Windows clock |
| [Melody Studio](https://github.com/tiadiff/Creality-PrintMelody) | Your own start, end and alert sounds |
| [Pen Plotter Studio](https://github.com/tiadiff/Creality-SparkX-PenPlotter) | Drawings on paper, with a pen beside the nozzle |
| [Creality Print optimizer](https://github.com/tiadiff/Creality-SparkX-Optimizer) | Fixes for slow startup, freezes and crashes of Creality Print 7.3 |

## License and attribution

SPARKX i7 mechanical model: Copyright © 2026 深圳市创想三维科技股份有限公司 (Creality). This is an independent project, not an official Creality release.

The derivative models are distributed under the [Open Community License v1.1](LICENSE) (OCL v1.1), with no additional conditions, as stated in [Creality's license notice](https://github.com/CrealityOfficial/SPARKX_I7/blob/1a4e5a87a7f6e6f950b192a888c6bcc0dd9d2760/LICENSE). See the full license for redistribution requirements and restrictions on commercial use.
