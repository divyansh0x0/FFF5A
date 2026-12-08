# FFF5A — 5-Axis FDM Printer

Repository for the **FFF5A** 5-axis Fused Deposition Modeling (FDM) 3D printer.

## Current Status

- **CAD only:** At this stage, only SolidWorks CAD files exist in the repository.
- **Frame only:** Only the structural frame is currently modeled in [`CAD/src/Master Assembly.SLDASM`](CAD/src/Master%20Assembly.SLDASM).
- **Custom weldments:** The frame is built using custom SolidWorks weldment profiles for the 2020 aluminium extrusions, stored in [`CAD/src/Weldment Profiles`](CAD/src/Weldment%20Profiles).

## Repository Structure

```text
FFF5A/
├── .gitignore
├── readme.md
└── CAD/
    └── src/
        ├── Master Assembly.SLDASM
        └── Weldment Profiles/
            └── Aluminium Extrusions/
                └── 2020/
                    └── 2020.SLDLFP
```

## SolidWorks Setup (Required for 2020 Aluminium Profile)

Because the master assembly uses a custom weldment profile for the 2020 aluminium extrusion frame, you need to register the repository's weldment profiles folder in SolidWorks before editing or rebuilding the frame:

1. Open **SolidWorks** and go to **Tools > Options** (System Options).
2. Select **File Locations**.
3. In the **Show folders for** dropdown, choose **Weldment Profiles**.
4. Click **Add...** and select the `CAD/src/Weldment Profiles` directory from this repository.
   - This makes the custom `Aluminium Extrusions` → `2020` profile ([`2020.SLDLFP`](CAD/src/Weldment%20Profiles/Aluminium%20Extrusions/2020/2020.SLDLFP)) available to SolidWorks.
5. Click **OK** to save, then open [`CAD/src/Master Assembly.SLDASM`](CAD/src/Master%20Assembly.SLDASM).
