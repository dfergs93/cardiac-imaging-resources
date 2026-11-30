---
title: 4D Flow Analysis
hide:
  - toc
---

# 4D Flow Analysis

!!! danger "Do not use this calculator for patient management (notice, 30 November 2026)"
    A check against SCMR's 2024 reporting guideline for congenital heart disease, SCMR's 2020 post-processing recommendations, the ACC/AHA 2020 valve guideline and the ASE 2017 regurgitation recommendations found errors that could change management, so the calculator has been switched off:

    - It used one Qp:Qs formula (branch PAs or main PA over aorta) for every lesion, so a left-to-right duct read as a right-to-left shunt, and it shaded Qp:Qs in bands, with "No shunt" and "R→L shunt", that no source read gives.
    - It shaded aortic and mitral regurgitant fractions of 20–29% moderate and 40–49% severe. An RF under 30% is mild, 30–49% moderate and 50% or more severe (ACC/AHA for aortic regurgitation; ASE 2017 for mitral, where ACC/AHA gives only 50% or more as severe).
    - With no heart rate it turned the aortic regurgitation tile red ("severe") and copied "NaN%".
    - It reduced a range such as "4.5-4.9" to an unmarked midpoint, and flagged a normal 55:45 right-dominant branch split as asymmetric.
    - On the Fontan tab it called aortic flow Qs, used the biventricular Qp:Qs colours, flagged the branch split only beyond 65:35 (maldistribution in Fontan patients is a difference over 20%, beyond 60:40), shaded collateral flow over 20% of aortic flow, graded an averaged collateral flow in bands, and added a negative pulmonary collateral flow to that average as if it were positive. No source read gives the 20% shading or the collateral bands.

    Until it is rebuilt, take Qp and Qs from the vessels SCMR gives for each lesion (Table 3), and in a Fontan circulation report collateral flow as in its Table 4: in L/min, as a percentage of systemic flow (SVC + IVC) and as a percentage of pulmonary venous return. See also the [congenital / 4D flow protocol](../cardiac_mri/protocols/congenital_4dflow.md).

    Sources: [SCMR 2024](https://doi.org/10.1016/j.jocmr.2024.101062), [SCMR post-processing 2020](https://doi.org/10.1186/s12968-020-00610-6), [ACC/AHA 2020](https://doi.org/10.1161/CIR.0000000000000923) and [ASE 2017](https://doi.org/10.1016/j.echo.2017.01.007).
