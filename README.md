# ATMS 523 Final Exam Part 2

This repository contains code and analysis for **ATMS 523 Final Exam Part 2**, focused on exploring the relationship between freeze events in Plant City, Florida and the El Niño–Southern Oscillation (ENSO).

## Overview
- Uses **NOAA GHCN Daily data** for Plant City (`USC00087205`) to calculate monthly counts of freeze days (TMIN ≤ 28°F).
- Restricts analysis to the **October–January** growing season over the baseline period **1991–2020**.
- Merges freeze counts with **NOAA CPC ENSO indices** (NINO1+2, NINO3, NINO4, NINO3.4).
- Computes **Pearson correlation coefficients** to determine which ENSO region is most strongly related to Florida freeze risk.

## Key Results
- The ENSO index with the strongest absolute correlation to freeze days is **NINO4**.
- Negative correlation indicates that **cooler SST anomalies in the central/western Pacific (NINO4 region)** are linked to increased freeze risk in Florida.

## Data Sources
https://www.cpc.ncep.noaa.gov/data/indices/sstoi.indices (ENSO Anomalies)
GHCN daily temperature for Plant City, Florida
