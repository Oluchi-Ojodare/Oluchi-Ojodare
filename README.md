<h1 align="center">Oluchi Grace Ojodare</h1>
<p align="center"><b>Business Analyst · Information Systems Researcher</b><br>
8+ years of experience · MS in Business Analytics, University of Arizona (May 2027)</p>

---

## About

I help organizations make decisions they can defend. For more than eight years I have worked with retail, healthcare and finance clients to turn messy operational data into reports, dashboards and models that managers act on. I am now pairing that practice with research training in business analytics and information systems.

My work keeps returning to one question: **when can a data-driven system be trusted?** That covers how a database is designed so bad data cannot get in, whether a model's explanations stay stable when the data changes, and how far a prediction should be believed. The projects below are where I have been working on it.

---

## Core skills

| | |
|---|---|
| **Analytics and modelling** | Multiple regression and assumption diagnostics · classification (logistic regression, decision trees, random forests, gradient boosting) · survival analysis · variable selection (stepwise BIC, best subsets, LASSO) · model explainability (SHAP, permutation importance) |
| **Data and databases** | SQL · PL/SQL · Oracle APEX · ER modelling and normalization · triggers, procedures and constraints · data cleaning and migration planning |
| **Tools** | R · Python · Streamlit · Power BI · Tableau · Excel · Google Workspace |
| **Business practice** | Requirements analysis · KPI and dashboard design · stakeholder reporting · cost and rollout planning · project management (MSI certified) |

---

## Research

### The Evolution of Tiered Governance in an Enterprise Platform Marketplace: Evidence from Epic Showroom
*Working paper, research in progress*

---

### Do Good Predictions Come with Stable Explanations?
*Python · survival analysis · scikit-survival*

<a href="https://github.com/Oluchi-Ojodare/survival-analysis-explainability"><img src="https://raw.githubusercontent.com/Oluchi-Ojodare/survival-analysis-explainability/main/images/02_feature_importance_stability.png" alt="Feature-importance ranking stability across training sample sizes and survival models" width="100%"></a>

**Research question:** A model can predict well and still tell a different story about which factors matter each time it is retrained. How does training sample size affect predictive performance and the stability of feature-importance rankings, and do overlapping training samples make explanations look more stable than they are?

**What I did:** Compared Cox proportional hazards, Random Survival Forest and Gradient-Boosted Survival models on the GBSG2 breast cancer dataset (686 patients, 299 events). Evaluated with Harrell's and Uno's C-index, time-dependent AUC and the integrated Brier score with bootstrap intervals. Measured explanation stability with Spearman correlation, weighted Kendall's tau and a tie-aware top-3 Jaccard index across 25 paired samples at four sample sizes.

**What I found:** The models predicted about equally well (C-index 0.689 to 0.707, with intervals that do not separate them), but explanation agreement varied with model and sample size. Overlapping samples made rankings look more stable: at 200 patients, Cox agreement was 0.78 with overlapping samples against 0.64 with disjoint ones. The write-up states its limits, including a single dataset and non-independent repeated samples.

**Skills shown:** experimental design, survival modelling, resampling, explainability, honest reporting of limitations.

[Repository and notebook](https://github.com/Oluchi-Ojodare/survival-analysis-explainability)

---

### What Explains Perceived Governance?
*BNAN 565 · R · team of three*

<a href="https://github.com/Oluchi-Ojodare/governance-regression"><img src="assets/governance_model.png" alt="Bar chart of t-statistics for the final regression model of perceived governance" width="100%"></a>
<sub>Chart drawn from the final model's printed output (<code>governance_output.txt</code>) in the repository.</sub>

**Business question:** Which country characteristics explain differences in perceived governance (Corruption Perceptions Index 2025) across 182 countries, and which countries do not fit the pattern?

**What I did:** Built an explanatory multiple regression and tested it properly: Box-Tidwell linearity checks, generalized VIFs for multicollinearity, Koenker Breusch-Pagan for constant variance, and studentized residuals for outliers. Compared three variable-selection methods (stepwise BIC, best subsets, LASSO) before settling on the final model.

**What I found:** Log GDP per capita, price level, civic engagement and region explain about 74% of the variation (R² = 0.740). Wealth carries the strongest evidence (t = 9.0). Libya scores 13 against a predicted 41.2, which marks it as a country whose governance is far worse than its economy would suggest.

**Skills shown:** statistical modelling, diagnostics, model selection, interpretation for non-specialists, reproducible R.

[Repository, script and full output](https://github.com/Oluchi-Ojodare/governance-regression)

---

## Applied analytics

### Prioritising High Risk Credit Accounts
*Fall 2026 competition · Python · MSBA team entry · second place*

<a href="https://github.com/Oluchi-Ojodare/amex-credit-risk-2026"><img src="https://raw.githubusercontent.com/Oluchi-Ojodare/amex-credit-risk-2026/main/figures/04_policy_tiers.png" alt="Rate of later serious delinquency across four account-management tiers" width="100%"></a>

**Business question:** A card issuer labels 15.1% of its portfolio High Risk but has no systematic way to turn that label into account-management decisions. Which accounts deserve attention first, and what should be done for each?

**What I did:** Audited and joined three files covering 36,457 clients and 777,715 monthly credit records, then rebuilt the issuer's High Risk labels with 100% agreement so the analysis rested on the outcome it actually assigned. Built behavioural features from months 1 to 6 against outcomes from month 7 onward to prevent leakage, and compared application fields, payment behaviour and both together. Screened the proposed rule with seven fair-lending and ability-to-pay tests, and scored four policy options against six weighted criteria.

**What I found:** The High Risk label hides two populations: 3,347 of 5,516 labelled clients have never used the card, and only 302 ever reached 90 days past due, so they need different responses. Application fields carry almost no signal (all 22 score below 0.02 Information Value), while early payment behaviour does (AUC 0.691 application only, 0.766 behaviour only, 0.826 combined). Accounts with one early slip that is getting worse later defaulted at 7.51%, against 0.62% for accounts with no slips. Reviewing 4.6% of the portfolio flags 47.7% of future serious delinquencies, an in-sample figure that the write-up labels as such.

**Skills shown:** data integrity audit, leakage-safe feature engineering, Information Value and classification, fair-lending screening, decision analysis, recommendations for a business audience.

Independent student competition project, not affiliated with American Express. The client data is not included.

[Repository, analysis code and full findings](https://github.com/Oluchi-Ojodare/amex-credit-risk-2026)

---

### Volunteer and Disaster Response Database
*MIS 531 · Oracle APEX, PL/SQL · team of three*

<a href="https://github.com/Oluchi-Ojodare/arc-aznm-volunteer-disaster-db"><img src="https://raw.githubusercontent.com/Oluchi-Ojodare/arc-aznm-volunteer-disaster-db/main/docs/images/er_diagram.jpg" alt="Entity-relationship diagram for the volunteer and disaster response database" width="100%"></a>

**Business problem:** A regional disaster-response operation tracks volunteers, shelters, assistance cases and deliveries across many incidents. Scattered spreadsheets cannot answer which volunteers worked which operation, or whether a delivery was booked against the right incident.

**What I built:** A normalized design of 28 entity classes and 30 tables, with requirements traced to 28 information needs, a full data dictionary, 13 business reports, five data-entry screens and a report of more than 100 pages. Business rules that foreign keys cannot express are enforced in PL/SQL: a delivery must belong to the same incident as its operation and shelter, and a volunteer cannot hold overlapping assignments. I tested each trigger against valid and invalid records and kept the test output in the report.

**Skills shown:** requirements analysis, conceptual and logical design, integrity constraints, PL/SQL, report design, rollout and cost planning.

It is a course project with fictional data and is not affiliated with the American Red Cross.

[Repository, report and live report pages](https://github.com/Oluchi-Ojodare/arc-aznm-volunteer-disaster-db)

---

### Predicting First-Time NBA All-Stars
*MIS 545 · Python, SHAP, Streamlit · team project*

<a href="https://github.com/Oluchi-Ojodare/nba-allstar"><img src="assets/nba_app.png" alt="Streamlit app ranking emerging NBA players by predicted All-Star potential" width="100%"></a>

**Business question:** Which mid-salary players who have never been All-Stars are most likely to earn a first selection in the next two seasons? Teams and analysts could use the answer to spot undervalued talent.

**What I did:** Merged six source files from two public datasets into one table of player-seasons from 2000 to 2024 (97.7% matched to salary). Compared logistic regression, random forest and gradient boosting with a chronological split and gap seasons to avoid leakage, then ran a walk-forward backtest over 2006 to 2024.

**What I found:** On the 2021 to 2024 test seasons, ROC-AUC was 0.97 to 0.98, and about 4 of each season's top 10 ranked players became first-time All-Stars against a 2.4% base rate. Free-throw attempts, minutes, age and points were the strongest predictors. I delivered the model as an interactive app with season, model and salary filters.

**Skills shown:** feature engineering, leakage control, imbalanced classification, backtesting, SHAP, app delivery.

[Live app](https://nba-allstar.streamlit.app/) · [Repository, notebook and results](https://github.com/Oluchi-Ojodare/nba-allstar)

---

### Titanic Survival Predictor
*Python, scikit-learn, Streamlit*

<a href="https://github.com/Oluchi-Ojodare/Titanic_explainability_app"><img src="assets/titanic_app.png" alt="Streamlit app comparing survival predictions from three models for one passenger" width="70%"></a>

**What it does:** Lets a user enter a passenger's details and compare the survival probability from a decision tree, a random forest and a logistic regression side by side. The same passenger can get quite different probabilities from different models, which is the point of showing them together.

**Skills shown:** model packaging, interface design for non-technical users, communicating model uncertainty.

[Live app](https://titanic-survival-explainability.streamlit.app/) · [Repository](https://github.com/Oluchi-Ojodare/Titanic_explainability_app)

---

## Earlier analytics work

| Project | What it shows |
|---|---|
| [Coffee Sales Dashboard](https://github.com/Oluchi-Ojodare/Coffee-Sales-Dashboard) | Four years of monthly sales for a national cafe chain in an interactive Power BI dashboard. It showed fall as the weakest season across countries and customer segments. |
| [Movie Rental Store Analysis](https://github.com/Oluchi-Ojodare/Movie-Rental-Store-Analysis) | SQL analysis of a rental database with a Power BI report on business performance. |
| [Global Heights Analysis](https://github.com/Oluchi-Ojodare/Global-heights-analysis) | Worldwide height trends by sex, age group and year, with uncertainty intervals. |

---

## Experience

**Founder and Lead Analyst** · Bloom'n Insights Hub · Remote · Dec 2023 to Oct 2025
- Advised 32 small and medium-sized enterprises in manufacturing, healthcare, education and trade on inventory management, financial planning and customer retention.
- Analyzed sales and customer records for retail, healthcare and finance clients in Excel, SQL, Python and Power BI and reported recommendations to owners.
- Segmented customers by recency, frequency and monetary value to support the design of targeted promotions.
- Designed a data-capture sheet for Social and Labour Plan compliance reporting to standardize entries and reduce errors.

**Freelance Data Analyst** · Remote · 2019 to Oct 2025
- Delivered data projects for clients in retail, healthcare and finance, from scoping requirements to final reports.
- Combined three years of sales from more than 100 bike stores with customer demographics, which supported a product-mix and marketing change that lifted sales 8% year over year.
- Built Power BI dashboards and recurring reports in Excel, SQL and Google tools for day-to-day operational management.

**Senior Business and Customer Communication Executive** · iSON Xperiences · Mar 2020 to Nov 2023
- Resolved at least 300 client queries a week within 24 hours, rebuilt strained client relationships by finding the causes of fall-outs, and exceeded department KPIs by 20% in the last five months.

**Graduate Assistant** · University of Ilorin · Nov 2018 to Oct 2019
- Reviewed student performance data and advised students on coursework and research papers.

## Education

**MS, Business Analytics** · University of Arizona · expected May 2027

Coursework includes database design (MIS 531), data mining and machine learning (MIS 545) and regression (BNAN 565).

**BSc, Economics and Development Studies** · Federal University Otuoke · 2014 to 2018

First class (4.6 / 5.0 CGPA). Statistics, econometrics and research methods.

## Selected programs

- **Sports and Entertainment Analytics (SEA) Scholars Program**, HSLopez School of Business Analytics, University of Arizona · Fall 2026 to present: inaugural cohort, one of 15 students selected competitively.
- **HealthTech Catalysts: Student Innovators in AI and Data Science**, Center for Management Innovations in Healthcare, University of Arizona · Spring 2027: selected participant.

## Community

- **SDGs Advocacy Leader**, UNICEF and Project Everyone · Nov 2020 to Dec 2021: facilitated discussion groups and reported quantitative and qualitative impact.
- **Kwara State Advocacy Leader**, Connected Development (CODE) · Jun 2021 to Dec 2021: led advocacy visits to ministries and agencies in Kwara State on budget transparency and FOI adoption.

<details>
<summary>Certifications</summary>

- Ibadan Data Analytics Bootcamp (September to December 2023)
- Data Analytics Professional Certificate, Google (April 2022)
- Foundations: Data, Data Everywhere, Google/Coursera (November 2021)
- Ask Questions to Make Data-Driven Decisions, Google/Coursera (November 2021)
- Tableau Essential Training, LinkedIn Learning (February 2021)
- Learning Data Visualization, LinkedIn Learning (February 2021)
- Data Fluency: Exploring and Describing Data, LinkedIn Learning (January 2021)
- Learning Data Analytics, LinkedIn Learning (January 2021)
- Essentials of Youth Work, European Commission and Council of Europe partnership (October 2020)
- Project Management Essentials Certified, Management and Strategy Institute (January 2020)
- Microsoft Office 365, African Development Bank Coding for Employment (December 2019)
- Fundamentals of Digital Marketing, Google Digital Skills for Africa (November 2019)

</details>

---

## Get in touch

[LinkedIn](https://www.linkedin.com/in/oluchiojodare)
