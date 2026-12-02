---
title: Congenital / 4D Flow Protocol
---

# Congenital / 4D Flow Protocol

!!! danger "Parts of this page are wrong: do not use them for patient management (notice, 30 November 2026)"
    A check against SCMR's 2024 reporting guideline for congenital heart disease, the SCMR congenital protocols (2013), the 4D flow consensus (2023) and Alsaied 2018 found errors that could change management:

    - **Qp:Qs:** PA over aortic flow gives Qp:Qs for an ASD or PAPVC, and the branch PAs for a VSD. In a PDA the ascending aorta carries Qp and the main PA carries Qs, so PA over aorta inverts the ratio and a left-to-right duct reads as right-to-left: take Qp from the ascending aorta (or the branch PAs beyond the duct) and Qs from SVC + IVC (or SVC + descending aorta). Combined shunts need total pulmonary venous flow over SVC + IVC. Check the main PA against LPA + RPA.
    - **Stenosis gradients:** a Bernoulli gradient from the PC peak velocity usually underestimates and is not reported routinely. Give it, if at all, as a minimum beside echo or catheter data.
    - **Branch PA split:** it is RPA:LPA of about 55:45 (the right lung takes more), not LPA:RPA. A difference over 20% between the branches (beyond 60:40) defines maldistribution in Fontan patients; no source read gives a split threshold for biventricular hearts. Compression and lung disease cause it as well as branch stenosis.
    - **Fontan collaterals:** aortopulmonary collateral flow is pulmonary venous return − (RPA + LPA), or ascending aorta − (SVC + IVC). "Qp − Fontan flow" is not collateral flow: with Fontan flow as total caval return it is about zero, since caval return is what fills the PAs. No source read gives the 20% threshold: report collateral flow in L/min, as a percentage of systemic flow (SVC + IVC) and as a percentage of pulmonary venous return.
    - The 4D flow calculator has been switched off: see its page.

    Sources: [SCMR 2024](https://doi.org/10.1016/j.jocmr.2024.101062), [SCMR 2013](https://doi.org/10.1186/1532-429X-15-51), [4D flow consensus 2023](https://doi.org/10.1186/s12968-023-00942-z) and [Alsaied 2018](https://doi.org/10.1186/s12968-018-0505-4).

**Indications:** Congenital heart disease (ASD, VSD, TOF, TGA, Fontan, coarctation), shunt quantification, valvular flow (AR/PR from CMR), vessel stenosis assessment.

See the [**Congenital Heart Disease**](../../congenital/index.md) section for more information.

---

## Sequence Order

| # | Sequence | View | Notes |
|---|----------|------|-------|
| 1 | Localizers | 3-plane | |
| 2 | **Dark blood HASTE** | Axial stack (thorax) | Situs, connections, great vessel relationships |
| 3 | **Dark blood HASTE** | Coronal / oblique sagittal | Aortic arch, PA, SVC/IVC anatomy |
| 4 | **Cine SSFP** | 4CH, 2CH, 3CH | LV/RV function; AV valve regurgitation |
| 5 | **Cine SSFP** | SAX stack (LV) | LV volumetry and wall motion |
| 6 | **Cine SSFP** | RV3CH/RV2Ch/RVOT| optional for TOF, right heart lesions |
| 7 | **2D Phase Contrast** | Perpendicular to Ao, PA, LPA, RPA | Optional if doing 4D flow; Flow quantification; Qp:Qs |
| 8 | **4D Flow** | Volume covering heart and great vessels | Replaces 2D PC if available; post-process for all vessels |
| 9 | **CE MRA** | Sagittal | Anatomy, stenosis |

!!! note "2D PC vs. 4D Flow"
    2D PC is faster and works well when you know the specific vessels to measure. 4D flow allows retrospective plane placement and WSS/visualization — better for complex anatomy or when vessels are uncertain.

---

## Phase Contrast (2D PC) — Practical Tips

- **VENC:** Set 10–20% above expected peak velocity. Aliasing artifacts = increase VENC. Too high VENC = poor SNR. See [**Bernoulli Calculator**](https://dfergs93.github.io/cardiac/valve-grading/#calculator) for more information.
  - Typical: Ao ~150–180 cm/s, PA ~100–130 cm/s, SVC ~60–80 cm/s
- **Plane placement:** Perpendicular to vessel long axis; avoid turbulence zones (place 1–2 cm from valve)
- **Background phase correction:** Apply in post-processing if available (e.g., use stationary tissue outside vessel)

---

## Qp:Qs Calculation

!!! danger "Out of date: see the notice at the top of this page"

Standard: \(\frac{Qp}{Qs} = \frac{\text{PA net flow}}{\text{Ao net flow}}\)

If LPA + RPA measured: use sum as Qp.

Use the **[4D Flow Calculator](../../calculators/index.md)** on the Calculators page.

---

## Key Reporting Elements

!!! danger "Out of date: see the notice at the top of this page"

- **Situs and connections:** Situs (solitus/inversus/ambiguous), visceroatrial concordance, AV and ventriculoarterial concordance
- **Shunts:** Qp:Qs, shunt direction, size of defect on cine
- **Biventricular function:** EDVi, EF for both ventricles (BSA-indexed)
- **Flow measurements:** Net flows (mL/beat) for Ao, PA, LPA, RPA; RF for pulmonary regurgitation
- **Stenosis:** Gradient by modified Bernoulli from peak PC velocity
- **LPA:RPA ratio:** Normal ~55:45; >60:40 = asymmetric flow (branch PA stenosis)
- **Collateral flow (Fontan):** Qp − Fontan flow; >20% suggests significant aortopulmonary collaterals

---