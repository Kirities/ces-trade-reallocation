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

## Timing effects in the growth decomposition

The annual series contains two unusually informative transitions. In 2018 the United States bought USD 2.66 billion more goods from Vietnam, yet Vietnam lost share because total imports grew faster. In 2019 imports from Vietnam rose by another USD 17.30 billion as the overall market contracted. In 2020 both Vietnam and China gained share in a shrinking market, even though U.S. purchases from China declined in dollars. The denominator matters whenever a change in bilateral sales is interpreted as a shift in sourcing.

The headline calculation weights the entire change in share by the average of the 2017 and 2024 market sizes. Applying this rule separately to adjacent years and adding the results gives **USD 57.79 billion** in share gains and USD 32.05 billion from market growth. The share contribution falls to **64.32%**. Large gains in 2019 and 2020 occurred while the U.S. market was relatively small. When the market later expanded, Vietnam already had a larger share. Annual accounting assigns more of those later sales to the expansion of the market.

This difference also helps interpret shorter comparisons. From 2020 to 2024, growth of the U.S. market accounts for USD 35.38 billion of a USD 56.74 billion increase in purchases from Vietnam. Much of the earlier shift in sourcing was already present at the start of that interval. The [annual indicators](results/annual_indicators.csv) provide both levels and shares for constructing alternative windows.

## Following the money through the tariff experiment

Every scenario starts with one hundred dollars of buyer expenditure. The benchmark duty reduces tax-inclusive spending on China from USD 21.59 to USD 12.36. Of that final amount, USD 9.89 reaches the Chinese exporter and USD 2.47 goes to the importing government. Spending on Vietnam rises from USD 1.99 to USD 2.22. Vietnam receives about **2.53% of the expenditure released by China**. The other untaxed origins receive the balance because the common substitution elasticity keeps their relative shares unchanged at fixed prices.

The size of the initial business changes how a percentage gain translates into additional orders. With 2017 weights, Vietnam receives about 23.4 extra cents per hundred dollars. Using 2024 weights reduces the proportional gain from 11.78% to 7.05% but increases the extra receipts to 29.4 cents. By then a smaller fraction of the market is exposed to the assumed Chinese tariff, while a larger fraction of the alternative supply comes from Vietnam. Both comparisons impose a fresh hypothetical shock on the chosen weights.

The relative price of competing suppliers outside China matters too. If Vietnam also faces a 10% tariff, its receipts fall 23.23% at the benchmark elasticity despite a lower tariff than China's. Buyers can move to other origins, and part of their payment for Vietnamese goods now goes to the government. The [cost and tariff frontier](figures/cost_tariff_frontier.png) displays the combinations that preserve initial receipts.

## Producer capacity and constraints on expansion

The [supply experiment](results/supply_equilibrium.csv) allows the price of Vietnamese goods to adjust until orders match available output. Its 216 equilibria vary initial shares, demand substitution, the Chinese tariff and supply responsiveness. A plant that can add shifts at little extra cost is closer to the high-response end of the comparison. A producer with fully committed equipment is closer to the fixed-output case. The curves represent alternative operating conditions. No calendar duration is attached to an elasticity.

![Price, volume and revenue responses as supply becomes more elastic](figures/supply_equilibrium.png)

Domestic value also depends on the inputs required by new orders. Starting from a hypothetical domestic fraction of 50%, the fixed-price gain would preserve initial domestic value even if the fraction fell to 44.73%. Under unit supply elasticity it could fall only to about 47.79%. These cutoffs follow by dividing the starting fraction by the ratio of final to initial receipts. Estimating which side of a cutoff a particular industry occupies would require information about imported components and production by local suppliers.

A product-level investigation would compare sourcing within the same category over time. One especially informative measure is Vietnam's share of all untaxed suppliers. In the fixed-price experiment that ratio stays constant even as Vietnam gains overall. A systematic change in this ratio among otherwise comparable products would direct attention to supplier qualification, differences in production constraints or changing relative costs across those origins.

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
