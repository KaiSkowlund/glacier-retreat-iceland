# Glacier Retreat Analysis — Breiðamerkurjökull, Iceland

**Tools:** ArcGIS Pro, Landsat 8, Remote Sensing (NDSI, dNDSI, supervised classification)  
**Study Area:** Breiðamerkurjökull Glacier, Iceland  
**Year:** 2024

---

## Overview

A remote sensing analysis quantifying glacial retreat of Breiðamerkurjökull — an outlet glacier of Vatnajökull, Iceland's largest ice cap — between 2013 and 2022 using Landsat 8 multispectral imagery.

---

## Methods

**Data**
- Landsat 8 imagery: 2013 and 2022 scenes
- UTM Zone 28N projection for accurate area calculations
- Band combinations: B2/B6/B7 for snow/ice delineation

**Workflow**
1. Co-registered 2013 and 2022 Landsat 8 scenes in ArcGIS Pro using UTM Zone 28N
2. Calculated NDSI (Normalized Difference Snow Index) for both scenes to delineate ice extent
3. Computed dNDSI (difference NDSI) to isolate change between the two time periods
4. Applied supervised classification to confirm ice/non-ice boundaries
5. Reclassified dNDSI raster to quantify area of retreat

---

## Key Findings

| Metric | Value |
|---|---|
| Total glacial retreat (2013–2022) | 5.83 km² |
| Average annual retreat rate | ~648,000 m²/year |
| Local warming rate | 0.846°F per decade |
| Comparison to global average | ~3× faster |

- 5.83 km² of total ice loss over the 9-year study period, averaging approximately 648,000 m²/year
- The local warming rate of 0.846°F per decade is nearly three times the global average, consistent with amplified Arctic and sub-Arctic warming trends
- Results align with broader research on Vatnajökull retreat, contributing to evidence of accelerating glacial loss in Iceland

---

## Notes

This project was completed as part of Remote Sensing of the Environment at CU Boulder. Raw imagery and ArcGIS Pro project files are available upon request.
