<p align="center">
  <img src="assets/banner.png" alt="Sulaiman Ahmed, Lead Data Engineer at HOPS. Data product engineering with Microsoft Fabric, Power BI, TypeScript and AI agents. 5x Microsoft Certified." width="100%" />
</p>

# Sulaiman Ahmed

**Lead Data Engineer @ HOPS | Data Product Engineering | 5x Microsoft Certified**

I build data products: the pipelines, the models, the reports people open every morning, and the AI that answers questions inside each customer's own data.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/sulaimanahmed)
[![Website](https://img.shields.io/badge/sulaimanahmed.dev-000000?style=flat&logo=About.me&logoColor=white)](https://sulaimanahmed.dev)
[![Blog](https://img.shields.io/badge/Blog-FF5722?style=flat&logo=rss&logoColor=white)](https://sulaimanahmed.dev/blog)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/@sulaimanahmed013)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sulaimanahmed013@gmail.com)

---

## About

I started as a statistician, became a data engineer and a Power BI developer, and spent five years building pipelines, warehouses and dashboards for clients in the US, Europe and the Middle East.

At **HOPS**, a UK hospitality operations platform, the job grew past the warehouse. I now own a reporting product end to end: the data arriving from the operational database, the gold star schema, the semantic models, the embedded Power BI and web reports customers open every day, the email schedules that deliver them, and an AI analyst that answers questions in plain language. Every layer has to agree on one rule: each customer sees only their own company, sites and departments.

That is the work I care about now: **data as a product**, with users, releases, tests, security and a production on-call reality, rather than data as a project that ends at a dashboard.

**Dhaka, Bangladesh** | Remote | Open to relocating to **Malaysia, UAE and Qatar**

---

## What I build at HOPS

| Layer | What it does |
|-------|--------------|
| **Near-real-time data** | The operational database is mirrored into Microsoft Fabric (OneLake). A small engine of DuckDB on Python notebooks rebuilds the gold star schema every 10 minutes, and Direct Lake semantic models read it without an import copy. |
| **Embedded Power BI** | 60+ reports embedded in the HOPS app (app owns data), secured by one dynamic row-level security role driven by a per-person scope of company, sites and departments. |
| **Web reporting** | A TypeScript reporting layer that reads the gold tables directly through a shared semantic layer, so reports open fast, work on a phone, print cleanly and can be scheduled by email. |
| **AI analyst** | Plain-language questions become DAX or SQL that is validated and scoped to the customer on the server before it runs, benchmarked against hand-checked answers and watched by a daily isolation check. |
| **The product around it** | A signed launch handoff from the host app, server-side sessions, an admin console with usage analytics, report publishing to sites and people, guided report tours, and CI that tests the isolation rules. |

---

## Open source

| Project | What it is | Stars |
|---------|------------|-------|
| [**powerbi-mcp**](https://github.com/sulaiman013/powerbi-mcp) | MCP server for natural-language interaction with Power BI semantic models, Desktop and Service, via XMLA. | ![Stars](https://img.shields.io/github/stars/sulaiman013/powerbi-mcp?style=flat&color=yellow) |
| [**fabric-x-duckdb**](https://github.com/sulaiman013/fabric-x-duckdb) | 49 million transactions from an on-premises PostgreSQL to a Direct Lake report: open mirroring, DuckDB on one node, V-Order, and a measured cost per rebuild. | ![Stars](https://img.shields.io/github/stars/sulaiman013/fabric-x-duckdb?style=flat&color=yellow) |
| [**dax-with-js**](https://github.com/sulaiman013/dax-with-js) | Power BI report pages rendered in JavaScript from a CDN and driven by a single DAX measure through the HTML Content visual. | ![Stars](https://img.shields.io/github/stars/sulaiman013/dax-with-js?style=flat&color=yellow) |
| [**PowerBIStaticRLSMagic**](https://github.com/sulaiman013/PowerBIStaticRLSMagic) | App-owns-data Power BI embedding with static RLS: one embedded report, each viewer sees only their own slice, no per-user Power BI licences. | ![Stars](https://img.shields.io/github/stars/sulaiman013/PowerBIStaticRLSMagic?style=flat&color=yellow) |
| [**CodeFirstPowerBI**](https://github.com/sulaiman013/CodeFirstPowerBI) | Code-first Power BI report design: from an Excalidraw sketch to a production report, with a coding agent authoring the canvas, visuals and model. | ![Stars](https://img.shields.io/github/stars/sulaiman013/CodeFirstPowerBI?style=flat&color=yellow) |
| [**Superstore_FabricApp**](https://github.com/sulaiman013/Superstore_FabricApp) | Two-app Microsoft Fabric translytical demo: a self-checkout that *writes* sales, and a Direct Lake dashboard that *reads* them back near real time. | ![Stars](https://img.shields.io/github/stars/sulaiman013/Superstore_FabricApp?style=flat&color=yellow) |

<p align="center">
  <a href="https://github.com/sulaiman013?tab=repositories&sort=pushed">
    <img src="https://img.shields.io/badge/Browse_all_public_repositories-%E2%86%92-0078D4?style=for-the-badge&logo=github&logoColor=white" alt="Browse all public repositories" />
  </a>
</p>

---

## Writing

Long-form field notes on Power BI, Microsoft Fabric and the modern data stack at [sulaimanahmed.dev/blog](https://sulaimanahmed.dev/blog). A few recent ones:

- [Fifty Million Dirty Rows on Fabric](https://sulaimanahmed.dev/blog/duckdb-fabric-python-notebook), a three-part build: open mirroring, DuckDB on one node, Direct Lake and an acceptance pass
- [The Problems and Solutions of a Custom Power BI AI Assistant](https://sulaimanahmed.dev/blog/custom-powerbi-ai-assistant-problems-and-solutions): why it is a routing problem, and the path from 49 to 92 percent accuracy
- [Power BI Reporting with DAX and JavaScript](https://sulaimanahmed.dev/blog/power-bi-reporting-with-dax-and-javascript)
- [One Report, Three Private Views](https://sulaimanahmed.dev/blog/embed-power-bi-app-owns-data-static-rls): embedding Power BI for customers outside your Azure AD

---

## Tech Stack

**Data platform**
```
Microsoft Fabric (OneLake, open mirroring, Lakehouse, Direct Lake) • Databricks • dbt • DuckDB • Delta Lake • PySpark • Snowflake
```

**Semantic models & BI**
```
Power BI (DAX, TMDL, PBIR, XMLA, Embedded, row-level security) • Deneb / Vega-Lite • Tableau
```

**Product engineering**
```
TypeScript • Bun • Hono • React • PostgreSQL (Drizzle) • Docker • GitHub Actions
```

**AI**
```
LLM agents • Text to DAX and SQL • MCP servers • Evaluation benches against ground truth
```

**Languages & ops**
```
Python • SQL / T-SQL • DAX • R • Microsoft Azure • Azure Data Factory • Azure DevOps • Fabric CLI • Git
```

---

## Certifications

<img src="https://img.shields.io/badge/Microsoft_Certified-5x-0078D4?style=for-the-badge&logo=microsoft&logoColor=white"/>

| Certification | Focus |
|--------------|-------|
| Power BI Data Analyst Associate (PL-300) | Dashboard development, DAX, data modeling |
| Fabric Analytics Engineer Associate (DP-600) | End-to-end analytics in Microsoft Fabric |
| Fabric Data Engineer Associate (DP-700) | Data pipelines, lakehouses, warehouses |
| Azure Data Engineer Associate (DP-203) | Azure data services, ETL, data storage |
| SQL AI Developer Associate (DP-800) | Vector search, embeddings and RAG-enabled database solutions |

---

## Experience

| Role | Company | Period |
|------|---------|--------|
| Lead Data Engineer | HOPS, Hospitality Operations (UK) | May 2026 to present |
| Analytics Engineer | Data Crafters | Nov 2024 to May 2026 |
| Data Engineer | Insightin Technology Ltd. | Jan 2024 to Oct 2024 |
| Data Engineer | SJ Analytics | Nov 2020 to Dec 2023 |

---

## Education

**BSc. in Statistics**, Shahjalal University of Science and Technology, Sylhet
CGPA: 3.55 | 2017 to 2021

**Research:** 70+ citations on COVID-19 research publications

---

## GitHub Stats

<div align="center">

  <a href="https://github.com/brunobritodev/awesome-github-stats">
    <img src="https://awesome-github-stats.azurewebsites.net/user-stats/sulaiman013?cardType=level-alternate&theme=tokyonight" alt="sulaiman013's Level" />
  </a>

  <br />
  <br />

  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=Power%20BI&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Microsoft_Fabric-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Fabric" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL" />

</div>

---

## Let's Connect

I like problems where data engineering, BI and product engineering meet: multi-tenant reporting, embedded analytics, and AI that has to be right and has to stay inside its customer's data.

Open to conversations about data product and analytics engineering roles, and to collaboration on open-source Power BI and Fabric tooling.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sulaimanahmed)
