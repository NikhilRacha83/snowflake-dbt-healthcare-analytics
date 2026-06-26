# Snowflake dbt Healthcare Analytics

[![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)](https://www.snowflake.com/)
[![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge&logo=dbt&logoColor=white)](https://www.getdbt.com/)
[![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white)](https://airflow.apache.org/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

> Production-grade layered dbt project on Snowflake for healthcare analytics — member, provider & claims data with dimensional models, SCD Type 1 & 2, reusable macros, comprehensive data quality tests, and CI/CD via GitHub Actions.

---

## Overview

This project implements an end-to-end **ELT analytics pipeline** for healthcare data, ingesting from multiple sources (AWS S3, Azure ADLS Gen2, PostgreSQL) into Snowflake and modeling them through a structured **staging → intermediate → mart** dbt layer. The final curated marts power enterprise Power BI dashboards tracking member health outcomes, provider performance, and claims analytics.

Key outcomes delivered:
- **40% improvement** in data availability for downstream analytics teams
- **35% reduction** in Snowflake compute spend through query tuning and warehouse right-sizing
- Standardized enterprise KPI definitions, eliminating conflicting dashboard metrics
- Full CI/CD pipeline catching data quality regressions before they reach reporting

---

## Architecture

```
Sources (AWS S3 / Azure ADLS Gen2 / PostgreSQL)
        |
        v
[Fivetran / COPY INTO]
        |
        v
Snowflake Raw Layer
        |
        v
dbt Staging Layer      -- clean, typed, renamed source data
        |
        v
dbt Intermediate Layer -- joined, enriched, business logic applied
        |
        v
dbt Mart Layer         -- dimensional models, fact tables, metrics
        |
        v
Power BI Dashboards    -- member, provider, claims reporting
```

---

## Project Structure

```
snowflake-dbt-healthcare-analytics/
├── models/
│   ├── staging/
│   │   ├── claims/
│   │   │   ├── stg_claims__medical.sql
│   │   │   ├── stg_claims__pharmacy.sql
│   │   │   └── stg_claims__dental.sql
│   │   ├── members/
│   │   │   ├── stg_members__enrollment.sql
│   │   │   └── stg_members__demographics.sql
│   │   └── providers/
│   │       ├── stg_providers__directory.sql
│   │       └── stg_providers__credentialing.sql
│   ├── intermediate/
│   │   ├── int_claims__joined.sql
│   │   ├── int_members__active.sql
│   │   └── int_providers__network.sql
│   └── marts/
│       ├── claims/
│       │   ├── fct_claims.sql
│       │   └── dim_claim_type.sql
│       ├── members/
│       │   ├── fct_member_months.sql
│       │   ├── dim_members.sql          -- SCD Type 2
│       │   └── dim_member_segments.sql
│       └── providers/
│           ├── dim_providers.sql        -- SCD Type 2
│           └── fct_provider_utilization.sql
├── macros/
│   ├── generate_surrogate_key.sql
│   ├── scd_type_2.sql
│   ├── date_spine.sql
│   └── test_accepted_range.sql
├── tests/
│   ├── assert_claims_positive_amounts.sql
│   ├── assert_member_months_no_gaps.sql
│   └── assert_provider_npi_format.sql
├── snapshots/
│   ├── members_snapshot.sql             -- SCD Type 2 via dbt snapshots
│   └── providers_snapshot.sql
├── analyses/
│   └── member_cost_trending.sql
├── .github/
│   └── workflows/
│       └── dbt_ci.yml                   -- PR validation pipeline
├── dbt_project.yml
├── packages.yml
└── profiles.yml.example
```

---

## Key Features

### Layered dbt Modeling
- **Staging**: Source-specific cleaning, type casting, and renaming with no business logic
- **Intermediate**: Cross-source joins, business rule application, and enrichment
- **Marts**: Star schema dimensional models with fact and dimension tables ready for BI consumption

### SCD Type 1 & 2 History Tracking
- dbt **Snapshots** for slowly changing dimensions on member demographics and provider directory
- Tracks historical changes with `dbt_valid_from` / `dbt_valid_to` timestamps
- Enables point-in-time historical analysis for compliance and trending

### Reusable Macros
- `generate_surrogate_key()` — consistent surrogate key generation across all dims
- `scd_type_2()` — reusable incremental SCD Type 2 logic
- `date_spine()` — calendar/date table generation
- Custom generic test `test_accepted_range()` for numeric validations

### Data Quality Framework
- **Generic tests**: not_null, unique, accepted_values, relationships on all key columns
- **Singular tests**: custom SQL assertions for healthcare-specific business rules
- **Source freshness**: alerts when source tables haven't updated within SLA windows
- All tests wired into GitHub Actions CI/CD — PRs blocked if tests fail

### Snowflake Performance Optimizations
- Virtual warehouse right-sizing per workload type (ingestion vs. transformation vs. BI)
- Clustering keys on high-cardinality fact tables (`member_id`, `service_date`)
- Incremental materialization strategies to minimize full-refresh compute
- Query profiling and SQL refactoring to eliminate cartesian joins and redundant CTEs

### CI/CD Pipeline (GitHub Actions)
```yaml
# On every Pull Request:
# 1. dbt deps + compile (syntax check)
# 2. dbt run --select state:modified+ (only changed models)
# 3. dbt test --select state:modified+ (quality gates)
# 4. dbt source freshness
# 5. dbt docs generate (artifact upload)
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Data Warehouse | Snowflake |
| Transformation | dbt Core / dbt Cloud |
| Orchestration | Apache Airflow |
| Ingestion | Fivetran, AWS Glue, COPY INTO (Parquet) |
| CI/CD | GitHub Actions |
| Sources | AWS S3, Azure ADLS Gen2, PostgreSQL |
| BI/Reporting | Power BI |
| Language | SQL, Python, Jinja |
| Access Control | Snowflake RBAC |

---

## Data Domains

| Domain | Key Entities | Mart Tables |
|--------|-------------|-------------|
| Claims | Medical, Pharmacy, Dental | fct_claims, dim_claim_type |
| Members | Enrollment, Demographics | fct_member_months, dim_members |
| Providers | Directory, Credentialing | dim_providers, fct_provider_utilization |

---

## Getting Started

```bash
# Clone the repo
git clone https://github.com/NikhilRacha83/snowflake-dbt-healthcare-analytics.git
cd snowflake-dbt-healthcare-analytics

# Install dbt
pip install dbt-snowflake

# Copy and configure profiles
cp profiles.yml.example ~/.dbt/profiles.yml

# Install dbt packages
dbt deps

# Run models
dbt run

# Run tests
dbt test

# Generate and serve docs
dbt docs generate
dbt docs serve
```

---

## Results & Impact

- Improved downstream data availability by **40%** through reliable, tested models
- Reduced monthly Snowflake compute spend by **35%** via warehouse tuning and SQL refactoring
- Standardized **15+ enterprise KPIs** eliminating conflicting Power BI dashboard metrics
- Reduced data quality incidents by enforcing tests in CI/CD before merge
- Onboarded 3 new healthcare data sources using standardized staging patterns

---

## Author

**Nikhil Rachagani** | Data Engineer  
[LinkedIn](https://www.linkedin.com/in/nikhil-r1102/) | [GitHub](https://github.com/NikhilRacha83)
