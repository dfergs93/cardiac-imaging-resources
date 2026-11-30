---
title: Cardiac MRI — Overview & Sequences
---

# Cardiac MRI — Overview & Sequences

!!! danger "Parts of this page are wrong: do not use them for patient management (notice, 30 November 2026)"
    A check against SCMR's 2025 reference values, the SCMR/EACVI mapping recommendations, SCMR's 2020 protocols and the AHA statement on thalassaemia found errors in the normal values that could change management:

    - **LV and RV normal values:** the tables don't match SCMR's 2025 reference values, which are measured on short-axis stacks and given by sex and age. They call a normal male LVEF of 53–56% reduced and a normal male LVEDVi of 97–104 mL/m² dilated, and a male LV mass index of 85–88 g/m² normal, though it is above the upper limit. On the right they call a normal male RVEF of 44–51% reduced and an RVEDVi of 109–116 mL/m² dilated. Use the SCMR 2025 tables.
    - **T1 and T2 mapping:** native T1, post-contrast T1 and T2 depend on field strength, vendor and sequence, so use your scanner's own reference range. The ranges on this page, including the T2 row of the sequences table, are not local values. On some scanners a normal 1.5 T native T1 of 1051–1102 ms reads as high here and a normal 3 T value reads as low, and one T2 range for both field strengths lets a raised 3 T T2 read as normal, which could miss oedema in myocarditis.
    - **T2\* for iron:** over 20 ms is the 1.5 T normal, and T2\* for iron is measured at 1.5 T. At 3 T a normal heart can measure under 20 ms and read as iron-loaded.

    Sources: [SCMR reference values 2025](https://doi.org/10.1016/j.jocmr.2025.101853), [SCMR/EACVI mapping recommendations 2017](https://doi.org/10.1186/s12968-017-0389-8), [SCMR protocols 2020](https://doi.org/10.1186/s12968-020-00607-1) and [AHA 2013](https://doi.org/10.1161/CIR.0b013e31829b2be6).

Overview of commonly used cardiac MRI sequences, their key purposes, and acquisition parameters.

---

## Common Cardiac MRI Sequences

!!! danger "Out of date: see the notice at the top of this page"

| Sequence | Type | Primary Purpose | Key Parameters |
|----------|------|-----------------|----------------|
| **Cine SSFP** | bSSFP (bright blood) | Ventricular function, morphology, valve motion | 25–35 phases, 6–8 mm slice, breath-hold, retrospective ECG gating |
| **Cine Free Breathing** | bSSFP (bright blood) | Pericardial constriction, abnormal septal motion | |
| **LGE** | IR-GRE | Myocardial scar, fibrosis, infiltration | TI scout first (null normal myocardium); ~10–15 min post-Gd |
| **T1 MOLLI** | LL (Look-Locker) | T1 mapping → ECV calculation | Native + post-contrast; 5(3)3 or 5(3b)3 scheme |
| **T2 Mapping** | T2-prepared bSSFP | Edema (myocarditis, acute MI) | Normal ~45–55 ms at 1.5T |
| **T2 STIR / T2 BB** | BB-TSE | Edema, masses, pericarditis | |
| **T2\*** | Multi-echo GRE | Iron overload quantification | Normal T2* (1.5T) >20 ms; severe <10 ms |
| **4D Flow** | PC-VIPR or Cartesian | Flow in all vessels; shunt quantification | Long acquisition (10–20 min), retrospective |
| **2D Phase Contrast** | Velocity-encoded GRE | Flow quantification at specific vessels | Set VENC 10–20% above expected peak velocity |
| **Perfusion (first-pass)** | T1w SSFP or GRE | Ischemia detection; rest+stress | 0.075–0.1 mmol/kg Gd; 3 SAX slices + long axis |
| **Black Blood (HASTE)** | SE EPI | Morphology, vessel anatomy, masses | Single-shot; good for rapid survey |
| **Dark Blood TSE** | IR-TSE | Vessel wall, pericardium, masses | Better SNR than HASTE; longer |
| **Tagging** | Grid or spectral | Myocardial strain | Circumferential strain normal ~ −20 to −25% |
| **CE MRA** | T1w GRE | Aortic dissection, pulmonary veins, coronary arteries | |

---

## Normal Reference Values

!!! danger "Out of date: see the notice at the top of this page"

### LV (Biplane Simpson or 3D)

| Parameter | Male | Female |
|-----------|------|--------|
| EDVi (mL/m²) | 62–96 | 54–82 |
| ESVi (mL/m²) | 21–40 | 17–36 |
| EF (%) | 57–75 | 57–75 |
| Mass index (g/m²) | 50–88 | 38–70 |

### RV (Axial stack or SAX)

| Parameter | Male | Female |
|-----------|------|--------|
| EDVi (mL/m²) | 74–108 | 58–98 |
| ESVi (mL/m²) | 25–50 | 18–45 |
| EF (%) | 52–69 | 55–72 |

### T1 / T2 Normal Ranges (field-strength dependent)

| Sequence | 1.5T (ms) | 3T (ms) |
|----------|-----------|---------|
| Native T1 (MOLLI) | 950–1050 | 1150–1280 |
| Post-Gd T1 | 350–550 | 350–550 |
| T2 mapping | 45–55 | 45–55 |
| T2* (iron) | >20 (normal) | >20 (normal) |

---

## Troubleshooting

!!! tip "Cardiac Anesthesia"
    - 4 cardiac issues that will make anesthetists stressed if you ask them to do a study under GA:
    - Severe aortic stenosis
    - Pulmonary Hypertension
    - Severe LV heart failure
    - Arrhythmia (ventricular)

!!! tip "Motion Artifacts (ghosting)"
    - Arrhythmia: switch to real-time cine (lower resolution but no ECG issues)
    - Breathing: use free-breathing with navigator; check patient coaching
    - Cine ghosting: check VENC if using velocity-encoded sequence; check shimming

!!! tip "LGE — Wrong TI"
    Always run a TI scout after gadolinium dosing. Re-run if myocardium not nulled (appears bright on PSIR inversion images).

!!! tip "Banding Artifacts (bSSFP)"
    Banding from B₀ inhomogeneity: re-shim, or switch to 1.5T equivalent (spoiled GRE / FIESTA at off-resonance range). More problematic at 3T.

!!! tip "4D Flow Quality Check"
    - Velocity aliasing: increase VENC (but SNR decreases)
    - Flow inconsistencies: SVC + IVC should ≈ PA; Ao ≈ PA in normal hearts
    - Check background phase correction in post-processing software

---

## Standard Views

| View | Prescription | Content |
|------|-------------|---------|
| 4-chamber (4CH) | From axial showing RA/LA/RV/LV | All four chambers; mitral and tricuspid valves |
| 2-chamber (2CH) | Perpendicular to 4CH through LV | LA, LV, mitral valve |
| 3-chamber (3CH) | LVOT view | LV, LVOT, aortic valve; rules out LVOTO |
| Short axis (SAX) | Perpendicular to LV long axis | Stack base to apex for volumetry |
