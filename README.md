# Revenue and Operations Intelligence Platform

An end-to-end analytics and machine learning project for the Brazilian Olist e-commerce marketplace. Built from **99,441 orders**, the repository combines Databricks Medallion Architecture, a dimensional Power BI model, an executive report, and delivery-risk prediction.

The project covers the complete analytics workflow:

1. Profile and ingest nine source datasets.
2. Clean, conform, and model data through Bronze, Silver, and Gold layers.
3. Build an interactive Power BI dashboard and executive report.
4. Engineer delivery-risk features and evaluate machine learning models.

---

## Repository Structure

```text
revenue_operations/
├── dashboard/
│   ├── revenue_operaions.pbix            # Power BI report
│   ├── revenue_operaions.pbit            # Power BI template
│   ├── revenue_operaions_dashboard.pdf   # Dashboard export
│   ├── Model Selection Dashboard.lvdash.json
│   └── Model Selection Dashboard.pdf
├── docs/
│   ├── 01_data_discovery.md              # Source profiling and schema audit
│   ├── er.sql                            # Relational schema
│   ├── ERDaigram.webp                    # Entity-relationship diagram
│   ├── model_eval_and_model_selection.md
│   └── Orders dataset.txt
├── notebooks/
│   ├── 01_*                              # Bronze ingestion and source profiling
│   ├── 02_*                              # Silver cleaning and conformance
│   ├── 03_*                              # Gold fact and dimension modeling
│   ├── 04_*                              # Feature engineering
│   ├── 05_*                              # Data splits and model training
│   └── 06_*                              # Model evaluation and selection
├── artifacts/
│   └── encoding_mappings.json            # Saved feature encodings
└── Revenue_Operations_Business_Insights_Report.pdf
```

> Dataset folders are excluded from source control through `.gitignore`. Place the Olist CSV files in the data location configured in the Databricks notebooks before running the pipeline.

---

## Data Architecture

The pipeline uses PySpark and Delta Lake to transform raw e-commerce records into analytics-ready tables.

```text
Raw CSV data
      |
      v
Bronze  -->  Raw ingestion, file metadata, and row-level audit fields
      |
      v
Silver  -->  Schema standardization, deduplication, and category translation
      |
      v
Gold    -->  Fact and dimension tables for reporting and machine learning
      |
      v
Power BI / ML  -->  DAX measures, dashboards, feature engineering, and prediction
```

### Bronze: Ingestion and Profiling

- Ingests nine Olist CSV datasets covering customers, orders, order items, payments, reviews, products, sellers, geolocation, and product-category translations.
- Records ingestion timestamps and source-file metadata.
- Profiles row counts, column counts, null values, and duplicate records.

### Silver: Cleansing and Conformance

- Standardizes column names and data types.
- Converts purchase, delivery, shipping, and review timestamps.
- Deduplicates geolocation records and standardizes related location fields.
- Joins Portuguese product-category names to English translations.
- Preserves source distributions while handling incomplete review text.

### Gold: Dimensional Modeling

| Table | Grain | Purpose |
| :--- | :--- | :--- |
| `fact_orders` | 99,441 orders | Purchase and delivery dates, payment totals, review scores, delivery days, and SLA status |
| `fact_order_items` | 102,425 order items | Product, seller, price, and freight details |
| `dim_customers` | 96,096 unique customers | Purchase history, lifetime spend, order frequency, and repeat-buyer classification |
| `geolocation` | Postal-code prefix | State and city reference data for geographic analysis |

---

## Key Metrics and Findings

| Category | Metric | Value | Analytical Context |
| :--- | :--- | :--- | :--- |
| Revenue | Gross Payment Revenue | **$16,008,872.12** | Customer payments across the modeled orders |
| | Net Product Sales | **$13,591,643.70** | Merchandise value excluding freight |
| | Freight Revenue | **$2,251,909.54** | Shipping charges |
| | Average Order Value | **$160.99** | Revenue per modeled completed order |
| Customers | Unique Customer Base | **96,096** | Distinct customer entities |
| | Repeat Customer Rate | **3.12%** | 2,997 customers placed at least two orders |
| | Average Orders per Customer | **1.03** | Low repeat-purchase velocity |
| | Average Customer LTV | **$166.59** | Gross revenue divided by unique customers |
| Operations | On-Time Delivery Rate | **89.15%** | 88,649 shipments delivered by or before the estimate |
| | Late Delivery Rate | **7.17%** | Orders delivered after the estimated date |
| | Average Delivery Time | **12.50 days** | Purchase-to-receipt duration |
| Customer Satisfaction | Overall CSAT | **4.09 / 5.00** | Average review score |
| | On-Time CSAT | **4.29 / 5.00** | Satisfaction baseline for on-time orders |
| | Late-Order CSAT | **2.57 / 5.00** | A 1.72-point difference associated with delivery delays |

### Business Implications

- Region and seller performance vary significantly; delivery risk is not evenly distributed.
- Rio de Janeiro and Bahia have notably higher late-delivery rates than Sao Paulo.
- Lower satisfaction for late orders shows a direct operational impact on customer experience.
- The low repeat-customer rate indicates an opportunity for CRM re-engagement and loyalty programs.

---

## Power BI Dashboard

The Power BI report ([`revenue_operaions.pbix`](dashboard/revenue_operaions.pbix)) contains four analysis pages:

1. **Executive Revenue and Operations Overview** - Revenue, order volume, repeat customer rate, on-time delivery, monthly trends, and leading product categories.
2. **Revenue Analysis** - Category sales, seller contribution, purchasing patterns by weekday, and state-level revenue concentration.
3. **Customer Analysis** - Acquisition cohorts, purchase-frequency distribution, geographic density, and lifetime spend.
4. **Operations and Delivery Analysis** - Delivery duration, state-level late rates, seller SLA performance, and the relationship between transit time and review score.

A PDF export is available at [`dashboard/revenue_operaions_dashboard.pdf`](dashboard/revenue_operaions_dashboard.pdf).

---

## Delivery-Risk Machine Learning

The ML workflow predicts whether an order is likely to be delivered late at or near order approval.

- Feature engineering, data splitting, model training, and evaluation are organized in the `04_*`, `05_*`, and `06_*` notebooks.
- Candidate models include Logistic Regression, Random Forest, LightGBM, CatBoost, XGBoost, and an ensemble.
- Experiments are tracked with MLflow; model artifacts and delivery-risk metadata are excluded from source control.
- The champion is an ensemble of Logistic Regression and XGBoost with a 50/50 probability blend.

The champion achieved:

| Measure | Champion Result |
| :--- | :--- |
| Validation PR-AUC | **0.1972** |
| Top 10% capture | **32.29%** |
| p95 latency | **8.14 ms** |
| Net value per 10,000 orders | **+$7,610** |
| Decision threshold | **0.35** |

See [`docs/model_eval_and_model_selection.md`](docs/model_eval_and_model_selection.md) for the model leaderboard and deployment recommendations.

---

## Executive Report

The repository includes a three-page executive PDF:

[`Revenue_Operations_Business_Insights_Report.pdf`](Revenue_Operations_Business_Insights_Report.pdf)

The report summarizes core KPIs, revenue performance, category trends, customer retention, delivery performance, and actionable recommendations:

- Introduce seller SLA governance.
- Improve regional logistics routing.
- Re-engage one-time customers with targeted CRM campaigns.
- Protect and grow high-value core product categories.
- Use delivery-risk prediction to trigger proactive operational interventions.

---

## Tools and Technologies

- Databricks
- Apache Spark and PySpark
- Delta Lake
- Databricks SQL
- Power BI and DAX
- Python and scikit-style ML libraries
- MLflow
- MLflow Model Registry and Unity Catalog

---

## Running the Project

1. Download the Olist e-commerce CSV datasets and place them in the location configured by the bronze-ingestion notebook.
2. Open the notebooks in a Databricks workspace.
3. Run the Bronze notebooks, followed by the Silver and Gold notebooks, in numeric sequence.
4. Run the feature-engineering, split, training, and evaluation notebooks to reproduce the ML workflow.
5. Open the Power BI template or report and refresh it against the generated Gold tables.

The source `.ipynb` files contain the complete transformation, feature, and model implementations.

---

## Project Status

**Completed**

- Source-data discovery and entity-relationship schema design
- PySpark Medallion pipeline
- Gold fact and dimension tables
- Power BI semantic model and dashboard
- Executive insights report
- Delivery-risk feature engineering and model benchmarking

**Planned**

- Production deployment of the champion ensemble
- Real-time serving for order-level delivery-risk scores
- Daily batch scoring in Delta Lake
- Automated drift monitoring and model retraining
