<!--
  Aiki's GitHub Profile README
  Before publishing:
  1. Replace YOUR_GITHUB_USERNAME with your GitHub username.
  2. Replace the contact and project placeholders.
  3. Remove any project blocks you are not ready to showcase.
-->

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:111827,55:0F766E,100:0891B2&height=220&section=header&text=Aiki&fontSize=58&fontColor=F8FAFC&fontAlignY=36&desc=Aspiring%20Data%20Analyst%20%7C%20Future%20Data%20Engineer&descSize=17&descAlignY=59&descColor=E2E8F0" alt="Aiki — Aspiring Data Analyst and Future Data Engineer" width="100%" />

  <h3>Turning raw data into useful insights — and building toward the systems behind them.</h3>

  <p>
    <a href="https://github.com/Jakii21">
      <img src="https://img.shields.io/badge/GitHub-View%20my%20work-181717?style=for-the-badge&logo=github" alt="GitHub" />
    </a>
    <a href="https://www.linkedin.com/in/YOUR_LINKEDIN_USERNAME/">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:jaabasola08.com">
      <img src="https://img.shields.io/badge/Email-Say%20hello-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=14B8A6&center=true&vCenter=true&width=650&lines=Data+Analytics+%7C+SQL+%7C+Python;Exploring+data%2C+finding+patterns%2C+sharing+insights;Growing+toward+Data+Engineering+%26+ETL+pipelines" alt="A short introduction to Aiki's data journey" />
</div>

---

## 👋 About Me

Hi, I'm **Aiki** — an aspiring **Data Analyst** working toward a future in **Data Engineering**.

I enjoy exploring datasets, asking better questions, and using data to support clear, practical decisions. My immediate goal is to grow into a Data Analyst role; alongside that, I'm building the foundations for Data Engineering: databases, data workflows, and reliable pipelines.

- 🎯 **Current focus:** Building practical, job-ready Data Analytics skills.
- 🧭 **Long-term direction:** Data Engineering and scalable data workflows.
- 🧰 **What I'm working with:** EXCEL, POWER BI, SQL, Python, MySQL, PostgreSQL, Git, Docker, and Bash.
- 📌 **My approach:** Learn by building, document the process, and explain the results clearly.

## 🧩 What You'll Find in My Portfolio

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Data Analytics</h3>
      <p>Projects focused on turning data into understandable findings.</p>
      <ul>
        <li>Data cleaning and preparation</li>
        <li>Exploratory data analysis</li>
        <li>SQL querying and analysis</li>
        <li>Business questions, insights, and recommendations</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ Data Engineering</h3>
      <p>Projects as I develop the skills to build dependable data workflows.</p>
      <ul>
        <li>Data ingestion and transformation</li>
        <li>ETL / ELT workflow foundations</li>
        <li>Relational databases and data modeling</li>
        <li>Automation and containerized development</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🚀 Featured Projects

> **Project gallery:** Replace each placeholder with a real repository, a short explanation, and evidence of what you learned or achieved. A small, well-documented project is more valuable than an inflated claim.

<!-- PROJECT 1: AgriPrice Monitor — real project (Data Analytics + Data Engineering). -->
<details open>
  <summary><strong>🌾 AgriPrice Monitor — Philippine Agricultural Market Price Monitoring &amp; Analytics System</strong> · <code>Data Analytics</code> · <code>Data Engineering</code></summary>
  <br />

  **The question:** How do agricultural commodity prices differ across public markets in Parañaque, Las Piñas, and Muntinlupa — and how can that price data be collected, cleaned, and refreshed automatically instead of by hand?

  **Project overview:** AgriPrice Monitor is a Python-based ETL and analytics project that collects daily agricultural market price information from the Department of Agriculture's **Bantay Presyo** website. It retrieves prices for rice, vegetables, meat, and fruits across selected public markets, cleans and validates the extracted records with Pandas, and loads them into a relational MySQL database. SQL queries and an analytics view then prepare the stored data for Power BI reporting, allowing users to explore average prices, compare markets, and examine individual commodity price records.

  **Pipeline overview:**

  ```text
       DA Bantay Presyo
              |
              v
     Python Web Scraping
       (Requests, BS4)
              |
              v
    Data Cleaning & Transformation
            (Pandas)
              |
              v
       Data Validation
              |
              v
      MySQL Database
      (agriproject_db)
              |
              v
      SQL Analytics
    (vw_price_analysis)
              |
              v
      Power BI Dashboard
  ```

  | | Details |
  |---|---|
  | **Tools** | Python, Pandas, Requests, Beautiful Soup, MySQL (Workbench), Power BI |
  | **Data source** | Department of Agriculture (DA) — Bantay Presyo |
  | **Commodity coverage** | Rice, vegetables, meat, and fruits |
  | **Geographic coverage** | Parañaque, Las Piñas, and Muntinlupa |
  | **Database** | MySQL — `agriproject_db` (cities, markets, categories, items, sources, price records) |
  | **Analytics view** | `vw_price_analysis` |
  | **Methods** | Automated web scraping, text and price standardization, validation of required columns and price validity, relational modeling, joins and aggregations, duplicate handling with `ON DUPLICATE KEY UPDATE` |
  | **Key finding** | `vw_price_analysis` exposes average, minimum, and maximum prices plus market-level price differences for the same item across monitored locations |
  | **Output** | Three-page Power BI dashboard — Market Price Overview, Market & Item Comparison, and Price Data Explorer |
  | **Status** | ✅ Completed — core development |

  **What I learned:** Developing this project strengthened my understanding of end-to-end ETL development, web scraping of AJAX-backed government websites, Python data cleaning and validation, relational database design, SQL joins and aggregations, duplicate handling, and preparing structured datasets for business intelligence reporting.

  **Next:** A web-based dashboard is planned as an additional interactive interface for exploring agricultural market prices.

  <p>
    <a href="https://github.com/Jakii21/Agriculture-Market-Price-Monitoring"><img src="https://img.shields.io/badge/View%20project-181717?style=for-the-badge&logo=github" alt="View project repository" /></a>
  </p>
</details>

<!-- PROJECT 2: Philippine Road Safety & Urban Mobility Data Platform. -->
<details open>
  <summary><strong>Philippine Road Safety &amp; Urban Mobility Data Platform</strong> · <code>Data Engineering</code> · <code>Data Analytics</code></summary>
  <br />

  <p align="center">
    <img src="https://raw.githubusercontent.com/Jakii21/Philippine-Road-Safety-Urban-Mobility-Data-Platform/main/docs/screenshots/dashboard_ii_desktop.png" alt="Dashboard II — standalone road safety and urban mobility explorer" width="100%" />
  </p>

  **The question:** How do road crash trends in Metro Manila relate to traffic growth, road-network composition, and public transport access — and how can data from three different public sources be turned into trustworthy, analysis-ready datasets?

  **Project overview:** An end-to-end data platform that ingests PSA road crash statistics, MMDA Annual Average Daily Traffic (AADT) reports, and OpenStreetMap road and transport data; preserves raw extracts in a Bronze layer; cleans and validates them into Parquet in Silver; loads a PostgreSQL + PostGIS Gold warehouse; and models four analytics marts with dbt Core. Two dashboards deliver the evidence: a live Flask + Chart.js reporting dashboard backed by PostgreSQL, and **Dashboard II**, a standalone static explorer that opens directly in a browser from an embedded snapshot.

  **Pipeline overview:**

  ```text
  PSA OpenSTAT ───► Bronze (raw extracts + manifests)
  MMDA AADT PDF ───► Silver (cleaned, typed Parquet + SHA-256 manifest)
  OpenStreetMap ───► Gold (PostgreSQL + PostGIS warehouse)
                                     │
                                     ▼
                              dbt staging views + 4 analytics marts
                                     │
                                     ▼
                     Flask + Chart.js reporting dashboard
                              Dashboard II (static explorer)
  ```

  | | Details |
  |---|---|
  | **Tools** | Python, pandas, pdfplumber, PostgreSQL 16 + PostGIS, dbt Core, Docker, Flask, Chart.js, GitHub Actions |
  | **Data sources** | PSA OpenSTAT Table 17.9 (2018–2024) · MMDA AADT Report (Tables 1–7) · OpenStreetMap (Geofabrik Philippines extract) |
  | **Coverage** | Metro Manila study area |
  | **Warehouse** | `gold.fact_crash_statistics` (7 rows) · `gold.fact_aadt_observations` (79) · `gold.dim_road_segment` (218,966) · `gold.dim_transport_stop` (5,139) |
  | **Transformations** | Bronze manifest ingestion → Silver cleaning + SHA-256 manifest → Gold DDL and loaders → dbt staging views and four analytics marts |
  | **Data quality** | 64 dbt tests (structural + singular reconciliation tests), idempotent reruns, double-count-safe AADT mart, read-only reporting API |
  | **Validated figures** | 88,101 crash incidents in 2024 (+2.5% YoY) · 3,634,233 veh/day citywide AADT in 2023 (+43.4% vs 2013) · 218,966 road segments · 5,139 transport stops |
  | **Output** | Four `analytics.mart_*` tables, a live Flask reporting dashboard, and a standalone static Dashboard II explorer |
  | **Status** | ✅ Completed — layered pipeline, marts, tests, and dashboards |

  **Key features:**

  - **Reproducible layered pipeline:** one runner (`pipeline/run_pipeline.ps1`) or staged Python scripts rebuild Bronze → Silver → Gold → dbt; reruns are idempotent with transactional replace and upserts.
  - **dbt modeling and testing:** staging views feed four marts, with business-rule tests that prevent MMDA detail rows from being double-counted against section and grand totals.
  - **Live reporting dashboard:** Flask exposes five read-only JSON endpoints over the validated marts; `.env` credentials never reach the browser.
  - **Dashboard II explorer:** dual-axis crashes-vs-traffic view, a data-quality gap donut for missing OSM attributes, a crashes-per-kilometer ranking (road-length proxy because crash data has no GPS), and four cross-chart filters in a split-view sidebar / mobile drawer.

  **Data notes:** PSA OpenSTAT returned HTTP 525 during ingestion, so the Bronze layer uses a recorded fallback dataset; MMDA growth is measured only against 2013 (2017 for Table 4); OSM attribute coverage is partial; and crash data carries no location geometry, so per-kilometer rankings are approximations.

  **What I learned:** Designing an end-to-end warehouse workflow from raw government PDFs, APIs, and geospatial extracts; writing dbt tests that encode real business rules; handling data limitations honestly; and presenting the same validated data through both a live API-backed dashboard and a zero-server static explorer.

  **Next:** Add scheduled orchestration and refresh for the marts, and extend the explorer as live warehouse exports become available.

  <p>
    <a href="https://github.com/Jakii21/Philippine-Road-Safety-Urban-Mobility-Data-Platform"><img src="https://img.shields.io/badge/View%20project-181717?style=for-the-badge&logo=github" alt="View project repository" /></a>
    <a href="https://github.com/Jakii21/Philippine-Road-Safety-Urban-Mobility-Data-Platform/blob/main/docs/DASHBOARD_DOCUMENTATION.md"><img src="https://img.shields.io/badge/Dashboard%20docs-0F766E?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Read dashboard documentation" /></a>
  </p>
</details>

<!-- PROJECT 3 (placeholder): Data Engineering — optional, overlaps Project 01. -->
<details>
  <summary><strong>⚙️ [Project 03 — Data Pipeline / Engineering Project Name]</strong> · <code>Data Engineering</code></summary>
  <br />

  **The goal:** [What data workflow or engineering problem are you solving?]

  **Pipeline overview:** [Explain where the data comes from, how it is processed, and where it goes.]

  ```text
  [Data Source]  →  [Ingestion]  →  [Transformation]  →  [Database / Storage]
  ```

  | | Details |
  |---|---|
  | **Tools** | [e.g. Python, PostgreSQL, Docker, Bash] |
  | **Input** | [Source and format of the data] |
  | **Transformations** | [Cleaning, validation, deduplication, etc.] |
  | **Output** | [Database, tables, or files produced] |
  | **Key learning** | [What you learned about building reliable workflows] |

  <p><a href="https://github.com/YOUR_GITHUB_USERNAME/PROJECT_03_REPOSITORY"><img src="https://img.shields.io/badge/View%20project-181717?style=for-the-badge&logo=github" alt="View project repository" /></a></p>
</details>

<!-- Add more projects by copying one of the <details> blocks above. -->

---

## 🛠️ Languages & Tools

<p align="center">
  <a href="https://www.gnu.org/software/bash/" target="_blank" rel="noreferrer"><img src="https://www.vectorlogo.zone/logos/gnu_bash/gnu_bash-icon.svg" alt="Bash" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.docker.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original-wordmark.svg" alt="Docker" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://git-scm.com/" target="_blank" rel="noreferrer"><img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" alt="Git" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.java.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/java/java-original.svg" alt="Java" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mysql/mysql-original-wordmark.svg" alt="MySQL" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.postgresql.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" alt="PostgreSQL" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://www.microsoft.com/en-us/microsoft-365/excel" target="_blank" rel="noreferrer"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/excel/excel-original.svg" alt="Excel" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://powerbi.microsoft.com/" target="_blank" rel="noreferrer"><img src="https://upload.wikimedia.org/wikipedia/commons/c/cf/New_Power_BI_Logo.svg" alt="Power BI" width="48" height="48" /></a>&nbsp;&nbsp;
  <a href="https://github.com/features/actions" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/githubactions/githubactions-original.svg" alt="GitHub Actions CI/CD" width="48" height="48" /></a>
</p>

<p align="center">
  <sub>Bash · Docker · Git · Java · MySQL · PostgreSQL · Python · Excel · Power BI · CI/CD</sub>
</p>

---

## 📈 GitHub at a Glance

<!-- Replace YOUR_GITHUB_USERNAME below. These cards are optional and are loaded from github-readme-stats. -->
<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="Aiki's GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages on Aiki's public repositories" />
</div>

---

## 🌱 Currently Learning

- **Data Analytics:** [Add the topics or techniques you are currently practicing.]
- **SQL & Databases:** [Add the SQL concepts or database skills you are developing.]
- **Data Engineering:** [Add the pipeline, orchestration, or cloud concepts you are exploring.]

## 🤝 Let's Connect

I'm always glad to connect with fellow data professionals, learn from the community, and hear about opportunities to contribute and grow.

- **LinkedIn:** [YOUR_LINKEDIN_URL]
- **Email:** jaabasola08@gmail.com
- **Portfolio / Resume:** [YOUR_PORTFOLIO_OR_RESUME_URL]

<div align="center">
  <br />
  <i>“Stay curious. Keep building. Let the work speak.”</i>
  <br /><br />
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891B2,55:0F766E,100:111827&height=100&section=footer" alt="Decorative footer" width="100%" />
</div>
