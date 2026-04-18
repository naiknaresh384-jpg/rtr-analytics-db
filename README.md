# RTR Analytics — dbt Portfolio Project

**Author:** Naresh Naik Bukke  
**Stack:** dbt Core · DuckDB · SQL  
**Domain:** Fashion Rental E-Commerce (Rent the Runway style)

---

## What This Project Does

This project simulates the analytics engineering layer for a fashion rental subscription platform. It transforms raw operational data (customers, orders, inventory, subscription events) into clean, well-documented data models that power business dashboards and KPI reporting.

The goal is to answer three core business questions:

1. **How is revenue trending month-over-month, and which plans/categories drive it?**
2. **Who are our most valuable customers, and who is at risk of churning?**
3. **Which inventory items generate the most rental revenue and utilization?**

---

## Project Structure

```
rtr_analytics/
├── seeds/                          # Raw source data (CSV)
│   ├── raw_customers.csv
│   ├── raw_orders.csv
│   ├── raw_inventory.csv
│   └── raw_subscription_events.csv
│
├── models/
│   ├── staging/                    # Clean & standardize raw sources (views)
│   │   ├── stg_customers.sql
│   │   ├── stg_orders.sql
│   │   ├── stg_inventory.sql
│   │   └── stg_subscription_events.sql
│   │
│   ├── intermediate/               # Business logic joins (views)
│   │   └── int_customer_orders.sql
│   │
│   └── marts/core/                 # Final analytics tables (materialized)
│       ├── dim_customers.sql       ← Customer dimension
│       ├── fct_orders.sql          ← Central order fact table
│       ├── fct_monthly_revenue.sql ← Monthly revenue KPIs
│       └── fct_churn_analysis.sql  ← Subscription health KPIs
│
└── models/schema.yml               # dbt tests + column documentation
```

---

## Data Model (Star Schema)

```
                    ┌──────────────────┐
                    │  dim_customers   │
                    │  (customer_id PK)│
                    └────────┬─────────┘
                             │
          ┌──────────────────▼──────────────────┐
          │            fct_orders               │
          │  (order_id PK, customer_id FK,      │
          │   item_id FK)                       │
          └──────────┬──────────────────────────┘
                     │
          ┌──────────▼──────────┐
          │   stg_inventory     │
          │   (item_id PK)      │
          └─────────────────────┘

Separate KPI facts (rolled up from fct_orders):
  ├── fct_monthly_revenue   (grain: month)
  └── fct_churn_analysis    (grain: month)
```

---

## Key Business KPIs Modeled

| KPI | Source Model |
|-----|-------------|
| Monthly Net Revenue | `fct_monthly_revenue` |
| MoM Revenue Growth % | `fct_monthly_revenue` |
| Avg Order Value | `fct_monthly_revenue` |
| Discount Rate % | `fct_monthly_revenue` |
| Cancellation Rate % | `fct_monthly_revenue` |
| Customer Lifetime Revenue | `dim_customers` |
| Customer Segment (VIP/Regular/Casual) | `dim_customers` |
| Churn Count & Reasons | `fct_churn_analysis` |
| Upgrade / Downgrade Volume | `fct_churn_analysis` |
| Revenue by Plan Type | `fct_monthly_revenue` |
| Revenue by Category | `fct_monthly_revenue` |

---

## dbt Tests

All models include dbt schema tests enforcing:
- `unique` + `not_null` on all primary keys
- `relationships` (referential integrity between orders → customers)
- `accepted_values` on categorical fields (plan_type, status, event_type, etc.)

Run tests with: `dbt test`

---

## How to Run Locally

### Prerequisites
- Python 3.9+
- dbt-core + dbt-duckdb: `pip install dbt-core dbt-duckdb`

### Setup

```bash
# Clone the repo
git clone https://github.com/naresh-naik/rtr-analytics.git
cd rtr-analytics

# Configure your profile (edit ~/.dbt/profiles.yml)
# See profiles.yml.example in this repo

# Load seed data
dbt seed

# Run all models
dbt run

# Run tests
dbt test

# Generate docs
dbt docs generate
dbt docs serve
```

---

## Skills Demonstrated

- **dbt** — staging/intermediate/mart layer architecture, seeds, schema tests, documentation
- **SQL** — CTEs, window functions (LAG, MODE), aggregations, date math
- **Dimensional modeling** — star schema with fact and dimension tables
- **KPI design** — revenue, churn, retention, discount rate, MoM growth
- **Data governance** — column-level descriptions, referential integrity tests, accepted value constraints
- **GitHub** — version-controlled analytics project with clean commit history
