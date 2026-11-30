# KYC Funnel & City Verification Analysis 

Exploratory data analysis of customer **KYC (Know Your Customer)** verification funnel performance across cities using Python (`pandas`, `matplotlib`).

## Overview 
- **Funnel Statuses:** `verified`, `pending`, `rejected`, and `unverified` (`unverified` is analyzed separately as initiation before verification review).
- **Notebook:** [`kyc_funnel_analysis.ipynb`](kyc_funnel_analysis.ipynb)

## Key Visual & Insights
### 1. Customer Status Distribution
![Customer Status Distribution](images/status_nasabah.png)
`Pending` and `Rejected` statuses are grouped under the active verification process. While there 31.7% successfully complete verification, `pending` and `rejected` combined account for ~46.1% of total potential acquisition-highlighting a substantial bottleneck before full verification.

### 2. `verified` vs. `pending + rejected` Comparison
![Verified vs Pending and Rejected](images/verified-pending+rejected.png)
Jakarta (57), Surabaya (32), and Bandung (21) record the highest absolute counts of `pending + rejected` cases, which also aligns with their high `verified` volumes (212, 101, and 89 respectively), highlighting the volume heavily concentrated in major cities

### 3. `verified` Ratio Across Cities
![Verified Ratio Across Cities](images/verified_ratio.png)
Across cities, verification ratios vary widely around the ** 78.1%** cross-city average, with **Depok** leading at the top (`93.8%`) and **Bogor** at the bottom (`15.9%
