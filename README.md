# KYC Funnel & City Verification Analysis 

Exploratory data analysis of customer **KYC (Know Your Customer)** verification funnel performance across cities using Python (`pandas`, `matplotlib`).

## Overview 
- **Funnel Statuses:** `verified`, `pending`, `rejected`, and `unverified` (`unverified` is analyzed separately as initiation before verification review).
- **Notebook:** [`kyc_funnel_analysis.ipynb`](kyc_funnel_analysis.ipynb)
- **Dataset:** Simulated digital bank data
- **Source:** [Ngulik Data](https://ngulikdata.com/datasets)

## Key Visual & Insights
### 1. Customer Status Distribution
![Customer Status Distribution](images/status_nasabah.png)

`Pending` and `Rejected` statuses are grouped under the active verification process. While there 31.7% successfully complete verification, `pending` and `rejected` combined account for ~46.1% of total potential acquisition-highlighting a substantial bottleneck before full verification.

### 2. `verified` vs. `pending + rejected` Comparison
![Verified vs Pending and Rejected](images/verified-pending+rejected.png)

Jakarta (57), Surabaya (32), and Bandung (21) record the highest absolute counts of `pending + rejected` cases, which also aligns with their high `verified` volumes (212, 101, and 89 respectively), highlighting the volume heavily concentrated in major cities

### 3. `verified` Ratio Across Cities
![Verified Ratio Across Cities](images/verified_ratio.png)

Across cities, `verified` ratios very noticeably around the **78.1%** cross-city average, with **Depok** leading at **93.8** and **Bogor** at the bottom with **54.5%**. Several cities outperform the average, led by **Palembang** (`92.9%`), **Balikpapan** (`90.0%`), **Tangerang** (`87.7%`), **Makassar & Pekanbaru** (`85.7%`), followed by **Bandung** (`80.9%`), **Bekasi** (`80.0%`), **Jakarta** (`78.8%`), and **Semarang** (`78.4%`)-whereas cities below the mean such as **Bogor** (`54.5%`) and etc, indicate higher relative friction in completing verification. Paired with the volume comparison in the previous chart, high-activity cities drive large raw counts, while lower-ratio cities highlight where verification efficiency can be improved the most.

## Recommendations 
- **Investigate verification friction:** Audit `pending` queues and `rejected` reason-especially in lower-ratio cities such as **Bogor**, **Padang**, **Malang**, and **Bali** to identify wheter bottlenecks stem from document quality, user onboarding friction, or manual review delays.
- **Keep funnel stage distinct:** Track `unverified` initiation drop-offs separately from active verification so pre-review drop-off is not confused with verification bottlenecks.
- **Pair ratios with volume context:** Evaluate verification ratios alongside total applicant and `pending + rejected` counts so prioritization balances high-volume hubs with severe percentage outliers.
