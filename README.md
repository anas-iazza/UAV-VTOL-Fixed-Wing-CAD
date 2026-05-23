# UAV VTOL Fixed-Wing Drone - CAD Project

![UAV VTOL Fixed-Wing preview](assets/images/project-preview.jpg)

## Overview

**UAV VTOL Fixed-Wing** is a 3D CAD concept of a hybrid drone combining a fixed-wing aircraft layout with a VTOL motor/tilt concept. The repository is designed to present the model clearly on GitHub and provide all project files needed for inspection, documentation and further CAD development.

This project focuses on the **mechanical and visual design** of the aircraft concept: fuselage, wing geometry, rear motor area, tilt/VTOL components, camera/payload area and exported 3D files.

## Key Features

- Fixed-wing UAV body concept for efficient horizontal flight.
- VTOL/tilt system concept for vertical takeoff and landing.
- SolidWorks editable part file included.
- STL mesh file included for 3D viewing, slicing or inspection.
- Original render gallery included in `assets/images/`.
- Professional technical documentation PDF included in `docs/`.

## Repository Structure

```text
UAV-VTOL-Fixedwing/
├── assets/
│   └── images/                         # Original render images of the project
├── cad/
│   ├── uav-vtol-fixedwing.sldprt        # SolidWorks editable model
│   └── uav-vtol-fixedwing.stl           # STL mesh export
├── docs/
│   ├── UAV-VTOL-Fixedwing-Technical-Documentation.pdf
│   ├── file-map.md
│   ├── publish-to-github.md
│   └── technical-specifications.md
├── .gitattributes
├── .gitignore
└── README.md
```

## CAD Files

| File | Description | Size |
|---|---|---:|
| `cad/uav-vtol-fixedwing.sldprt` | Editable SolidWorks part file | 8.06 MB |
| `cad/uav-vtol-fixedwing.stl` | STL mesh for preview/slicing | 7.72 MB |

## STL Mesh Information

| Property | Value |
|---|---:|
| Triangles | 161,951 |
| Approximate bounding box | 1877.60 x 242.33 x 977.86 units |

> STL units depend on the export settings used in the CAD software.

## Technical Concept

The design presents a hybrid architecture:

1. **Fixed-wing aircraft body** - intended for stable and efficient horizontal flight.
2. **VTOL motor/tilt assemblies** - visible motor arms and propellers that support the vertical takeoff concept.
3. **Rear motor detail** - dedicated render focus showing the rear propulsion area.
4. **Camera/payload area** - underside module area suitable for a camera or mission sensor concept.
5. **CAD-ready project structure** - source and export files separated from documentation and visual assets.

## Gallery

| Main render | Side overview |
|---|---|
| ![](assets/images/tilt-system-main.jpg) | ![](assets/images/overview-main.jpg) |

| Tilt system | Rear motor |
|---|---|
| ![](assets/images/tilt-system-focus.jpg) | ![](assets/images/back-motor-focus.jpg) |

| Front view | Camera / payload focus |
|---|---|
| ![](assets/images/overview-front.jpg) | ![](assets/images/camera-focus.jpg) |

## Documentation

A detailed project documentation PDF is available here:

[`docs/UAV-VTOL-Fixedwing-Technical-Documentation.pdf`](docs/UAV-VTOL-Fixedwing-Technical-Documentation.pdf)

The document explains the project overview, CAD assets, VTOL concept, propulsion details, camera/payload area, visual assets and GitHub publication workflow.

## Recommended Software

- **SolidWorks** - open and edit the `.sldprt` source file.
- **FreeCAD / MeshLab / Cura / PrusaSlicer** - open and inspect the `.stl` mesh.
- **GitHub** - publish the project and display the README/documentation.

## How to Use

1. Clone or download the repository.
2. Open the SolidWorks model from `cad/uav-vtol-fixedwing.sldprt` for CAD modification.
3. Open the STL model from `cad/uav-vtol-fixedwing.stl` for mesh preview or slicing.
4. Read the PDF documentation in `docs/` for a structured explanation of the project.
5. Use the images in `assets/images/` when presenting or explaining the model.

## GitHub Publication

```bash
git init
git add .
git commit -m "Initial commit - UAV VTOL Fixed-Wing"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

## Project Status

This repository documents a CAD concept and visual model. Before using it as a functional aircraft design, further work is required: aerodynamic study, structural analysis, electronics selection, motor sizing, battery sizing, control system design and physical validation.

## License

No open-source license has been selected yet. Until a license is added, all rights are reserved by default. Choose a license before allowing reuse or modification by others.
