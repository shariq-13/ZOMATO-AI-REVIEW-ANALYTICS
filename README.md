# ZOMATO-AI-REVIEW-ANALYTICS
I built LedgerLens to answer that: Python, AWS S3, Airflow, Snowflake, dbt and Power BI, reconciling three independent financial systems end to end.
<h1 align="center">Zomato AI Review Analytics</h1>

<p align="center">
  <b>AI-powered customer sentiment analysis and business intelligence</b><br>
  Python and Google Gemini classify food-delivery reviews by sentiment, topic and key issue.
  Snowflake organizes the results, and Power BI turns them into customer experience reporting.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white" alt="Snowflake">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-E23744?style=for-the-badge" alt="DAX">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/generative%20AI-sentiment%20%2B%20topics-informational?style=flat-square" alt="Generative AI sentiment and topics">
  <img src="https://img.shields.io/badge/reporting-Power%20BI-informational?style=flat-square" alt="Power BI reporting">
  <img src="https://img.shields.io/badge/type-portfolio%20project-blue?style=flat-square" alt="Portfolio project">
</p>

<p align="center">
  <a href="#-business-problem">Problem</a> &middot;
  <a href="#-architecture">Architecture</a> &middot;
  <a href="#-snowflake-data-model">Data model</a> &middot;
  <a href="#-power-bi-dashboard">Dashboard</a> &middot;
  <a href="#-key-dax-measures">DAX</a> &middot;
  <a href="#-setup-and-execution">Run it</a> &middot;
  <a href="#-author">Author</a>
</p>

> **Note:** This is a portfolio project. The dashboard pages below describe the intended reporting design; screenshots of the finished pages are added under `powerbi/screenshots/` as they are completed.

---

## Table of contents

1. [Project overview](#-project-overview)
2. [Business problem](#-business-problem)
3. [Architecture](#-architecture)
4. [Technology stack](#-technology-stack)
5. [Snowflake data model](#-snowflake-data-model)
6. [Power BI dashboard](#-power-bi-dashboard)
7. [Key DAX measures](#-key-dax-measures)
8. [Dashboard design](#-dashboard-design)
9. [Skills demonstrated](#-skills-demonstrated)
10. [Project structure](#-project-structure)
11. [Setup and execution](#-setup-and-execution)
12. [Business value](#-business-value)
13. [Current scope and roadmap](#-current-scope-and-roadmap)
14. [Author](#-author)

---

## 📌 Project overview

Food-delivery platforms receive customer reviews every day, but a star rating alone does not explain *why* customers are happy or unhappy. This project transforms unstructured review text into structured, analysis-ready data.

It combines **Python**, **Google Gemini**, **Snowflake** and **Power BI** to:

- classify each review's sentiment and sentiment score,
- identify the topic and the key issue behind the feedback,
- organize the enriched records and aggregated insights in Snowflake,
- present customer experience reporting through interactive dashboards.

The goal is to show how generative AI and a modern data platform can help a food-delivery business understand customer experience and spot recurring service problems.

---

## 🎯 Business problem

Customer feedback covers many parts of the experience:

- Food quality and freshness
- Packaging quality
- Delivery experience
- Pricing and value
- Overall satisfaction

Reading large volumes of reviews by hand is slow. Businesses need a structured way to see how customers feel, which problems come up repeatedly, and how experience differs across topics and cities.

### Business questions

| # | Question |
|---|---|
| 1 | What proportion of reviews are positive, neutral or negative? |
| 2 | Which topics receive the most customer feedback? |
| 3 | What issues appear in negative reviews? |
| 4 | How does average sentiment vary by city and topic? |
| 5 | What is the average star rating across review groups? |
| 6 | How many customer issues are flagged in the reporting layer? |

---

## 🧱 Architecture

<p align="center">
  <img src="docs/architecture.png" alt="Architecture: customer reviews from Snowflake, Python enrichment, Google Gemini classification, ZOMATO.AI.REVIEW_ENRICHED, ZOMATO.MARTS.MART_REVIEW_INSIGHTS, and Power BI dashboards" width="100%">
  <br>
  <sub><i>Reviews flow from Snowflake through Python and Gemini, back into Snowflake, and on to Power BI.</i></sub>
</p>

```text
Customer review data (Snowflake)
        |
        v
Python review enrichment
        |
        v
Google Gemini  ->  sentiment, score, topic, key issue
        |
        v
Snowflake AI table      ZOMATO.AI.REVIEW_ENRICHED
        |
        v
Snowflake MART table    ZOMATO.MARTS.MART_REVIEW_INSIGHTS
        |
        v
Power BI interactive reporting
```

| Step | What happens |
|---|---|
| **1. Review retrieval** | Python retrieves customer reviews from Snowflake |
| **2. AI enrichment** | Gemini classifies each review: sentiment label, sentiment score, topic, key issue |
| **3. Storage** | Enriched records are saved in a dedicated Snowflake AI schema, with model identifier and enrichment timestamp |
| **4. Analytical reporting** | Aggregated review insights are organized in the Snowflake MART schema |
| **5. Power BI reporting** | Power BI reads the enriched and aggregated tables for customer experience analysis |

---

## 🧰 Technology stack

| Technology | Purpose |
|---|---|
| Python | Review processing and AI enrichment |
| Google Gemini AI | Sentiment and topic classification |
| Snowflake | Cloud data warehouse and analytical storage |
| SQL | Querying and analytical transformations |
| Power BI Desktop | Interactive dashboard development |
| Power Query | Data preparation |
| DAX | KPI calculations and analytical measures |

---

## 🧊 Snowflake data model

The Power BI layer uses two Snowflake tables.

### 1. AI-enriched reviews

**`ZOMATO.AI.REVIEW_ENRICHED`** stores one row per AI-enriched review.

| Column | Description |
|---|---|
| `REVIEW_ID` | Unique review identifier |
| `SENTIMENT_LABEL` | Positive, negative or neutral classification |
| `SENTIMENT_SCORE` | Signed sentiment polarity score |
| `TOPIC` | Identified review topic |
| `KEY_ISSUE` | Extracted customer issue |
| `MODEL` | Gemini model identifier |
| `ENRICHED_AT` | AI enrichment timestamp |

| Sentiment | Example score |
|---|---|
| Positive | 0.9 |
| Neutral | 0 |
| Negative | -0.8 |

> The sentiment score is **signed polarity**, not a confidence percentage.

### 2. Aggregated review insights

**`ZOMATO.MARTS.MART_REVIEW_INSIGHTS`** holds aggregated groups for Power BI.

| Column | Description |
|---|---|
| `CITY` | City associated with the review group |
| `TOPIC` | Review topic |
| `SENTIMENT_LABEL` | Sentiment category |
| `REVIEWS` | Number of reviews in the group |
| `AVG_SENTIMENT_SCORE` | Average sentiment score |
| `AVG_STAR_RATING` | Average star rating |
| `FLAGGED_ISSUES` | Number of flagged issues |

This table supports city comparisons, topic analysis, sentiment reporting and executive KPIs.

### Reporting model consideration

The two tables have **different levels of detail**: `REVIEW_ENRICHED` has individual reviews, while `MART_REVIEW_INSIGHTS` has aggregated groups. They should **not** be joined on `TOPIC` or `SENTIMENT_LABEL`, because those fields do not form a unique relationship between the tables.

---

## 📊 Power BI dashboard

A customer experience intelligence report organized into four pages.

| Page | Focus |
|---|---|
| **1. Executive Overview** | KPIs: Total Reviews, Average Star Rating, Positive Reviews, Positive Review %, Total Flagged Issues. Visuals: sentiment donut, review distribution, city and topic comparisons. Filters: City, Topic, Sentiment |
| **2. Sentiment Intelligence** | Positive, negative and neutral distributions, average sentiment score, sentiment by topic |
| **3. Topic & Issue Analysis** | Review counts by topic, flagged issues, topic-level sentiment, feedback categories |
| **4. AI Enrichment Monitoring** | AI model distribution, enrichment timestamps, sentiment score distribution, enriched review records |

<!-- Add completed dashboard screenshots here, one block per page:
<p align="center">
  <img src="powerbi/screenshots/executive_overview.png" alt="Executive Overview page with KPI cards, sentiment donut chart and city and topic comparisons" width="100%">
  <br><sub><i>Executive Overview: KPIs, sentiment mix, and city and topic comparisons.</i></sub>
</p>

<p align="center">
  <img src="powerbi/screenshots/sentiment_intelligence.png" alt="Sentiment Intelligence page" width="100%">
  <br><sub><i>Sentiment Intelligence: distribution and score analysis.</i></sub>
</p>

<p align="center">
  <img src="powerbi/screenshots/topic_issue_analysis.png" alt="Topic and Issue Analysis page" width="100%">
  <br><sub><i>Topic and Issue Analysis: what customers mention most.</i></sub>
</p>

<p align="center">
  <img src="powerbi/screenshots/ai_enrichment_monitoring.png" alt="AI Enrichment Monitoring page" width="100%">
  <br><sub><i>AI Enrichment Monitoring: model, timestamps and enriched records.</i></sub>
</p>
-->

---

## 📐 Key DAX measures

These measures run on the aggregated `Mart_Review_Insights` table.

**Total Reviews**
```dax
Total Reviews =
SUM ( Mart_Review_Insights[REVIEWS] )
```

**Average Star Rating** (weighted by review count)
```dax
Average Star Rating =
DIVIDE (
    SUMX (
        Mart_Review_Insights,
        Mart_Review_Insights[AVG_STAR_RATING] * Mart_Review_Insights[REVIEWS]
    ),
    [Total Reviews]
)
```

**Average Sentiment Score** (weighted by review count)
```dax
Average Sentiment Score =
DIVIDE (
    SUMX (
        Mart_Review_Insights,
        Mart_Review_Insights[AVG_SENTIMENT_SCORE] * Mart_Review_Insights[REVIEWS]
    ),
    [Total Reviews]
)
```

**Total Flagged Issues**
```dax
Total Flagged Issues =
SUM ( Mart_Review_Insights[FLAGGED_ISSUES] )
```

**Positive, Negative and Neutral Reviews**
```dax
Positive Reviews =
CALCULATE ( [Total Reviews], Mart_Review_Insights[SENTIMENT_LABEL] = "positive" )

Negative Reviews =
CALCULATE ( [Total Reviews], Mart_Review_Insights[SENTIMENT_LABEL] = "negative" )

Neutral Reviews =
CALCULATE ( [Total Reviews], Mart_Review_Insights[SENTIMENT_LABEL] = "neutral" )
```

**Positive Review Percentage**
```dax
Positive Review % =
DIVIDE ( [Positive Reviews], [Total Reviews], 0 )
```

> The weighted averages account for the number of reviews in each group. They assume the MART averages were calculated over the matching review counts.

---

## 🎨 Dashboard design

The report uses a Zomato-inspired theme with clear KPI cards, a consistent visual hierarchy and distinct sentiment colors.

| Element | Color |
|---|---|
| Primary red | `#E23744` |
| Dark charcoal | `#202124` |
| Background | `#F5F5F5` |
| Positive sentiment | `#249B62` |
| Neutral sentiment | `#F5A623` |
| Negative sentiment | `#D93025` |

---

## 🎓 Skills demonstrated

| Area | What this project shows |
|---|---|
| **Generative AI** | Applying Gemini to a real analytical problem: sentiment, topics and key issues from free text |
| **Python and cloud data** | Reading from and writing to Snowflake from a Python enrichment process |
| **Data modeling** | Separate AI and MART schemas, with tables at deliberately different grain |
| **SQL** | Analytical modeling for reporting tables |
| **Power BI and DAX** | Review-weighted measures, KPIs, filters and a four-page report |
| **Business framing** | Reporting built around concrete business questions |

---

## 📁 Project structure

```text
zomato-ai-data-engineering-end-to-end-project/
│
├── ai/
│   └── enrich_reviews.py        Gemini enrichment script
│
├── sql/
│   ├── ai/
│   └── marts/
│
├── powerbi/
│   ├── dashboard/
│   └── screenshots/
│
├── docs/
│   └── architecture.png
│
├── data/
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

*Adjust the illustrative SQL and Power BI folders to match the actual repository contents.*

---

## 🚀 Setup and execution

### Prerequisites

- Python
- Snowflake account with access to the required database schemas
- Google Gemini API key
- Power BI Desktop

### 1. Clone and install

```bash
git clone https://github.com/shariq-13/zomato-ai-data-engineering-end-to-end-project.git
cd zomato-ai-data-engineering-end-to-end-project

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

```text
SNOWFLAKE_ACCOUNT=
SNOWFLAKE_USER=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_DATABASE=ZOMATO
SNOWFLAKE_WAREHOUSE=
SNOWFLAKE_ROLE=
SNOWFLAKE_SCHEMA=

GEMINI_API_KEY=
```

> Use the variable names your Python application expects. **Never commit real credentials or API keys.**

### 3. Run the AI enrichment

```bash
python ai/enrich_reviews.py
```

The script retrieves reviews from Snowflake, enriches them with Gemini and saves the classifications back to Snowflake.

### 4. Connect Power BI to Snowflake

1. In Power BI Desktop, choose **Get Data** and select the **Snowflake** connector.
2. Sign in with your Snowflake account.
3. Select the `ZOMATO` database.
4. Import the AI and MART tables.
5. Apply the Power Query transformations.
6. Create the DAX measures above.
7. Build the report pages.

---

## 💼 Business value

The project shows how AI text classification can support customer feedback analytics:

- Understanding customer sentiment at scale
- Identifying recurring food and delivery complaints
- Monitoring experience by topic and city
- Supporting operational improvement decisions
- Giving management structured feedback reporting

---

## 🔭 Current scope and roadmap

The current reporting tables do not include the original review text or review dates. Connecting the original review source would unlock the items below.

- [ ] Connect the original review source for review text and historical dates
- [ ] Build a detailed customer review explorer
- [ ] Add historical sentiment trend reporting
- [ ] Improve AI retry and rate-limit handling
- [ ] Add automated data-quality validation
- [ ] Monitor AI enrichment failures and processing status
- [ ] Add customer and restaurant dimensions to the reporting

---

## 👤 Author

**Shariq Ahmad**
Aspiring Data Engineer · Data Analyst · Business Intelligence Developer

I build practical data solutions with Python, SQL, cloud data platforms, generative AI and business intelligence.

- GitHub: [github.com/shariq-13](https://github.com/shariq-13)
- LinkedIn: [add your profile URL]

<p align="center">
  <sub>Turning customer feedback into actionable intelligence. ⭐ If this project is useful, consider starring the repo.</sub>
</p>
