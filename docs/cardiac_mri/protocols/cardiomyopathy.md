---
title: Cardiomyopathy Protocol
---

# Cardiomyopathy Protocol

!!! danger "Parts of this page are wrong: do not use them for patient management (notice, 30 November 2026)"
    A check against SCMR's 2020 protocols and post-processing recommendations, the ESC 2023 cardiomyopathy guideline, the AHA 2024 statement on cardiac sarcoidosis and the 2021 multisociety amyloidosis imaging consensus found errors that could change management:

    - **LGE timing:** acquire LGE at least 10 minutes after the injection (a little sooner is acceptable at low doses). The sequence table goes straight from the injection to the TI scout.
    - **Septal mid-wall LGE:** no source read lists LBBB for this pattern. It is seen in DCM, where it marks arrhythmia risk, and in myocarditis, and also in cardiac sarcoidosis and lamin A/C cardiomyopathy, which need their own work-up.
    - **"Never endocardial-dominant":** wrong. Non-ischaemic LGE usually spares the subendocardium, but global or non-coronary subendocardial LGE is non-ischaemic: amyloidosis, endomyocardial fibrosis, and sometimes sarcoidosis or severe myocarditis.
    - **ECV bands:** this table is not the local bands, and it calls the published normal mean (about 26%) borderline. Use the bands on the [ECV calculator page](https://dfergs93.github.io/cardiac/ecv/), which are local practice.

    Sources: [SCMR protocols 2020](https://doi.org/10.1186/s12968-020-00607-1), [SCMR post-processing 2020](https://doi.org/10.1186/s12968-020-00610-6), [ESC 2023](https://doi.org/10.1093/eurheartj/ehad194), [AHA 2024](https://doi.org/10.1161/CIR.0000000000001240) and [the 2021 amyloidosis consensus](https://doi.org/10.1161/HCI.0000000000000029).

**Indications:** Ischemic and non-ischemic cardiomyopathy characterization (HCM, DCM, myocarditis, infiltrative), ECV calculation.

---

## Sequence Order

!!! danger "Out of date: see the notice at the top of this page"

| # | Sequence | View | Notes |
|---|----------|------|-------|
| 1 | **Localizers** | 3-plane | Quick survey |
| 2 | **Dark blood HASTE** | Axial stack (thorax) | Morphology survey; pericardium; pleura |
| 3 | **Cine SSFP** | 4CH | Can do as a stack for ARVC |
| 4 | **Cine SSFP** | 2CH | LV function, mitral |
| 5 | **Cine SSFP** | 3CH | LVOT, mitral, aortic valve, can do as a stack for HOCM |
| 6 | **Cine SSFP** | SAX stack (base → apex in 8 mm steps) | Volumetry |
| 7 | **T2 DIR** | 3 SAX (base/mid/apex) | |
| 8 | **T2 mapping** | 3 SAX (base/mid/apex) | optional, helpful in myocarditis |
| 9 | **T1 MOLLI (pre-contrast)** | 3 SAX (base/mid/apex) | |
| — | — | ***Inject gadolinium (0.1 mmol/kg)*** | Note time and dose |
| 10 | **TI Scout** | Mid-SA | Determine TI to null normal myocardium |
| 11 | **LGE** | SAX stack | Adjusted TI from scout, single-shot first, then repeat without single shot |
| 12 | **LGE** | 4CH, 2CH, 3CH | Orthogonal views |
| 13 | **T1 MOLLI (post-contrast)** | SAX | Calculate ECV |

## Optional Sequences
| # | Sequence | View | Notes |
|---|----------|------|-------|
| 1 | **Cine SSFP** | RV2CH/RV3CH/RVOT | RV morphology and function |
| 2 | **Cine SSFP** | Aortic valve (en face) | Valve morphology, orifice |
| 3 | **Cine SSFP** | SAX Free breathing | For pericardial constriction |

---

## Troubleshooting Tips

**Cine SSFP**
- If gating issues, switch to cineDL (less sensitive to heart rate changes)
- if banding artifacts, switch to GRE or cineDL
- For small banding artifacts overlying portion of the myocardium (typically at lung interface), can try changing center frequency. 
- GRE should be done post-contrast

**LGE** 
- Try to get additional slices to confirm LGE if seen at the scanner.
- If difficult with breath-hold, try single shot LGE. 
- If still not working, do cine IRs in multiple planes. 
- Can use raw MOLLI sequences as a double check for LGE. 

---

## LGE Patterns and Diagnosis

!!! danger "Out of date: see the notice at the top of this page"

| Pattern | Distribution | Likely Diagnosis |
|---------|-------------|-----------------|
| Subendocardial / transmural | Coronary territory | Ischemic scar |
| Mid-wall | Septal (IVS) "stripe" | DCM, myocarditis, LBBB |
| Subepicardial | Lateral wall | Myocarditis (focal) |
| Diffuse subendocardial | Global, circumferential | Amyloid; also consider ECV |
| RV insertion points | Bilateral septal junctions | Pressure overload (pulm HTN, TOF) |
| Patchy / geographic | HCM segments | HCM — correlates with arrhythmia risk |
| Pericardium | Delayed enhancement | Pericarditis |

!!! tip "Ischemic vs. Non-Ischemic"
    Ischemic scar **always starts at the endocardium** and may extend transmurally.  
    Non-ischemic patterns (mid-wall, subepicardial, RV insertion) are **never endocardial-dominant**.

---

## ECV Calculation

!!! danger "Out of date: see the notice at the top of this page"

**Formula:** \(ECV = (1 - Hct) \times \frac{\Delta R1_{myo}}{\Delta R1_{blood}}\)

Where \(\Delta R1 = \frac{1}{T1_{post}} - \frac{1}{T1_{pre}}\) (in ms⁻¹)

Use the **[ECV Calculator](../../calculators/index.md)** on the Calculators page.

| ECV (%) | Interpretation |
|---------|----------------|
| <25 | Normal |
| 25–30 | Borderline |
| 30–40 | Diffuse fibrosis / edema |
| >40 | Markedly elevated — amyloid? |

!!! warning "Amyloid Pattern"
    High native T1, high ECV, diffuse subendocardial LGE, difficulty nulling myocardium, small LV with thick walls + preserved/reduced EF. RV involvement common.