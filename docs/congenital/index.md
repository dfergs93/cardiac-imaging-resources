---
title: Congenital Heart Disease
hide:
    -toc
---

# Congenital Heart Disease

!!! danger "Parts of this page are wrong: do not use them for patient management (notice, 30 November 2026)"
    A check against SCMR's 2024 congenital reporting guideline, the SCMR congenital protocols (2013) and the 2025 ACC/AHA adult congenital heart disease guideline found errors that could change management:

    - **Lesion tabs switched off:** the template's ten lesion tabs put wrong findings into copied reports, for example RV dilation for every ASD, biventricular enlargement for every VSD, both ventricles normal in transposition, with nothing for an atrial switch, impossible anatomy for congenitally corrected TGA, VSD closure at Qp:Qs > 2.0 (the guideline's line is ≥ 1.5 with LV dilatation and PVR ≤ 2 WU) and a Fontan collateral flow "normal < 20%" that no source gives. A notice does not travel with copied text, so the tabs are switched off until the page is rebuilt; the Normal template and Copy remain.

    Sources: [SCMR 2024](https://doi.org/10.1016/j.jocmr.2024.101062), [SCMR 2013](https://doi.org/10.1186/1532-429X-15-51) and [ACC/AHA 2025](https://doi.org/10.1016/j.jacc.2025.09.006).

CMR reporting template and reference for imaging pearls in common CHD entities.

<div class="chd-tabs-container">
    <div class="chd-tabs">
        <button class="chd-tab-btn active" data-tab="normal" data-lesion="normal">Normal</button>
    </div>
    <!-- Template Section -->
    <div class="template-container">
        <div class="template-header">
            <h3>Segmental Analysis Template</h3>
            <button class="copy-btn" onclick="copyTemplate()" id="copy-template-btn">
                <span class="copy-icon">📋</span> Copy Template
            </button>
        </div>
        <div class="template-content" id="segmental-template">
            <p><strong>Situs:</strong> <span id="temp-situs">Situs solitus by normal spleen in the left upper quadrant and normal pulmonary arteries and airways relationships.</span></p>
            
            <p><strong>Cavae:</strong> <span id="temp-cavae">Single right-sided SVC and single right-sided IVC drain to the right atrium unobstructed.</span></p>
            
            <p><strong>Pulmonary Veins:</strong> <span id="temp-pv">Two right-sided pulmonary vein(s) and Two left-sided pulmonary vein(s) drain to the left atrium. No evidence of compression, stenosis or anomalous pulmonary venous return.</span></p>
            
            <p><strong>Atria:</strong> <span id="temp-atria">No gross interatrial communication.</span></p>
            
            <p><strong>Atrioventricular Connection:</strong> <span id="temp-av">Concordant. An endocardial cushion and two distinct atrioventricular valves are present.</span></p>
            
            <p><strong>Ventricles:</strong> <span id="temp-ventricles">D-loop with levocardia. Both ventricles are normal in size, morphology and function. No gross interventricular communication.</span></p>
            
            <p><strong>Ventriculoarterial Connection:</strong> <span id="temp-va">Concordant. Main pulmonary artery courses anterior and to the left of the ascending aorta, consistent with normal position of the great arteries.</span></p>
            
            <p><strong>Coronary Arteries:</strong> <span id="temp-coronary">Right and left coronary arteries originate from their expected sinuses of Valsalva.</span></p>
            
            <p><strong>Aorta:</strong> <span id="temp-aorta">Left-sided aortic arch with normal branching pattern. No evidence of aneurysm, coarctation or major aorto-pulmonary collateral arteries.</span></p>
            
            <p><strong>Pulmonary Arteries:</strong> <span id="temp-pa">Central pulmonary arteries are patent. No evidence of dilatation or stenosis.</span></p>
            
            <p><strong>Miscellaneous:</strong> <span id="temp-misc">None.</span></p>
        </div>
    </div>
</div>

!!! info "Using the Template"
    The template shows a normal segmental analysis. Click **Copy Template** to copy it, then edit every line to match the study.

---

## Individual Lesion Pages

- [Tetralogy of Fallot (TOF)](https://dfergs93.github.io/cardiac/tof/)
- [Transposition of the Great Arteries (TGA)](https://dfergs93.github.io/cardiac/tga/)
- [Congenitally Corrected TGA (ccTGA)](https://dfergs93.github.io/cardiac/cctga/)
- [Double Outlet Right Ventricle (DORV)](https://dfergs93.github.io/cardiac/dorv/)
- [Atrial Septal Defect (ASD)](https://dfergs93.github.io/cardiac/asd/)
- [Ventricular Septal Defect (VSD)](https://dfergs93.github.io/cardiac/vsd/)
- [Fontan Circulation](https://dfergs93.github.io/cardiac/fontan/)
- [Coarctation of the Aorta (CoA)](https://dfergs93.github.io/cardiac/coarctation/)
- [Ebstein Anomaly](https://dfergs93.github.io/cardiac/ebstein/)
- [Atrioventricular Septal Defect (AVSD)](https://dfergs93.github.io/cardiac/avsd/)

---

## General MRI Tips

!!! tip "General Approach"
    1. **Morphology first** — dark blood (HASTE/TSE) axial stack for situs, connections, great vessel relationships
    2. **Cine function** — SAX stack of each ventricle (measure volumes separately)
    3. **Flow** — 2D PC or 4D flow at Ao, PA, LPA, RPA, any shunt vessel
    4. **LGE** — assess fibrosis, especially in systemic RV patients
    5. **T1/T2 mapping** — if myocarditis, infiltrative, or congestive hepatopathy suspected

**Breath-holding:** Use free-breathing with respiratory navigator for uncooperative patients or complex anatomy requiring long sequences.

**Sedation/anesthesia:** Required for young children; coordinate with anesthesia for timing of sequences.
