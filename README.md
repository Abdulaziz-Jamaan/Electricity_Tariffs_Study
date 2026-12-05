# Electricity Tariffs Study

An Input-Output (I-O) econometric and sectoral analysis evaluating direct and indirect electricity cost multipliers, cost pass-through dynamics, and Gross Operating Surplus (GOS) margin impacts across key industrial and commercial sectors.

## Overview

Electricity tariff adjustments affect firms both **directly** (through own electricity consumption) and **indirectly** (through upstream supply chains and intermediate inputs). This repository models sectoral cost sensitivity using Input-Output matrices and evaluates how cost shocks translate into margin compression and GOS erosion under varying pass-through assumptions.

## Key Analytical Components

- **Direct & Indirect Electricity Multipliers:** Measures total electricity cost intensity across sectors by decomposing direct usage and supply-chain propagation.
- **Cost Shock & Margin Compression:** Evaluates output price/cost impacts under tariff shock scenarios (e.g., a 20% electricity tariff increase) and translates cost increases into basis points (`bps`).
- **GOS Margin & Erosion Analysis:** Assesses baseline Gross Operating Surplus margins and relative GOS erosion under zero and partial pass-through scenarios.
- **Sectoral Pass-Through Sensitivity:** Examines how varying pass-through rates affect operating margins across industrial and service/trade activities.

## Sample Focus Sectors (Illustrative Benchmark Outputs)

| Code | Sector | Total Multiplier (%) | Cost Impact @ 20% Shock (%) | Margin Impact @ 20% Shock (bps) | GOS Erosion @ 20% Shock, 0% Pass-Through (%) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **11** | Manufacture of beverages | 3.30 | 0.66 | 66.06 | 2.23 |
| **23** | Manufacture of other non-metallic mineral products | 2.36 | 0.47 | 47.30 | 1.51 |
| **24** | Manufacture of basic metals | 2.34 | 0.47 | 46.72 | 1.85 |
| **20** | Manufacture of chemicals and chemical products | 2.13 | 0.43 | 42.53 | 1.33 |
| **47** | Retail trade | 1.40 | 0.28 | 28.09 | 0.53 |
| **55** | Accommodation | 0.91 | 0.18 | 18.19 | 0.38 |
| **46** | Wholesale trade | 0.90 | 0.18 | 17.95 | 0.30 |
| **56** | Food and beverage service activities | 0.88 | 0.18 | 17.57 | 0.47 |
| **10** | Manufacture of food products | 0.86 | 0.17 | 17.20 | 0.57 |

## Methodological Notes & Assumptions

- **Fixed-Coefficient I-O Framework:** Standard Input-Output multipliers assume fixed technical coefficients in the short-to-medium term (no immediate input substitution) and linear cost transmission across intermediate linkages.
- **Pass-Through Mechanics:** Margin compression depends on the extent to which firms absorb higher input costs versus passing them through to output prices.

## Tech Stack & Tools

- **Python** (`pandas`, `numpy`, `matplotlib`)
- **Jupyter Notebook**
- **Excel / Input-Output Tables**

## Repository Structure

```text
Electricity_Tariffs_Study/
├── Electricity_Tariffs_Study.ipynb                        # Analytical notebooks for I-O multipliers, pass-through, and charts
├── SUT_and_IO_By_Divisions_Avg_2018_2023.xlsx             # Input-Output and sectoral reference datasets (if permitted/public)
├── outputs/                                               # Summary tables and visualizations
└── README.md
