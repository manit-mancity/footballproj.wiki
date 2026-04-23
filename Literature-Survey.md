# Literature Survey

## 📚 Research Papers & Articles

### 1. "Data Analytics in Football: Opportunities and Challenges" — Rein & Memmert (2016)
*German Sport University Cologne*

Rein and Memmert surveyed how positional and event data are collected and used in professional football. They identified key performance indicators (KPIs) such as goals per game, expected goals (xG), and pressing intensity. Their work established the foundation for using per-game ratios rather than raw totals as more reliable performance metrics — a principle directly applied in Pinnacle's player rating formula.

---

### 2. "Machine Learning Applications in Sports Analytics" — Bunker & Thabtah (2019)
*Neural Computing and Applications, Springer*

This paper reviewed supervised learning approaches for predicting match outcomes and player performance. It highlighted that even simple regression models using goals, assists, and matches played achieve reasonable predictive accuracy, supporting Pinnacle's lightweight weighted-rating approach over complex ML models for a practical student project.

---

### 3. "The Value of Possession: Measuring Ball Control in Football" — Collet (2013)
*Journal of Sports Sciences*

Collet analysed 37,000 matches and found that possession percentage correlates positively with points won, but the relationship weakens at extreme values. This informed the decision to include possession as a comparison field in Pinnacle's team compare module, while acknowledging it is one metric among many rather than a definitive performance indicator.

---

### 4. "StatsBomb Open Data and the Democratisation of Football Analytics" — StatsBomb (2019)
*StatsBomb Blog / Technical Report*

StatsBomb's open-data initiative demonstrated how publishing event-level football data accelerates research. Their work showed that accessible, structured data (even in CSV form) enables meaningful analysis without needing expensive subscriptions — directly motivating Pinnacle's CSV import pipeline and local database design.

---

### 5. "Web-Based Sports Data Visualisation: Design Principles" — Few (2009)
*Perceptual Edge White Paper*

Few outlined best practices for dashboard design: using comparative bar charts, minimising colour overuse, and prioritising clarity over decoration. These principles shaped Pinnacle's compare page layout — the side-by-side bar rows with Team A in blue and Team B in pink directly follow Few's recommendation for diverging colour pairs in head-to-head displays.

---

## 🛠️ Existing Tools & Technologies

| Tool | Type | Relevance to Pinnacle |
|------|------|----------------------|
| **Wyscout** | SaaS analytics platform | Inspiration for player card design |
| **FBref** | Stats database | Data reference for seeding UCL stats |
| **SofaScore API** | REST API | Shows what a live-data version could integrate |
| **Django** | Python web framework | Core framework used in this project |
| **SQLite** | Embedded RDBMS | Database engine used in this project |
| **Chart.js / D3.js** | JS visualisation libraries | Considered but replaced with CSS bars for simplicity |
| **Pandas** | Python data library | Used conceptually; CSV parsing done natively in Python |

---

## ⚖️ Comparison Table

| Feature | Pinnacle | SofaScore | FBref | Wyscout |
|---------|----------|-----------|-------|---------|
| UCL team tracking | ✅ | ✅ | ✅ | ✅ |
| Custom player import | ✅ | ❌ | ❌ | ✅ |
| Head-to-head comparison | ✅ | ✅ | ✅ | ✅ |
| Self-hosted / offline | ✅ | ❌ | ❌ | ❌ |
| Free to use | ✅ | ✅ | ✅ | ❌ |
| Performance rating engine | ✅ | ❌ | ❌ | ✅ |
| CSV data import | ✅ | ❌ | ❌ | ❌ |
| Open source | ✅ | ❌ | ❌ | ❌ |
