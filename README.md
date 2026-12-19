# CES-Based Analysis of Tariff Shocks and Trade Reallocation

*Market shares, supply elasticity and export revenue in Vietnam’s trade with the United States, 2010–2024*

[简体中文](README.zh-CN.md) · [Full report](docs/en/report.md) · [Python analysis](src/trade_model.py)

A tariff can redirect demand almost immediately. Expanding production takes time. The study first separates growth in U.S. imports from gains in Vietnam’s market share, then uses a three-origin demand model to trace how supply constraints divide a tariff advantage between higher prices and larger shipments.

![Vietnam accounted for 4.18% of U.S. goods imports in 2024](overview.svg)

[Figure data](results/annual_indicators.csv) · [Figure code](tools/render_overview.py)

## Trade flows and market shares

U.S. goods imports from Vietnam rose from $46.48 billion in 2017 to $136.32 billion in 2024. At the average market size across those two years, Vietnam’s 2.19 percentage point share gain accounts for $61.36 billion, or **68.30%** of the increase. Market expansion accounts for the remaining $28.48 billion.

![Observed U.S. import indices and market shares for Vietnam and China, 2010-2024. Vietnam gains share while China's share declines after 2018.](figures/trade_reallocation.png)

## [Sources of import growth](results/growth_decomposition.csv)

Vietnam gained 1.21 percentage points of market share in 2010–2017. Over the next seven years its share rose faster, even as compound annual growth in nominal shipments slowed from 17.68% to 16.62%. The difference reflects changes in overall U.S. import demand.

## [Break-even production costs under a tariff differential](results/scenario_grid.csv)

Faced with a hypothetical 25% tariff on Chinese goods, U.S. buyers can switch to Vietnam or to other suppliers. A three-origin CES model holds spending fixed and uses 2017 expenditure weights and a substitution elasticity of 4. At unchanged costs, Vietnamese shipment value rises **11.78%** above the tariff-free baseline. A **3.86%** cost increase erases the gain. At a 5% cost increase, shipment value falls **3.15%** below baseline.

With unit supply elasticity in Vietnam, the same tariff raises shipment volume by **2.28%** and export revenue by **4.62%**. Under fixed capacity, revenue still grows 2.87% entirely through prices.

## Read the study

- [Research report](docs/en/report.md): question, evidence, interpretation, investment mechanisms, and cooperation implications.
- [Methods and mathematical derivation](docs/en/methods.md): data definitions, decomposition, CES allocation, fiscal accounting, and the cost threshold.
- [Evidence audit](docs/en/evidence-audit.md): numerical reconciliations and corrections to unsupported arguments in the supplied material.
- [Reproduction and data dictionary](docs/en/reproducibility.md): commands, output definitions, and verification limits.
- [References](references/references.md): primary data, theory, institutional evidence, and related empirical research.

## Analytical artifacts

The repository contains **45 annual partner-year observations**, **288 parameterized import allocations**, and **864 scenario records** after adding three assumed domestic value-added shares. Five figures are provided in PNG and editable SVG. All numerical analysis runs offline from the archived extract.

| Path | Purpose |
|---|---|
| `data/raw/` | Annual Census table extract and source manifest |
| `config/scenarios.json` | Explicit, editable assumptions |
| `src/trade_model.py` | Dependency-free CES allocation model |
| `scripts/` | Data analysis, figures, and validation |
| `results/` | Annual indicators, decomposition, scenario grid, summary, validation record |
| `figures/` | Observed evidence and illustrative sensitivity plots |
| `docs/en/`, `docs/zh-CN/` | Separate, aligned English and Chinese research documentation |

## Reproduce

Python 3.14.7 is the tested interpreter. From this repository's root:

```sh
python -m venv .venv
# Activate the environment using the command appropriate to your shell.
python -m pip install -r requirements.txt
python scripts/reproduce.py
```

The numerical tables and model tests use only Python's standard library:

```sh
python scripts/analyze.py
python -m unittest discover -s tests -v
python scripts/validate.py
```

## Sources

The U.S. Census Bureau series covers 2010–2024 and incorporates revisions available on 6 November 2026. The [evidence audit](docs/en/evidence-audit.md) reconciles discrepancies in the original report. Estimating the historical tariff effect would require product-level exposure data.

To refresh the overview chart after rebuilding the tables, run `python tools/render_overview.py`.
