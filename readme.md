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

## Bed Construction
1. [Turntable Bearing (5 inch)](https://www.amazon.in/Susan-Hardware-Aluminum-Rotating-Turntable/dp/B0GR1V7N1L?crid=2L6DS64481YWK&dib=eyJ2IjoiMSJ9.i82Eh-CYcjlXkuCYLp-kZlqZabYbV3YhZJNNJ4ur_mBmSDNDjyRqFbc61dQ3lp4lfbznGhBkicJamV0tGAxL3_EncrvJMkAAnMRQf4yblQkcLkepDblgluiUsdIyr_qWMxSkRINKcZ1CQrYGwwttCFUgHrs7XY1RomdAE0EThkVwv8htj9OMNIp6qYor4GgNMTW6vdWnSn234m_m-Bk0Xyhlb6NMIAF7YOjt3d6lzDpgkECIUtrXPxOzp3slb44tzkZrE-uk57lgee1UkX-Lz8wTTaTu_sLN219tsJCR7zk.YUV2ATghsdSd_3VLX1voCD_6M3ZQ2SRtxi4-aw1Tzy0&dib_tag=se&keywords=Rotating%2BTurntable%2BBearing%2BTable&qid=1796908110&sprefix=rotating%2Bturntable%2Bbearing%2Btable%2Caps%2C372&sr=8-12&th=1): It will be used to support the turntable mechanism
2.  [220mmX3mm Round Cork Thermal Insulator](https://www.amazon.in/dp/B0HH7HF4PP/?coliid=I12SLAG4YQ4461&colid=3G3WJQDZOOXK7&psc=1&ref_=list_c_wl_lv_ov_lig_dp_it): To prevent heat from radiating downwards into the 3D printed support for bed
3.  [12V MK3 220x3mm Aluminium PCB Heat Bed](https://www.amazon.in/dp/B096XWGYNZ/?coliid=I11I51CQ915BQ5&colid=3G3WJQDZOOXK7&psc=1&ref_=list_c_wl_lv_ov_lig_dp_it): The heat bed used for heating
4.  [Fiber M3 Washers](https://onlyscrews.in/collections/fiber-washer): Fiber Washers will prevent heat from creeping into the ABS base. Stack multiple to prevent heat from creeping in


### Mechanisms used:
1. Sliding / Kinematic Bed Mounts: Aluminium bed expands as it heats up, so we allow the bed to expand and contract without binding or buckling. 
2. The expansion is 0.10mm at 40deg to 0.29mm at 110degree
3. Voron Kinematic Bed Source: [https://github.com/tanaes/whopping_Voron_mods/blob/main/kinematic_bed/README.md]
