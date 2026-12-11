# 📊 Sales Lead Analysis Dashboard 

An interactive Power BI dashboard that tracks lead volume, lead sources, monthly trends, lead status and completion rate, to help identify where leads are coming from and where they are being lost.

![Dashboard Preview]<img width="1920" height="1080" alt="dashboard (1)" src="https://github.com/user-attachments/assets/9f07838f-192a-4613-b00c-67b0c2750d59" />


> Power BI theme used: `PowerBI_Professional_Theme.json` (View → Themes → Browse for themes)

---

## 🎯 Objective

- Understand **how many leads** are generated and from **which channels**
- Track **monthly lead trends** to spot seasonality
- Analyse **lead status** distribution (Dead, Duplicate, Completed, etc.)
- Measure the **completion rate** of leads and highlight areas for improvement

## 📌 Key Metrics (KPIs)

| Metric | Value |
|---|---|
| Total Leads | **5,403** |
| Total Revenue | **3,713K** |
| Completion % | **3.48%** |

## 📈 Dashboard Components

| Visual | Description |
|---|---|
| **KPI Cards** | Total Leads and Total Revenue at a glance |
| **Donut Chart** | Total Leads by Source (Inbound, WhatsApp, Website, Reminder, Repeat, Reference, Outbound, Web Order) |
| **Column Chart** | Total Leads by Month (January to November) |
| **Bar Chart** | Total Leads by Status (Dead, Duplicate, Completed, Follow Up, Commission Due, etc.) |
| **Gauge Chart** | Completion % of leads |

## 🔍 Key Insights

1. **Inbound is the dominant source**: about **68% (3,674)** of all leads come from inbound, followed by a second channel at about **24.65% (1,332)**.
2. **Lead quality is a concern**: the large majority of leads end up as **Dead**, and a further big share are **Duplicate**.
3. **Low conversion**: only **3.48%** of leads reach *Completed* status.
4. **Seasonality**: lead volume peaks in **January, May and September**, and dips sharply in **February and March**.
5. **Opportunity**: reducing duplicate entries and improving follow-up could significantly lift completion rate and revenue.

## 💡 Recommendations

- Add **duplicate-check validation** at lead entry
- Improve **follow-up process** for leads in Follow Up / Communicate to Ops stages
- Investigate the **Feb–Mar dip** and plan campaigns to offset it
- Diversify sources, since over two-thirds of leads depend on a single channel

## 🛠️ Tools Used

- **Power BI Desktop**: data modelling, DAX measures, visualisation
- **Excel / CSV**: Sales Data


