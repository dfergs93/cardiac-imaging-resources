---
title: 4D Flow Analysis
hide:
  - toc
---

# 4D Flow Analysis

!!! danger "Do not use this calculator for patient management (notice, 30 November 2026)"
    A check against SCMR's 2024 reporting guideline for congenital heart disease, SCMR's 2020 post-processing recommendations and the ACC/AHA 2020 valve guideline found errors that could change management, so the calculator has been switched off:

    - It used one Qp:Qs formula (branch PAs or main PA over aorta) for every lesion, so a left-to-right duct read as a right-to-left shunt, and it shaded Qp:Qs in bands, with "No shunt" and "R→L shunt", that no source gives.
    - It shaded aortic and mitral regurgitant fractions of 20–29% moderate and 40–49% severe. By ACC/AHA, an RF under 30% is mild, 30–49% moderate and 50% or more severe.
    - With no heart rate it turned the aortic regurgitation tile red ("severe") and copied "NaN%".
    - It reduced a range such as "4.5-4.9" to an unmarked midpoint, and flagged a normal 55:45 right-dominant branch split as asymmetric.
    - On the Fontan tab it called aortic flow Qs, used the biventricular Qp:Qs colours, shaded collateral flow over 20% of aortic flow (no source gives that threshold), and added a negative pulmonary collateral flow to its average as if it were positive.

    Until it is rebuilt, take Qp and Qs from the vessels SCMR gives for each lesion (Table 3), and in a Fontan circulation report collateral flow as in its Table 4: in L/min, as a percentage of systemic flow (SVC + IVC) and as a percentage of pulmonary venous return. See also the [congenital / 4D flow protocol](../cardiac_mri/protocols/congenital_4dflow.md).

    Sources: [SCMR 2024](https://doi.org/10.1016/j.jocmr.2024.101062), [SCMR post-processing 2020](https://doi.org/10.1186/s12968-020-00610-6) and [ACC/AHA 2020](https://doi.org/10.1161/CIR.0000000000000923).
