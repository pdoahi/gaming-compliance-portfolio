# Gaming Compliance & Risk Intelligence — Portfolio

Two builds of the same compliance-analytics problem for a **regulated online-gaming operator** —
AML transaction monitoring, a Suspicious Transaction Report (STR) case workflow with SLAs, and
market / GGR reporting. Built first as an analyst (Python / SQL / Power BI), then re-engineered as
a governed **Snowflake** cloud data warehouse.

Together they trace the path from **analysis to platform engineering** on one domain — and the
judgment to know which tool fits which job. All data is synthetic.


---

## Relevance to player protection & program governance

How this work transfers to program and player-protection roles?

The domain here is AML compliance, but the core of the work is a toolkit that
program-governance and player-protection teams also rely on:

• Data governance & quality — a documented data model, role-based access
control, data masking, and a reconciliation / data-quality framework
(21/21 checks passed in a live Snowflake run).

• KPI & performance measurement — reporting views for risk, case SLAs,
analyst workload, and market performance, with a Power BI semantic model,
measures, and dashboard designs (the .pbix itself is not built).

• Honest evaluation — rule performance measured against labelled synthetic
outcomes (99% recall, 87% precision), with the limitation stated plainly:
the test patterns were built to match the rules, so real-world results
would be lower.

• Insight for decision-makers — findings written up in a final report
with recommendations.

The same approach (define outcomes, govern the data, measure performance,
report clearly) is transferable to evaluating responsible gambling and
player-support programs.

---

## The two builds
...


---

## The two builds

### 1. Analyst build — [Gaming-Compliance-Risk-Platform](https://github.com/pdoahi/Gaming-Compliance-Risk-Platform)
Python / Jupyter + SQL + Power BI. Explores, detects, validates, and communicates: 11 explainable
AML rules, an STR case workflow, GGR reporting, a logistic-regression ML baseline, and executed
notebooks with charts. Analyst-forward — analytical depth and data storytelling.

### 2. Platform build — [gaming-compliance-risk-platform-snowflake](https://github.com/pdoahi/gaming-compliance-risk-platform-snowflake)
A layered Snowflake warehouse (RAW → STAGING → CORE → REPORTING → BI): dimensional model, the same
11 AML rules, STR workflow, RBAC governance, a data-quality / reconciliation framework, and a
Power BI-ready semantic layer — **executed and validated live** (18/18 setup verification + 21/21
reconciliation) with charted notebooks. Engineering-forward — platform, governance, and operations.

---

## At a glance

| | Analyst build | Platform build (Snowflake) |
|---|---|---|
| **Stack** | Python/Jupyter · SQL · Power BI | Snowflake SQL · Snowpark · Power BI |
| **Emphasis** | Explore, detect, validate, communicate | Architect, govern, validate, operate |
| **Detection** | 11 rules + logistic-regression baseline | 11 rules + live detection metrics + ML baseline |
| **Execution proof** | Executed notebooks with charts | Run & validated live (18/18 + 21/21) |
| **Demonstrates** | Analytical thinking, data storytelling | Data-platform engineering, governance, ops |

---

## What the pair demonstrates

- **End-to-end range** — from exploratory analysis and an ML baseline through to a governed,
  validated cloud data warehouse.
- **One problem, two expressions** — the same business domain built two ways, a deliberate
  analyst → platform-engineer progression.
- **Honest engineering** — synthetic data throughout, explicit limitations, and validation before
  any "it works" claim.

---

## Disclaimer

Independent portfolio project on **synthetic, illustrative data** — no real people, customers, or
market, and no proprietary or internal information. Not affiliated with, endorsed by, or
representative of any regulator, gaming authority, or operator.
