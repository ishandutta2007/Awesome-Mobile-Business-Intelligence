<div align="center">
  <img src="./assets/banner.svg" alt="Awesome Mobile Business Intelligence Banner" width="100%" />
</div>

<div align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Mobile%20BI-Ecosystem-38bdf8?style=flat-square" alt="Mobile BI Ecosystem" />
  <img src="https://img.shields.io/badge/Open%20Source-Self--Hosted-34d399?style=flat-square" alt="Open Source" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</div>

<br />

# 📱 Awesome Mobile Business Intelligence

## 🚀 Top Mobile Business Intelligence Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Mobile Executive Dashboards, Touch-Optimized Data Exploration, Push KPI Alerts & Self-Hosted BI*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile Business Intelligence (BI)**. These tools bring interactive dashboards, ad-hoc SQL/visual exploration, threshold-triggered push alerts, offline report caching, and natural-language data querying to iOS, Android, and mobile Progressive Web Apps (PWAs).

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosted BI platforms with mobile-responsive layouts and native wrappers (**Metabase**, **Apache Superset**, **Lightdash**, **Redash**, **Frappe Insights**), BI-as-code mobile-ready web apps (**Evidence**, **Observable Framework**), semantic headless BI layers (**Cube**), and mobile charting libraries — ideal for data teams, BI engineers, and developers building vendor-independent analytics portals.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global Mobile Business Intelligence (BI) market is estimated at **$23.1B–$25.8B in 2026** (up from ~$18.2B–$21.1B in 2025), expanding at a **~21%–22.2% CAGR** driven by cloud-native data stacks, 5G, and AI-assisted natural-language querying. The sector exhibits **medium concentration**: it is **concentrated at the top** around hyperscalers and enterprise suites (Google/Looker, Microsoft Power BI, Salesforce/Tableau, Oracle, Qlik) that bundle mobile BI into broader cloud ecosystems, while remaining **fragmented at the niche and mid-market layers** with specialized, embeddable, and open-source/self-hosted alternatives.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Annual Revenue / Valuation) descending.*

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Looker Mobile (Google Cloud)](https://google.com)** | Governed LookML dashboards, scheduled report delivery, and team sharing across iOS and Android. | `$5,000/mo` platform + `$30/user/mo` (Viewer) | `30-day` to `90-day` free trial for Looker Cloud Core (Looker Studio is free forever) | **~$350B+** (Alphabet / Google) |
| **[Microsoft Power BI Mobile](https://microsoft.com)** | Native iOS/Android/Windows BI app with touch-optimized mobile layouts, QR scanning, and live data alerts. | `$14/user/mo` (Power BI Pro, billed annually) | Free personal *My Workspace* forever (no sharing); `60-day` free trial for Pro/PPU | **~$245B+** (Microsoft) |
| **[Oracle Analytics Mobile App](https://oracle.com)** | Mobile BI and augmented analytics with voice-activated queries, AI insights, and interactive visualizations. | `$16/user/mo` (Professional Edition, OCI) | `30-day` free trial with `$300` Oracle Cloud credits + Always-Free OCI services | **~$53B+** (Oracle) |
| **[Tableau Mobile](https://tableau.com)** | Mobile analytics companion to filter, drill down, and interact with Tableau workbooks offline or online. | `$15/user/mo` (Viewer) / `$75/user/mo` (Creator) | `14-day` full-feature free trial (1-year free license for students & teachers) | **~$35B+** (Salesforce) |
| **[Qlik Sense Mobile](https://qlik.com)** | Associative analytics mobile app supporting full offline data engine downloads and push alerting. | `$300/mo` (Starter, up to 10 users & 10 GB data) | `30-day` full-feature free trial for Qlik Cloud Analytics | **~$1.3B+** (Qlik) |
| **[MicroStrategy Mobile (Strategy)](https://strategysoftware.com)** | Enterprise mobile intelligence with offline caching, write-back workflows, and barcode scanning. | `$13/user/mo` (Standard Plan, 50–300 user blocks) | `30-day` free trial, no credit card required | **~$460M+** (Strategy) |
| **[Domo Mobile](https://domo.com)** | Mobile-first cloud BI with real-time KPI cards, Buzz chat threads on charts, and anomaly push alerts. | `~$30,000/yr` (credit-based, unlimited users) | `30-day` enterprise free trial, no credit card required | **~$317M+** (Domo) |
| **[Sisense Mobile](https://sisense.com)** | Embeddable and mobile BI platform delivering pulse KPI alerts and natural-language querying. | `~$10,000/yr` (embedded/team starter deployment) | Guided `14-day` POC/trial environment via sales request | **~$150M+** (Sisense, est.) |
| **[Yellowfin BI](https://yellowfinbi.com)** | Collaborative analytics suite featuring mobile Signals (automated anomaly detection) and Stories. | `~$50/user/mo` (or `$500/mo` team deployment) | `30-day` free trial with full dashboard & Signals access | **~$50M+** (Yellowfin / Idera, est.) |
| **[Klipfolio](https://klipfolio.com)** | Cloud dashboard and metrics platform with mobile-responsive executive scorecards and real-time connectors. | `$90/mo` (Go plan, up to 4 users & 15 dashboards) | `14-day` free trial on all plans (free-forever PowerMetrics tier for 2 users / 2 metrics) | **~$20M+** (Klipfolio, est.) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars descending.*

- **[D3.js (`d3/d3`)](https://github.com/d3/d3)** [![GitHub_Stars](https://img.shields.io/github/stars/d3/d3?style=social&color=white)](https://github.com/d3/d3/stargazers)  
  Bespoke, interactive touch-enabled mobile data visualizations and custom SVG/Canvas charts.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Open-source operational and business analytics dashboard platform with mobile-responsive views and official mobile companion support over SQL and time-series stores.

- **[Apache Superset (`apache/superset`)](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source data exploration and visualization platform with mobile-friendly responsive grid dashboards, 40+ chart types, and SQL Lab.

- **[Apache ECharts (`apache/echarts`)](https://github.com/apache/echarts)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers)  
  Powerful open-source charting and data visualization library with touch-friendly mobile gestures, responsive layouts, and WebGL rendering.

- **[Chart.js (`chartjs/Chart.js`)](https://github.com/chartjs/Chart.js)** [![GitHub_Stars](https://img.shields.io/github/stars/chartjs/Chart.js?style=social&color=white)](https://github.com/chartjs/Chart.js/stargazers)  
  Simple yet flexible HTML5 Canvas charting library for responsive mobile web dashboards and PWAs.

- **[NocoDB (`nocodb/nocodb`)](https://github.com/nocodb/nocodb)** [![GitHub_Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative turning SQL databases into mobile-friendly smart spreadsheets, Kanban boards, galleries, and operational views.

- **[Metabase (`metabase/metabase`)](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Popular open-source BI and embedded analytics platform featuring mobile-responsive dashboards, interactive drill-through, subscriptions, and SQL/no-code query builders.

- **[Streamlit (`streamlit/streamlit`)](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Open-source Python framework for rapidly turning data scripts and Pandas/DuckDB queries into shareable, mobile-responsive interactive BI apps.

- **[PostHog (`PostHog/posthog`)](https://github.com/PostHog/posthog)** [![GitHub_Stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers)  
  Open-source product analytics, session replay, and mobile-friendly BI dashboard suite with native iOS/Android SDKs.

- **[ToolJet (`ToolJet/ToolJet`)](https://github.com/ToolJet/ToolJet)** [![GitHub_Stars](https://img.shields.io/github/stars/ToolJet/ToolJet?style=social&color=white)](https://github.com/ToolJet/ToolJet/stargazers)  
  Open-source low-code platform for building mobile-responsive internal BI dashboards and operational tools connected to SQL/NoSQL sources.

- **[Appsmith (`appsmithorg/appsmith`)](https://github.com/appsmithorg/appsmith)** [![GitHub_Stars](https://img.shields.io/github/stars/appsmithorg/appsmith?style=social&color=white)](https://github.com/appsmithorg/appsmith/stargazers)  
  Open-source internal app and BI dashboard builder with responsive mobile layouts and native database/API connectors.

- **[Redash (`getredash/redash`)](https://github.com/getredash/redash)** [![GitHub_Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers)  
  Lightweight open-source SQL query and visualization platform enabling teams to share mobile-friendly dashboards and threshold alerts across databases.

- **[DataEase (`dataease/dataease`)](https://github.com/dataease/dataease)** [![GitHub_Stars](https://img.shields.io/github/stars/dataease/dataease?style=social&color=white)](https://github.com/dataease/dataease/stargazers)  
  Open-source drag-and-drop BI and data visualization tool featuring dedicated mobile layout design modes, templates, and multi-source connectors.

- **[Cube (`cube-js/cube`)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Universal open-source semantic layer and headless BI API powering sub-second caching, access control, and consistent metrics for custom mobile BI apps.

- **[FL Chart (`imaNNeo/fl_chart`)](https://github.com/imaNNeo/fl_chart)** [![GitHub_Stars](https://img.shields.io/github/stars/imaNNeo/fl_chart?style=social&color=white)](https://github.com/imaNNeo/fl_chart/stargazers)  
  Leading open-source Flutter charting library for building native iOS and Android mobile BI apps with interactive line, bar, pie, scatter, and radar charts.

- **[Evidence (`evidence-dev/evidence`)](https://github.com/evidence-dev/evidence)** [![GitHub_Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers)  
  Open-source BI-as-code framework turning SQL and Markdown into fast, mobile-responsive static/SSR data apps backed by DuckDB WASM.

- **[Lightdash (`lightdash/lightdash`)](https://github.com/lightdash/lightdash)** [![GitHub_Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers)  
  Open-source Looker alternative built natively on dbt providing governed semantic metrics, mobile-accessible dashboards, and Slack/email scheduled deliveries.

- **[Vizro (`mckinsey/vizro`)](https://github.com/mckinsey/vizro)** [![GitHub_Stars](https://img.shields.io/github/stars/mckinsey/vizro?style=social&color=white)](https://github.com/mckinsey/vizro/stargazers)  
  Open-source low-code Python toolkit built on Plotly and Dash for creating modular, responsive multi-page analytics dashboards with minimal code.

- **[Observable Framework (`observablehq/framework`)](https://github.com/observablehq/framework)** [![GitHub_Stars](https://img.shields.io/github/stars/observablehq/framework?style=social&color=white)](https://github.com/observablehq/framework/stargazers)  
  Open-source static-site generator for building fast, reactive, mobile-friendly data apps and interactive reports using SQL, Python, R, and JavaScript.

- **[Rill (`rilldata/rill`)](https://github.com/rilldata/rill)** [![GitHub_Stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers)  
  Fast operational BI and conversational analytics dashboards built on DuckDB and ClickHouse.

- **[DuckDB-Wasm (`duckdb/duckdb-wasm`)](https://github.com/duckdb/duckdb-wasm)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb-wasm?style=social&color=white)](https://github.com/duckdb/duckdb-wasm/stargazers)  
  Run local analytical SQL queries directly inside mobile browsers and PWAs offline.

- **[Shaper (`taleshape-com/shaper`)](https://github.com/taleshape-com/shaper)** [![GitHub_Stars](https://img.shields.io/github/stars/taleshape-com/shaper?style=social&color=white)](https://github.com/taleshape-com/shaper/stargazers)  
  Minimal, SQL-first embeddable analytics dashboards powered by DuckDB.

- **[Victory Native (`FormidableLabs/victory-native-xl`)](https://github.com/FormidableLabs/victory-native-xl)** [![GitHub_Stars](https://img.shields.io/github/stars/FormidableLabs/victory-native-xl?style=social&color=white)](https://github.com/FormidableLabs/victory-native-xl/stargazers)  
  High-performance React Native charting and data visualization library powered by Skia and Reanimated for smooth 60fps mobile analytics dashboards.

- **[Frappe Insights (`frappe/insights`)](https://github.com/frappe/insights)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/insights?style=social&color=white)](https://github.com/frappe/insights/stargazers)  
  100% open-source business intelligence and visual query builder designed for non-technical and technical users with mobile-responsive reporting.

**Frameworks for building custom systems**: Combine **Metabase / Apache Superset / Lightdash** (for self-hosted BI) with **Cube** (for semantic metrics and caching), **DuckDB / ClickHouse**, and **FL Chart / Victory Native** for bespoke native iOS and Android BI apps.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Business-Intelligence&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Business-Intelligence&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Mobile Business Intelligence**! 🙏  
If this curated list helped you or your team, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new mobile BI tools
- 📢 **Sharing** it with your data & engineering community
- ☕ **[Buying me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Mobile Business Intelligence tools caching corporate KPIs, customer metrics, or financial reports on mobile devices must enforce Row-Level Security (RLS), SSO/OIDC authentication, biometric app locks, and GDPR/SOC 2 compliance.
- Self-hosted open-source BI servers require HTTPS/TLS encryption, read-only database replicas for analytical queries, and query timeout/rate limits.

---

**Made for BI architects, data analysts, mobile developers, executives, and open-source builders.**  
Let's make mobile business intelligence more open, responsive, and self-hostable.
