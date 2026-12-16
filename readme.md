# FFF5A — 5-Axis FDM 3D Printer

Open-source hardware repository for the **FFF5A**, a 5-axis Fused Deposition Modeling (FDM) 3D printer.

> **Status:** Early CAD development — structural frame modeled in SolidWorks; bed assembly and material selection documented below.

---

## Project Status

- **CAD only:** The repository currently contains SolidWorks CAD files.
- **Frame complete:** The structural frame is modeled in [`CAD/src/Master Assembly.SLDASM`](CAD/src/Master%20Assembly.SLDASM).
- **Custom weldments:** The frame uses a custom 2020 aluminium extrusion weldment profile located in [`CAD/src/Weldment Profiles`](CAD/src/Weldment%20Profiles).

---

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

---

## SolidWorks Setup

Because the master assembly relies on a custom 2020 aluminium extrusion profile, register the local weldment profiles folder before editing or rebuilding the frame:

1. Open **SolidWorks** and navigate to **Tools → Options** (*System Options*).
2. Select **File Locations**.
3. In the **Show folders for** dropdown, select **Weldment Profiles**.
4. Click **Add...** and select the `CAD/src/Weldment Profiles` directory from your local clone.
   - This exposes the custom `Aluminium Extrusions → 2020` profile ([`2020.SLDLFP`](CAD/src/Weldment%20Profiles/Aluminium%20Extrusions/2020/2020.SLDLFP)).
5. Click **OK** to save, then open [`CAD/src/Master Assembly.SLDASM`](CAD/src/Master%20Assembly.SLDASM).

---

## Bed Construction

### Bill of Materials (Bed Assembly)

| Component | Purpose / Notes | Cost (INR) |
| :--- | :--- | ---: |
| [5" Aluminium Turntable Bearing](https://www.amazon.in/dp/B0GR1V7N1L) | Supports the rotary turntable bed mechanism | ₹799.00 |
| [220 × 3 mm Round Cork Thermal Insulator](https://www.amazon.in/dp/B0HH7HF4PP/) | Reduces downward radiative heat transfer into the 3D-printed bed support | *TBD* |
| [12V MK3 220 × 3 mm Aluminium PCB Heat Bed](https://www.amazon.in/dp/B096XWGYNZ/) | Primary heated bed element | ₹5,151.00 |
| [M3 Fiber Washers](https://onlyscrews.in/collections/fiber-washer) | Stacked as a thermal break to prevent heat creep into the printed base (₹0.64/pc) | Negligible |
| [Square Glass Build Plate](https://www.amazon.in/dp/B08HV1CMTH) | Budget build surface alternative (~₹5,000 for PEI vs. ₹899 for glass) | ₹899.00 |
| **Bed Subtotal** *(excl. cork & washers)* | | **₹6,849.00** |

### Thermal Expansion & Kinematic Mounting

- **Kinematic / Sliding Bed Mounts:** Aluminium expands as it heats up; kinematic mounts allow the bed to expand and contract freely without binding, buckling, or inducing frame stress.
- **Expected Expansion:** ~0.10 mm at 40 °C up to ~0.29 mm at 110 °C.
- **Design Reference:** [Voron Kinematic Bed Mod](https://github.com/tanaes/whopping_Voron_mods/blob/main/kinematic_bed/README.md)

---

## Printed Parts & Filament Selection

| Filament | Thermal Spec | Target Components | Cost (INR) |
| :--- | :--- | :--- | ---: |
| [Bambu Lab PC (1.75 mm)](https://robu.in/product/bambu-lab-pc-3d-printer-filament-clear-black-1-75mm-with-reusable-spool/) | HDT ~117 °C; Vicat softening ~119 °C | High-temperature zones (near-nozzle parts, heat bed support) | ₹3,299.00 |
| [eSUN ABS-CF (1.75 mm, 1 kg)](https://www.zee3d.in/product-page/esun-abs-cf-filament-1-75mm-1kg-black) | HDT ~95–97 °C (initial softening ~97–99 °C, test-dependent) | Motor mounts, brackets, and structural parts needing stiffness and dimensional stability | ₹3,000.00 |
| **Filament Subtotal** | | | **₹6,299.00** |

---

## Cost Summary (Documented Items)

| Category | Subtotal (INR) |
| :--- | ---: |
| Bed Construction *(excl. cork insulator & washers)* | ₹6,849.00 |
| Filaments (PC + ABS-CF) | ₹6,299.00 |
| **Total (Current BOM)** | **₹13,148.00** |
