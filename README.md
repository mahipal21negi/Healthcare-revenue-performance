Healthcare Staffing Performance — Root Cause Analysis

An interactive Power BI diagnostic dashboard tracking active Time-on-Assignment (TOA), estimated monthly revenue, and staffing funnel performance before and 
after a submission policy change.

1. Key Findings (Latest Period: Sep 2026)

a. Active TOA: 800 (33.61% over the 12 months, down from 1,200)

b. Total Placements: 12K with a 36.50% overall placement rate

c. Revenue Trend: Estimated monthly revenue declined from $19.5M to $13.6M

d. Top Segments: Registered Nurses (284) and Travel Nurses (141) represent over half of active TOA; Private/Commercial hospitals lead by facility type 
   (295, 36.88%)
   
e. Root Cause: After the policy change, candidate submissions dropped from >30K to <10K. Placement rate improved from 35%` to 40%, but the sharp 
   drop in submission volume drove the decline in active assignments and revenue.

2. Dashboard Features

a. Interactive slicers for Date Period (`DD-MM-YYYY`), Job Region, Healthcare Role, and Hospital Type

b. One-click bookmark button to reset all filters (`Ctrl + Click` in Power BI Desktop)

c. Regional, role-level, and hospital-type breakdowns alongside 12-month TOA and revenue trends

d. Before-vs-after policy comparison across submissions and placement rate

> **Note on Sample Data:** This dashboard uses a synthetic, illustrative sample dataset (`Nov 2025 – Sep 2026`) built to model the operational impact of the single-state commission policy. Earlier events—including post-COVID competitor poaching, the 2023 data breach (~30% revenue share loss), and ongoing margin pressure—are included as qualitative business context and are not plotted inside this snapshot.
Use code with caution.


The decline in active assignments and revenue reflects two earlier market pressures followed by one acute internal policy shock captured directly in the **Nov 2025 – Sep 2026** dashboard:

### 1. Primary Driver (Dashboard-Verified): State-Locked Commission Policy
Management introduced a strict rule tying recruiter incentives to the state on a candidate's driver's license. For example, if a healthcare professional held a New Jersey (NJ) driver's license, recruiters could only submit them to roles inside NJ; cross-state submissions earned zero commission or incentive.

- **Observed impact:** Candidate submissions fell from **>30K** (*Before Policy*) to **<10K** (*After Policy*). Placement rate edged up from **~35%** to **~40%** because recruiters only submitted narrow local matches, yet the loss of submission volume drove **Active TOA down 33.61% (`1,200` to `800`)** and pulled **Estimated Monthly Revenue down from `$19.5M` to `~$13.6M`**.
- **Current status:** Leadership later revoked the single-state restriction. Because active assignments lag submissions, the Sep 2026 snapshot only reflects the earliest flattening in revenue (`$13.6M` to `~$13.7M`) rather than a full rebound.

### 2. Earlier Structural Shock (Stakeholder Context, Pre-Dashboard): 2023 Competitor Poaching & Data Breach
Following peak pandemic demand, high staffing margins attracted new entrants. A competitor opened an office in the same location, recruited experienced team members with higher salaries, and gained access to internal data taken during those exits. The resulting **2023 data breach** cost the business roughly **30% of revenue share** prior to the 2025–2026 window shown in this report.

### 3. Ongoing Market Pressure (Qualitative Feedback): Margin Compression
Interviews with healthcare staff indicated that competing agencies were operating on slimmer margins and passing a larger share of the bill rate to clinicians as higher pay. While pay-rate and margin fields are not yet modeled in this dashboard, narrower pay competitiveness creates steady headwinds alongside the policy-driven volume drop.
Use code with caution.
