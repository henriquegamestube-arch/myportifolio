# Claudio Henrique Cipriano da Silva

**Data Engineer and Analytics Engineer** · Rio de Janeiro, Brazil · Open to remote roles worldwide and relocation with sponsorship

Hi, I am Henrique. I have 5+ years working with data, taking messy, high-volume operational data and turning it into systems people can trust: pipelines that reconcile, models that survive duplicated and late data, and dashboards whose numbers trace back to the source. My main focus is Databricks, Machine Learning, AWS, Business Intelligence, Power BI, Informatica PowerCenter, ETL and advanced SQL. Machine learning for me is applied: models, LLMs and automation inside real data workflows, with quality gates and reconciliation. I work across two hard domains in parallel, insurance data operations and healthcare technology.

- Portfolio (English): https://henriquegamestube-arch.github.io/myportifolio/
- Portfólio (Português): https://henriquegamestube-arch.github.io/myportifolio/?lang=pt
- Email: henrique_dourado@outlook.com.br
- LinkedIn: https://www.linkedin.com/in/claudio-henrique-dev
- Languages: Portuguese (native), English (advanced, C1 conversational), Spanish (B1)

## My tools, with years of production experience

| Technology | Years |
| --- | --- |
| SQL, BigQuery, advanced Python, ETL/ELT, dimensional modeling, Power BI and DAX | 5 |
| Databricks, Apache Spark, PySpark | 4 |
| Qlik Sense | 3 |

Main focus: Databricks, Machine Learning, AWS, Business Intelligence, Power BI, Informatica PowerCenter, ETL and advanced SQL. Other important skills I keep visible and in active use: Spark/PySpark, BigQuery, advanced Python, LLMs, dimensional modeling, Qlik Sense, Delta Lake, Unity Catalog, Azure, n8n, Supabase, and data quality and reconciliation. Everything else in my toolbox: Power Query, Erwin, Git, Airtable, AI-assisted data workflows.

## My main projects

These nine projects show how I think when data arrives duplicated, late, inconsistent, expensive to query or too sensitive to expose. Projects 01 to 06 are advanced builds on synthetic data with measured results and code excerpts. Projects 07 to 09 describe real operations in sanitized form, with no client data. The full implementations stay private, and I am happy to present them during a hiring process.

| Case | Focus | Stack |
| --- | --- | --- |
| [01. Lakehouse Medallion Pipeline](projects/01-lakehouse-databricks/README.md) | Bronze, silver, gold, quarantine with reasons, reconciliation gates | Databricks, Spark, Delta Lake, Python |
| [02. Insurance Operations Analytics](projects/02-powerbi-insurance-analytics/README.md) | Backlog dynamics, aging, SLA, time intelligence | Power BI, DAX, Power Query |
| [03. SQL Optimization and Data Quality Toolkit](projects/03-sql-optimization-quality/README.md) | Deterministic dedupe, cross-source reconciliation, audits | SQL, Python |
| [04. BigQuery ELT with Cost-Aware Modeling](projects/04-bigquery-elt/README.md) | Partitioning, clustering, surrogate keys, daily mart | BigQuery, SQL, Python |
| [05. Qlik Sense Sales and Operations App](projects/05-qlik-sense-bi/README.md) | Governed mapping tables, master calendar, set analysis | Qlik Sense |
| [06. Healthcare BI Case](projects/06-healthcare-bi-case/README.md) | KPI governance, privacy by design, aggregate-only publication | BI modeling, data governance |
| [07. Support Operations Demand Analytics](projects/07-support-operations-analytics/README.md) | Backlog, aging and SLA over high volume queues, daily monitoring | Power BI, SQL, Databricks |
| [08. Healthcare BI and Automation](projects/08-healthcare-bi-automation/README.md) | Governed healthcare KPIs plus workflow automation | Power BI, SQL, n8n, Supabase |
| [09. Data Quality and Reconciliation Framework](projects/09-data-quality-reconciliation/README.md) | Gates, quarantine, cross-source matching before publication | SQL, Python, Unity Catalog |

## The hard parts I like solving

These are the patterns that separate a pipeline that merely runs from a system that stays correct when volume grows, sources change and people start depending on it:

- **Medallion architecture with Delta patterns:** bronze, silver and gold, typed silver, quarantine with machine readable reasons, gold rebuilt from silver so late data never double counts.
- **Deduplication strategies:** last delivery wins on natural keys, ROW_NUMBER with deterministic tie breakers. Same input, same output, every run.
- **Partition and cluster cost design:** physical design follows the BI access pattern, so cost is an architecture decision, not a surprise invoice.
- **DAX filter context discipline:** explicit status sets, iterators over filtered slices, time intelligence on a marked date table, measures defined once in the semantic layer.
- **Set analysis and associative modeling:** one fact, conformed dimensions, governed mapping tables with Unknown fallback, master calendar in script.
- **Quality gates and reconciliation:** blocking versus advisory checks, quarantine over silent drops, cross-source matching with full classification, evidence stored per run.
- **Privacy by design in health data:** aggregate grain first, pseudonymized keys only inside the computation, KPI contracts before anything ships.
- **Data contracts and governance:** one definition of the number, everywhere it appears.

Every project on the site also goes into the hard part: architecture decisions and trade-offs, failure modes, event time versus ingestion time, semi-additive measures, entity matching and survivorship rules, partition granularity, small-cell privacy risk, SLA clock modeling, automation retries and idempotency, contract versioning, lineage, and what changes at 10x scale.

## What I bring that is hard to copy

- **My main focus:** Databricks, Machine Learning, AWS, Business Intelligence, Power BI, Informatica PowerCenter, ETL and advanced SQL, with Spark/PySpark, BigQuery, advanced Python, LLMs, dimensional modeling, Qlik Sense, Delta Lake, Unity Catalog, Azure, n8n, Supabase, and data quality and reconciliation around that core.
- **I live in two hard domains:** insurance and healthcare, both regulated and unforgiving about wrong numbers, in parallel.
- **I own the whole path:** pipeline to dashboard in one pair of hands, fewer handoffs and fewer definitions lost in translation.
- **My numbers arrive with evidence:** quality gates, quarantine with reasons, cross-source matching and a path back to the source.
- **Advanced Python, LLMs and international work:** advanced Python daily, LLMs in data and automation workflows with n8n, Supabase and Airtable, English C1 conversational, Spanish B1, remote worldwide or relocation with sponsorship, Brazilian MEI invoicing when a role needs it.

## My path so far

- **FOURSYS** · Mid-Level Data Analyst · May 2026 to present (Junior Data Analyst, Apr 2024 to Apr 2026). Insurance data operations: Databricks and Spark pipelines, advanced SQL diagnostics, Power BI reporting, integration analysis and demand queue analytics.
- **VITAI** · Mid-Level Data Analyst · June 2024 to present. Health technology BI: governed KPIs, dashboards and automation for care and finance decisions.
- **ECO Sistemas** · BI Analyst · Apr 2023 to Apr 2024 (BI Intern, Oct 2022 to Apr 2023). ETL routines, dimensional models and dashboards that moved reporting from spreadsheets to governed BI.

## Education and research direction

- Estácio · Information Systems · completed March 2026
- UERJ · Production Engineering · 2023 to present, expected 2030
- Research direction: Data Systems and AI in Health. PhD application planned for Fall 2028 in the United States.

## Resumo em português

Oi, eu sou o Henrique, Engenheiro de Dados e Analytics Engineer. Tenho mais de 5 anos trabalhando com dados, pegando dados operacionais bagunçados e de alto volume e transformando em sistemas em que as pessoas podem confiar. Meu foco principal é Databricks, Machine Learning, AWS, Business Intelligence, Power BI, Informatica PowerCenter, ETL e SQL avançado. Também trabalho com Spark/PySpark, BigQuery, Python avançado, LLMs, modelagem dimensional, Qlik Sense, Delta Lake, Unity Catalog, Azure, n8n, Supabase, e qualidade e reconciliação de dados. Atuo em paralelo com operações de dados de seguros e tecnologia em saúde. O portfólio completo, com nove projetos em formato problema, solução e resultado, está em https://henriquegamestube-arch.github.io/myportifolio/?lang=pt. As implementações completas ficam privadas e posso apresentá-las durante processos seletivos.
