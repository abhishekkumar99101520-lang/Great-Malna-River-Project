# Great-Malna-River-Project

Geotechnical analysis of embankment **steady-state seepage** and **slope stability** using **GeoStudio 2025.2.1** (`SEEP/W` and `SLOPE/W`). This project evaluates the hydraulic behavior of an earthen embankment under reservoir loading and quantifies the improvement in slope stability achieved by adding a drainage rock / toe drain.

---

## Project Overview

Three coupled GeoStudio models are included in this repository:
1. **Seepage Analysis (`Seepage through Embankment.gsz`)**: Steady-state `SEEP/W` analysis of a 12 m high embankment with an 11 m reservoir total head (both baseline and with a toe drain).
2. **Slope Stability – Before Drainage Rock (`project before drainage rock.gsz`)**: Coupled `SEEP/W` → `SLOPE/W` limit equilibrium analysis of the baseline embankment.
3. **Slope Stability – After Drainage Rock (`real embankment project.gsz`)**: Coupled `SEEP/W` → `SLOPE/W` analysis demonstrating the increase in Factor of Safety after introducing a drainage rock.

---

## Key Results Summary

| Analysis Case | Software Module | Method | Factor of Safety (FOS) |
| :--- | :--- | :--- | :---: |
| **Baseline (Before Drainage Rock)** | SEEP/W + SLOPE/W | Morgenstern-Price (Half-Sine) | **1.594** |
| **With Drainage Rock (After)** | SEEP/W + SLOPE/W | Morgenstern-Price (Half-Sine) | **1.876** |

> **Improvement:** Adding the drainage rock increases the Factor of Safety from **1.594** to **1.876** (**+0.282**, or **~17.7% improvement**), lowering the phreatic surface near the downstream toe and reducing destabilizing pore-water pressures.

### Analysis Plots

<img width="1226" height="782" alt="Seepage Analysis" src="https://github.com/user-attachments/assets/6a86d99b-e589-4e53-bab0-86491d945910" />
<img width="1247" height="763" alt="Slope Stability Before Drainage Rock" src="https://github.com/user-attachments/assets/ac133351-6137-45f3-9da9-800fba701712" />
<img width="1232" height="792" alt="Slope Stability After Drainage Rock" src="https://github.com/user-attachments/assets/62f07d73-3f0b-49fb-b0dc-15db5741b527" />

---

## Detailed Model Parameters

### 1. Steady-State Seepage (`SEEP/W`)
* **Unit System:** SI
* **Embankment Fill Hydraulic Model:** Saturated / Unsaturated (`Fill VWC Function` & `Fill K Function`)
* **Saturated Hydraulic Conductivity ($K_x$):** $1 \times 10^{-6}\text{ m/s}$ ($K_y'/K_x' = 1$)
* **Porosity / Saturated VWC:** $0.50$ (Silt sample function, Van Genuchten estimation)
* **Boundary Conditions:**
  * Upstream Reservoir: Constant Total Head = $11\text{ m}$
  * Downstream Slope: Zero Water Rate ($0\text{ m}^3/\text{s}$, review enabled)
* **Mesh:** 2D Geometry, Area = $336\text{ m}^2$, Global Element Size = $1\text{ m}$

### 2. Slope Stability (`SLOPE/W`)
* **Parent Analysis:** Steady-State Seepage (PWP conditions imported from last step)
* **Method:** Morgenstern-Price (Half-Sine interslice force function)
* **Slip Surface Search:** Entry and Exit (Left to Right), 30 slices
* **Material Properties (Mohr-Coulomb):**
  * **Embankment Fill:** $\gamma = 18\text{ kN/m}^3$, $c' = 5\text{ kPa}$, $\phi' = 30^\circ$
  * **Foundation:** $\gamma = 19\text{ kN/m}^3$, $c' = 0\text{ kPa}$, $\phi' = 32^\circ$
* **Baseline Critical Slip Surface (Slip Surface #178):**
  * Factor of Safety: **1.594** (378 of 405 slip surfaces converged)
  * Slip Mass Volume: $38.97\text{ m}^3$ | Weight: $709.69\text{ kN}$
  * Resisting Moment: $5,280.68\text{ kN}\cdot\text{m}$ | Activating Moment: $3,312.85\text{ kN}\cdot\text{m}$
  * Radius: $15.11\text{ m}$ | Center: $(52.36,\; 24.02)\text{ m}$

---

## Repository Structure

```text
Great-Malna-River-Project/
├── Seepage Analysis/
│   ├── Seepage through Embankment.gsz
│   ├── Seepage_Analysis_Report.html
│   └── Seepage_Analysis_Results.pdf
├── Slope Stability – Before Drainage Rock/
│   ├── project before drainage rock.gsz
│   ├── Slope_Stability_Before_Report.html
│   └── Slope_Stability_Before_Results.pdf
├── Slope Stability – After Drainage Rock/
│   ├── real embankment project.gsz
│   └── Slope_Stability_After_Results.pdf
└── README.md
