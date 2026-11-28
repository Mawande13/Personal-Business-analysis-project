FreshCart Portfolio: Business Analysis, SQL and Data Warehousing

A three-part portfolio project that applies business analysis and data skills to one connected, fictional case study. The goal is to turn the theory from my degree into practical, end-to-end analyst skills: understand a business problem, build the data to measure it, then build the reporting to monitor it.

Disclaimer: FreshCart is a fictional online grocery retailer created for portfolio purposes. All names, quotes and figures are invented and illustrative. This project is not affiliated with any real company.

The Case

FreshCart is a Durban-based online grocery retailer handling about 12,000 orders a month. Its growth has outpaced its fulfilment process:

18% of orders arrive outside the promised delivery slot
6% contain missing, wrong or damaged items
Failed orders cost an estimated R3.3m a year
Complaints have risen from 900 to 2,100 a month and the app rating has fallen from 4.4 to 3.1
About 38% of customers who have a bad delivery do not order again within 90 days

As the Business Analyst, my job is to find out why, recommend a solution, and build the data foundation to track whether it works.

How the Three Projects Connect
identifies what needsmeasuring
operational data needs areporting layer
Project 1: Business Analysis
Project 2: SQL Analysis
Project 3: Data Warehouseand BI

Business problem identified, then the data to measure it, then the reporting to monitor it.

#	Project	Focus	Status
1	Business Analysis	Stakeholders, root cause, process mapping, gap analysis, requirements, business case	In progress
2	SQL Analysis	Relational database design (3NF), ERD, SQL queries answering business questions	In progress
3	Data Warehouse and BI	Star schema, ETL pipeline, dashboard	Planned
Project 1: Business Analysis

Process improvement and requirements for FreshCart's order fulfilment.

Methodologies: problem statement and SMART objectives, scope definition, stakeholder analysis (Power/Interest grid, RACI), SWOT, root cause analysis (fishbone, 5 Whys), As-Is and To-Be process modelling, gap analysis, user stories with MoSCoW prioritisation, requirements traceability matrix, cost-benefit analysis.

Step	Deliverable	Status
Case study	FreshCart company, problem and stakeholder context	Done
1	Problem statement, scope and SMART objectives	Done
2	Stakeholder analysis (Power/Interest grid, RACI)	Done
3	Situation analysis (SWOT)	Planned
4	Root cause analysis (fishbone, 5 Whys)	Planned
5 to 7	As-Is process, To-Be process and gap analysis	Draft done
8	Requirements (user stories, MoSCoW, RTM)	Planned
9	Cost-benefit analysis	Planned
10	Recommendation and roadmap	Planned
Project 2: SQL-Driven Business Analysis

A MySQL database for FreshCart's operational data, used to answer the questions Project 1 raised.

Methodologies: KPI tree, conceptual and logical data modelling, entity-relationship diagram, normalisation to 3NF.

SQL skills demonstrated (planned): joins, CTEs, subqueries, window functions (NTILE, RANK), views, indexes, and aggregate analysis.

Business questions the database will answer

Monthly late-delivery and error rate trend
Highest-revenue customers and their failure exposure
RFM customer segmentation
90-day repeat purchase rate by delivery outcome
Error rate by product category
On-time rate by region
On-time rate by driver
Order value versus delivery success
Top 10% of customers by revenue
Monthly cost of failed orders
Step	Deliverable	Status
1	Business questions (KPI tree)	Done
2	Conceptual data model	Done
3	ERD and schema (3NF)	Next
4	Data dictionary	Planned
5	Synthetic data generation	Planned
6	SQL analysis queries	Planned
7	Insights and recommendations	Planned
Project 3: Data Warehouse and BI

A dimensional model and reporting layer built from the Project 2 data.

Planned methodologies: Kimball dimensional modelling (business process, grain, dimensions, facts), star schema, slowly changing dimensions (SCD Type 2), ETL design with data quality checks, and a dashboard on top.

Repository Structure
freshcart-business-analysis-portfolio/
├── README.md
├── 01-business-analysis/
│   ├── case-study.md
│   ├── step1-problem-scope-objectives.md
│   ├── process-and-gap-analysis.md
│   ├── FreshCart-Process-Gap-Analysis.docx
│   └── diagrams/
├── 02-sql-analysis/
│   ├── business-questions.md
│   ├── erd-and-schema.md
│   ├── schema.sql
│   ├── seed-data.sql
│   ├── queries.sql
│   ├── insights-report.md
│   └── diagrams/
└── 03-data-warehouse/
Tools
Area	Tools
Diagrams	Draw.io, Mermaid
Documentation	Markdown, Word
Database	MySQL
Analysis and BI	SQL, Excel, Power BI (planned)
Version control	Git and GitHub
A Note on the Numbers

Where a figure comes from the case study, it is treated as evidence. Where a target or estimate is my own (for example a planned 50% reduction in late deliveries), it is labelled as a planning assumption to be validated, for instance through a pilot in one delivery zone.

About Me

[Your name] [Your degree and institution] [LinkedIn link] | [Email]

Feedback is welcome, especially from people working in business analysis, data analysis or procurement.
