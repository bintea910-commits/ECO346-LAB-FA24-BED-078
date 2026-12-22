# ECO346 Final Lab — Section B

**Course:** Data Visualization Techniques for Economists  
**Course Code:** ECO346  
**Registration Number:** FA24-BED-078  
**Focus Country:** Grenada (GRD)  
**Focus District:** Karachi Malir (District Code: 309)

## 1. Project Overview

This lab examines two changes in data visualization:

- **W2:** Comparing area representation under the Robinson and Equal Earth map projections.
- **D3:** Recalculating district-level foreign remittance shares without household weights and examining the resulting Fisher–Jenks classification.

All calculations and maps were produced using Python in Google Colab. Data were read directly from the course repository.

## 2. W2 — Robinson Projection

The world map was created using Natural Earth geographic data and World Bank personal remittances received as a percentage of GDP for 2023.

Equal Earth and Robinson projections were compared to examine differences in the representation of geographical area. Antarctica was excluded from the area calculations.

### Results

| Measure | Result |
|---|---:|
| Africa's area share in Robinson | 19.2% |
| Europe's area share in Robinson | 20.7% |
| Focus-country area ratio (Pakistan) | 0.91 |

Grenada did not have a separate map unit in the geographic dataset, so Pakistan was used for the focus-country area ratio.

The ratio of 0.91 indicates that Pakistan's calculated area in Robinson was approximately 9% smaller than in Equal Earth. This illustrates how map projections can distort the representation of geographical area. Equal Earth preserves area, whereas Robinson is a compromise projection.

**Figure:** `Figure_W2_Robinson.svg`

## 3. D3 — No Household Weights

The PSLM 2019 household dataset was used to calculate district-level foreign remittance shares without household weights.

For each district, households with missing remittance values were excluded. A household was classified as receiving foreign remittances when `hh_inc_remit_for` was greater than zero.

The unweighted share was calculated as:

Unweighted share = (Households receiving foreign remittances / Households with valid remittance values) × 100

Five Fisher–Jenks classes were used to classify the district-level unweighted shares.

### Focus District Results

| Measure | Result |
|---|---:|
| Focus district | Karachi Malir |
| District code | 309 |
| Number of households | 153 |
| Unweighted remittance share | 0.0% |
| Fisher–Jenks class | 1 |

Karachi Malir remained in class 1 because its observed unweighted remittance share was zero.

My prediction that the unweighted share would remain about the same was supported. This demonstrates the role of survey weights in representing a population. Removing weights did not change Karachi Malir's zero share. The classification also placed the district in the lowest Fisher–Jenks class.

**Figure:** `Figure_D3_Unweighted.svg`

## 4. Data Sources

- World Bank personal remittances received (% of GDP).
- Natural Earth world map dataset.
- PSLM 2019 household survey data.
- Pakistan district boundary dataset.

All datasets were accessed directly from the course repository:

`https://github.com/rafi-amiruddin/DVTE`

## 5. Repository Structure

```text
ECO346-LAB-FA24-BED-078/
│
├── code/
│   ├── W2.py
│   └── d3.py
│
├── figures/
│   ├── Figure_W2_Robinson.svg
│   └── Figure_D3_Unweighted.svg
│
└── README.md
```

## 6. Software

- Python
- Pandas
- GeoPandas
- Matplotlib
- Mapclassify
- Google Colab

## 7. Conclusion

The lab demonstrates that map projections affect the visual representation of geographical area and that household weights can affect district-level statistical estimates. The W2 comparison highlights projection distortion, while D3 shows how removing household weights affects remittance-share calculations and their classification.
