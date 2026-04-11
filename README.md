Grad Careers — Customer Segmentation & Sales Analysis
Tool:Power BI | Domain: Ed-Tech / Career Services | Focus: Customer Value Segmentation & Regional Sales Strategy


Project Overview

This Power BI dashboard analyses customer purchasing behaviour and sales performance for **Grad Careers**, a career services provider offering mentoring, resume writing, LinkedIn profile optimisation, and interview preparation services.

The core objective was to move beyond aggregate sales figures and uncover **which customers are driving revenue, which services they prefer, and how this varies by geography** — enabling the business to shift from organic demand to a targeted, region-specific growth strategy.



🗂️ Dataset

Source: Grad Careers internal sales data
Scope: Customer transactions across Australian states and territories
Key Fields:Customer ID, State, Service Type, Transaction Value (AUD)

Customer Segmentation Methodology

Customers were segmented into three tiers based on total spend on Grad Careers services:

  | Segment | Spend Threshold | Description |
| 🔴 High-Value | > $1,000 AUD | Core revenue drivers, priority retention targets |
| 🟡 Moderate-Value | $600 – $1,000 AUD | Growth opportunity segment |
| 🟢 Low-Value | < $600 AUD | Volume segment, potential upsell candidates |

Key Insights
1. High-Value Segment Dominates Revenue
The High-Value segment generated $612K in total sales from 441 customers, making it the primary revenue engine of the business despite being a smaller portion of the total customer base.

2. Service Preferences Diverge Sharply by State
There is no uniform service preference across Australia. Regional demand patterns vary significantly:
NSW, QLD, VIC— High-Value customers strongly prefer the Mentoring Program and Resume (Service Fee), indicating a preference for long-term, relationship-based career support
WA — The highest-revenue High-Value state ($83.94K, 61 customers) shows a dramatically different preference, with customers favouring LinkedIn Profile and Interview Prep services — more immediate, tangible job-readiness tools

3. Organic Demand is Leaving Revenue on the Table
The heterogeneity in service preferences across states suggests the business is currently relying on organic demand rather than a deliberate, region-specific marketing strategy. This represents a significant untapped revenue opportunity.

---

Recommendations

Regional Marketing Tiers

Mentoring Focus States — NSW, QLD, VIC
- Lead campaigns with the Mentoring Program as the flagship offering
- Use bundled packages pairing Resume + Interview Prep as upsells
- KPI: Customer Lifetime Value (CLV) growth within the High-Value segment

Job Readiness Focus States — WA, ACT, TAS
- Reposition marketing to lead with LinkedIn Profile and Interview Prep as core offerings
- Develop time-sensitive campaign messaging around job market milestones (graduation season, new year job searches)
- KPI: Average Order Value (AOV) growth within the High-Value segment per region

High-Value Segment Retention Strategy
- Launch a "Mastery Track" or "Executive Coaching" subscription for top-tier customers
- Include quarterly one-on-one sessions with senior mentors and exclusive access to networking events
- This premium tier targets the highest-spending customers with a structured, recurring revenue model rather than one-off transactions


Tools & Skills Demonstrated

- Power BI — Interactive dashboard design, DAX measures, drill-through filtering
- Customer Segmentation — Rule-based tiering using spend thresholds
- Geographic Analysis — State-level sales breakdown and service preference mapping
- Business Intelligence — Translating data patterns into actionable marketing and product strategy


#Repository Structure

```
├── README.md
├── GradCareers_Segmentation.pbix   # Power BI dashboard file
└── screenshots/
    ├── dashboard_overview.png
    ├── high_value_segment.png
    └── regional_breakdown.png

🚀 How to View the Dashboard

1. Download the `.pbix` file from this repository
2. Open with Power BI Desktop (free download from Microsoft)
3. Use the state and segment slicers to explore regional breakdowns interactively


Author

[Vivek Daddala]
Master of Business Analytics — Deakin University
[LinkedIn Profile URL] | [Email]
