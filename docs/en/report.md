# CES-Based Analysis of Tariff Shocks and Trade Reallocation

*Market shares, supply elasticity and export revenue in Vietnam’s trade with the United States, 2010–2024*

[中文版本](../zh-CN/report.md) · [Methods](methods.md) · [Evidence audit](evidence-audit.md)

**Keywords**  Armington demand · Trade diversion · Supply elasticity

## Abstract

U.S. goods imports from Vietnam rose from $46.48 billion in 2017 to $136.32 billion in 2024. At the average market size across those two years, Vietnam’s 2.19 percentage point share gain accounts for $61.36 billion, or **68.30%** of the increase. Market expansion accounts for the remaining $28.48 billion.

A three-origin CES model fixes U.S. spending, uses 2017 import shares and sets the substitution elasticity to four. A hypothetical 25% tariff on China raises Vietnamese receipts by **11.78%** at fixed producer prices. An independent Vietnamese cost increase of **3.86%** erases the gain. At 5%, receipts fall **3.15%** below baseline.

With unit supply elasticity in Vietnam, the same tariff raises shipment volume by **2.28%** and export revenue by **4.62%**. Under fixed capacity, revenue still grows 2.87% entirely through prices.

## 1. Vietnam’s position in the U.S. import market

Vietnam gained 1.21 percentage points of market share in 2010–2017. Over the next seven years its share rose faster, even as compound annual growth in nominal shipments slowed from 17.68% to 16.62%. The difference reflects changes in overall U.S. import demand.

A rising share can reflect a shift toward Vietnamese producers, a change in the mix of goods purchased or a rise in relative prices. The distinction matters for industrial policy because each channel places different demands on workers and suppliers.

The historical decomposition uses observed changes in market size and market shares. The model holds the import budget fixed to isolate the response to relative prices.

## 2. Economic mechanisms and related evidence

The [USTR Section 301 action archive](https://ustr.gov/issue-areas/enforcement/section-301-investigations/tariff-actions) establishes the relevant policy setting. A tariff changes the importing buyer's relative price; it does not by itself alter the exporting country's underlying technology or factor endowment. Tariff-induced sourcing and comparative advantage may overlap, but they are different concepts.

Product-level studies of trade diversion and heterogeneous third-country responses motivate the relative-price experiment. The scenarios use a range of assumed elasticities to examine how strongly the results depend on substitution across origins. [Choi and Nguyen (2023)](https://doi.org/10.1111/1468-0106.12435) [Dang, Krishna, and Zhao (2023)](https://www.nber.org/papers/w31922)

Buyers can switch suppliers, existing plants can expand, and investors can build new capacity. Rerouting is another possibility. Distinguishing these channels requires firm-level production records and product-specific origin evidence.

For electronics in particular, the division of tasks matters. A rise in assembly exports may increase demand for labour locally while much of the component value originates abroad. Local procurement and value added per worker would help assess upgrading.

## 3. Data and descriptive design

The dataset contains annual U.S. exports, imports, and balances for Vietnam, China, and all countries, giving 45 partner-year rows. The [Census Vietnam](https://www.census.gov/foreign-trade/balance/c5520.html), [China](https://www.census.gov/foreign-trade/balance/c5700.html), and [world](https://www.census.gov/foreign-trade/balance/c0015.html) tables use nominal million U.S. dollars and non-seasonally-adjusted goods data. Annual TOTAL rows were extracted on 6 November 2026. The archive is an extract of rendered table rows, not a complete HTML mirror. A [second extraction](../../references/references.md) matched all 135 published values.

American imports from Vietnam are consistently used throughout. They should not be silently spliced with Vietnam-reported exports, which may differ in valuation, timing, coverage, and attribution. The remainder-of-world series subtracts Vietnam and China from the world total; it is an accounting aggregate rather than a homogeneous observed supplier.

The descriptive design uses a 2017 pre-escalation anchor, shows earlier years, and preserves the 2023 contraction. It does not select only growth years. All prices remain nominal; expenditure changes may reflect inflation, composition, quantities, and exchange-rate movements.

## 4. Observed trade reallocation

![Indexed imports and origin shares.](../../figures/trade_reallocation.png)

Between 2017 and 2024, imports from Vietnam increased by USD 89.84 billion, or 193.30%. Their annual compound growth rate was 16.62%. Vietnam's share of U.S. goods imports increased from 1.99% to 4.18%, while China's share decreased from 21.59% to 13.49%. These shifts are consistent with reallocation toward Vietnam, but they do not establish one-for-one replacement of Chinese production.

Vietnam's expansion also predates 2018. A comparison that treats its entire subsequent increase as a new tariff benefit would omit the earlier growth trajectory. In addition, imports from Vietnam fell from USD 127.45 billion in 2022 to USD 114.38 billion in 2023 before recovering to USD 136.32 billion in 2024. Market access did not guarantee uninterrupted expansion.

The U.S. goods deficit with Vietnam reached USD 123.25 billion in 2024. The balance records gross bilateral flows, including the value of inputs sourced elsewhere.

## 5. Market expansion and changes in import shares

Write Vietnam shipments as total U.S. imports multiplied by Vietnam's import share. The symmetric decomposition allocates their interaction equally to the market-size and share-shift components. It assigns USD 28.48 billion, or 31.70%, to market expansion and USD 61.36 billion, or 68.30%, to changing share over 2017-2024.

![Market growth contributes USD 28.48bn and share shifts USD 61.36bn to the USD 89.84bn increase.](../../figures/growth_decomposition.png)

The share component measures growth beyond proportional expansion of the U.S. market. It combines shifts in product composition, investment, relative prices and logistics with any tariff response. The 68.30% figure therefore describes the allocation of observed growth across accounting components.

Alternative windows are included in the output table: 2010-2017, 2017-2019, 2019-2024, 2020-2024, and 2022-2023. These windows show why a single selected baseline should not substitute for a research design. No significance tests or confidence intervals are attached to identities calculated from published totals.

## 6. Tariffs, production costs and sourcing decisions

The scenario model allocates a fixed USD 100 of tariff-inclusive import expenditure across Vietnam, China, and the rest of the world. It uses [Armington's origin-differentiation principle](https://www.elibrary.imf.org/view/journals/024/1969/001/article-A007-en.xml), normalized benchmark prices, and observed expenditure weights. Elasticities and tariff wedges are assumptions, not estimates.

Under the benchmark scenario, a hypothetical 25% tariff on China increases Vietnam's customs receipts by 11.78%. Vietnam's expenditure share rises from 1.99% to 2.22%; the import-bundle price index rises by 3.78%; and the fixed-budget real import bundle falls by 3.64%. Tariff revenue is USD 2.47 per USD 100 of expenditure. This revenue is recorded separately, and is not assumed to be rebated into demand.

Higher Vietnamese receipts coexist with lower purchasing power for U.S. buyers. Evaluating aggregate welfare would additionally require domestic production, factor incomes, retaliation and the use of tariff revenue.

![Illustrative cost and domestic value-added sensitivities.](../../figures/scenario_sensitivity.png)

A producer-cost increase of 3.86% in Vietnam eliminates the benchmark receipt gain. With a 5% increase, receipts are 3.15% below the normalized baseline despite the tariff on China. The threshold is small because Vietnam competes with the entire untariffed remainder of the world, not only with China. It is specific to the calibration and does not estimate Vietnam's actual capacity constraint.

The scenario grid varies the calibration year (2017, 2019, 2024), substitution elasticity (2, 4, 6, 8), China tariff (0%, 10%, 25%), Vietnam tariff (0%, 10%), Vietnam cost multiplier (1, 1.05, 1.10, 1.20), and assumed domestic value-added share (25%, 50%, 75%). There are 288 allocations and 864 records after retained-value assumptions. This grid is a structured sensitivity exercise, not a probability distribution.

![Boundary between positive and negative receipt changes in the illustrative cost-tariff space.](../../figures/cost_tariff_frontier.png)

### 6.1 Supply elasticity and the output response

The fixed-price experiment allows Vietnamese suppliers to expand at unchanged prices. To isolate capacity constraints, a second experiment fixes competing producer prices and lets the Vietnamese export price clear the market. Each supply curve passes through the initial allocation. Only the tariff on China changes. The [216 equilibria](../../results/supply_equilibrium.csv) combine three sets of weights, four substitution elasticities, three tariffs and six supply responses.

![Price increases diminish as supply becomes more responsive. Volume and gross receipts increase.](../../figures/supply_equilibrium.png)

| Supply elasticity | Price change | Volume change | Receipt change |
|---:|---:|---:|---:|
| 0 | 2.87% | 0.00% | 2.87% |
| 1 | 2.28% | 2.28% | 4.62% |
| 2 | 1.89% | 3.82% | 5.79% |
| 10 | 0.80% | 8.32% | 9.19% |
| Fixed price limit | 0.00% | 11.78% | 11.78% |

With 2017 weights and substitution elasticity four, even a supply elasticity of ten leaves volume growth 3.46 percentage points below the fixed-price limit. When capacity binds, suppliers can charge more for existing output. Sales revenue can therefore grow without additional output or jobs. Unit elasticity divides log revenue growth equally between price and volume, with an interaction in percentage changes.

The 2.87% clearing price increase at fixed capacity lies below the 3.86% revenue boundary. At the former price the initial quantity still sells. At the latter, volume has already declined enough to offset higher prices. An autonomous cost increase shifts the supply schedule, whereas demand diversion moves suppliers along it. Both mechanisms can raise prices while having opposite implications for volume.

### 6.2 Price and volume contributions to export receipts

For a producer price change of p and a shipment change of q, receipts change by p + q + pq. With unit supply elasticity and a 25% tariff on China, prices and shipments each rise 2.282%. Their interaction adds 0.052 percentage points, bringing the total to 4.615% before rounding. At a supply elasticity of ten, shipments account for 8.32 points of the 9.19% revenue increase. The same tariff can therefore raise receipts through higher unit prices or larger shipments, depending on how quickly output can expand. [Underlying estimates](../../results/supply_equilibrium.csv)

## 7. From export revenue to domestic value capture

The domestic value proxy multiplies Vietnamese customs value by an assumed local value-added fraction. Holding that fraction fixed makes the percentage gain identical to gross receipt growth. An improvement in local sourcing would instead change both the fraction and potentially the cost of production.

Evidence of spillovers would include supplier training, wage progression, technical assistance and productivity improvements among domestic firms. Tracking these outcomes alongside disbursements would clarify how investment affects local capabilities.

The World Bank identifies domestic supplier connections, skills, services and deeper integration as priorities for Vietnam. These priorities suggest linking customs records to enterprise surveys to trace purchases and employment along the supply chain. [World Bank's Viet Nam 2045 report](https://www.worldbank.org/en/country/vietnam/publication/viet-nam-2045-trading-up-in-a-changing-world)

## 8. SDG 17 and policy interpretation

The [United Nations targets](https://sdgs.un.org/goals/goal17) provide a framework for evaluating cooperation rather than a causal index estimated here. Target 17.10 concerns the multilateral trading system; 17.3 concerns financial resource mobilization; 17.6 and 17.9 address cooperation and capacity building. Target 17.5 specifically refers to investment-promotion regimes for least developed countries, so it should not be used as a generic Vietnam-specific FDI target.

The framework implies three assessment criteria. Market access should be predictable enough to support productive investment. New export activity should strengthen domestic supplier capabilities rather than depend indefinitely on a favorable tariff gap. Origin administration should distinguish genuine transformation from unsupported accusations and avoid unnecessary trade frictions.

Supplier development, worker skills, reliable infrastructure, diversified export markets, and transparent customs processes address these criteria. They are proposed priorities derived from the mechanisms and institutional evidence, not evaluated policy interventions. Environmental and distributional outcomes remain necessary parts of any subsequent assessment.

## 9. Limitations and a feasible empirical extension

Aggregate annual data do not identify tariff exposure, product-level substitution, domestic value added, firm relocation, or circumvention. The CES model assumes separability and constant substitution, treats the rest of the world as one origin, abstracts from pre-existing tariffs, and holds competing supply prices and investment fixed. The domestic-value fraction is exogenous; varying it does not model upgrading costs.

A stronger causal study would assemble U.S. HS-product-by-origin monthly imports, tariff-list implementation dates and exclusions, unit values, and Vietnamese production and input data. Product-level exposure could be compared across tariff rounds using event-time interactions and suitable origin/product/time controls. Pre-trend diagnostics, anticipation windows, product-code concordances, clustered uncertainty, and placebo outcomes would be necessary. Common untreated-origin assumptions are demanding because trade diversion itself affects comparison countries. This design is proposed and has not been executed.

## 10. Conclusion

Changing market share accounts for 68.30% of the 2017–2024 increase in U.S. imports from Vietnam. The earlier rise in share and the contraction in 2023 show why attributing this entire component to tariffs would require a much stronger historical counterfactual.

In the tariff experiment, allowing a unit supply elasticity reduces the revenue response from 11.78% to 4.62%, with only 2.28% more output. At fixed capacity the entire gain comes from prices. Assessing industrial upgrading therefore begins with matched product prices and quantities and extends to the domestic purchases and employment associated with new production.
