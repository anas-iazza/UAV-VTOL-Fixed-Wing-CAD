# Publish to GitHub

## 1. Create a repository

Create a new repository on GitHub, for example:

```text
UAV-VTOL-Fixedwing
```

Suggested description:

```text
3D CAD concept of a hybrid fixed-wing UAV with VTOL tilt-system details.
```

Suggested topics:

```text
uav, vtol, drone, fixed-wing, cad, solidworks, stl, 3d-modeling
```

## 2. Upload the project

From the root folder:

```bash
git init
git add .
git commit -m "Initial commit - UAV VTOL Fixed-Wing"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

## 3. Verify after publishing

- README image preview is visible.
- The `cad/` folder contains the SolidWorks and STL files.
- The PDF opens correctly from the `docs/` folder.
- The gallery images load correctly from `assets/images/`.
