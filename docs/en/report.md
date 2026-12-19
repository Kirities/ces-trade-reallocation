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

One way to see the economic problem is to follow an order for an imported good. A buyer observes the cost of delivery from each approved plant and chooses how much to order. The plant then determines whether it can accept the order by extending the current shift, reallocating output from another destination or installing new equipment. The customs record captures the declared value when the product crosses the border. It cannot distinguish these responses. A larger shipment to the United States may leave total factory output unchanged if the producer has reassigned an order previously destined for a different market.

Each of those decisions has a natural unit of analysis. For market access, the relevant denominator is the size of the buyer's market. For capacity, it is the initial output of the producer. For local income, it is the value created in domestic production. Dividing the same export series by three different aggregates would still leave the latter two questions open. They require a theory of how producers adjust and information on the input content of the goods. This motivates the sequence from expenditure accounting to market clearing and finally to a condition for domestic value to rise.

An important feature of the comparison is that the tariff falls on a competing origin. Vietnam benefits indirectly through the demand that other suppliers relinquish. A large tariff on a source with a small market share can have little influence on the market as a whole. Conversely, an initially small supplier may report rapid percentage growth while absorbing a modest fraction of displaced expenditure. The analysis quantifies both phenomena by varying the year used to calculate the origin weights and by reporting changes per hundred dollars alongside proportional responses.

## 2. Economic mechanisms and related evidence

The [USTR Section 301 action archive](https://ustr.gov/issue-areas/enforcement/section-301-investigations/tariff-actions) establishes the relevant policy setting. A tariff changes the importing buyer's relative price; it does not by itself alter the exporting country's underlying technology or factor endowment. Tariff-induced sourcing and comparative advantage may overlap, but they are different concepts.

Product-level studies of trade diversion and heterogeneous third-country responses motivate the relative-price experiment. The scenarios use a range of assumed elasticities to examine how strongly the results depend on substitution across origins. [Choi and Nguyen (2023)](https://doi.org/10.1111/1468-0106.12435) [Dang, Krishna, and Zhao (2023)](https://www.nber.org/papers/w31922)

Buyers can switch suppliers, existing plants can expand, and investors can build new capacity. Rerouting is another possibility. Distinguishing these channels requires firm-level production records and product-specific origin evidence.

For electronics in particular, the division of tasks matters. A rise in assembly exports may increase demand for labour locally while much of the component value originates abroad. Local procurement and value added per worker would help assess upgrading.

### 2.1 The decision to qualify a new supplier

The demand system describes how a buyer divides spending among available sources. Entry onto an approved supplier list is a distinct investment decision. Suppose that qualifying a second plant requires an initial outlay F for testing, tooling and inspection. Let the unit saving after freight and duties in period t be d(t), the expected eligible order volume be n(t), and the discount rate be r. In a simple case with known prices and volumes, qualification pays for itself if the sum of n(t)d(t) discounted at r exceeds F. With uncertain orders, the expected product of volume and unit saving enters the comparison. Using the product of the two means would overlook periods when high savings coincide with scarce capacity.

Several predictions follow from this distinction. Buyers with large recurring orders can spread the initial expense over more units. A short tariff window makes the same expense harder to recover. A supplier already certified for another product may face a lower incremental cost of qualification if production processes overlap. These differences suggest comparing new buyer–supplier relationships with growth in established relationships. The CES allocation most directly describes the latter margin, since a source with zero initial weight never receives expenditure under a finite relative price change.

Qualification can also make a sourcing change persist after the original price incentive weakens. A buyer deciding whether to continue using a qualified plant faces the ongoing inspection and operating costs. The original testing expense is already sunk. A second sourcing relationship may therefore survive at a price differential too small to justify starting it today. A test for persistence would follow the same buyer and product through both an increase and a reduction in the duty, recording the date of qualification separately from the first shipment. Annual aggregate shares combine relationships of different ages and cannot recover this asymmetry.

### 2.2 Implications of the origin classification

A good identified by its last recorded origin can embody design, component manufacture, assembly and distribution in different locations. In a stylized assembly chain a Vietnamese plant orders a component from China and exports a finished unit to the United States. A shift in the location of assembly could reduce direct U.S. purchases from China while increasing demand for Chinese components in Vietnam. Whether the upstream plant expands depends on component intensity and on whether the new assembly operation replaces an existing customer. Direct bilateral figures leave both terms unknown.

The same example clarifies why two measures of exposure are useful. An importer concerned with a duty on finished units would classify orders by the applicable origin and product. A manufacturer concerned with interruption of supply would trace common upstream producers across all qualified plants. A switch between assembly sites can improve the first measure while leaving the second unchanged. An assessment of diversification consequently requires a map of shared inputs in addition to the distribution of final origins.

## 3. Data and descriptive design

The dataset contains annual U.S. exports, imports, and balances for Vietnam, China, and all countries, giving 45 partner-year rows. The [Census Vietnam](https://www.census.gov/foreign-trade/balance/c5520.html), [China](https://www.census.gov/foreign-trade/balance/c5700.html), and [world](https://www.census.gov/foreign-trade/balance/c0015.html) tables use nominal million U.S. dollars and non-seasonally-adjusted goods data. Annual TOTAL rows were extracted on 6 November 2026. The archive is an extract of rendered table rows, not a complete HTML mirror. A [second extraction](../../references/references.md) matched all 135 published values.

American imports from Vietnam are consistently used throughout. They should not be silently spliced with Vietnam-reported exports, which may differ in valuation, timing, coverage, and attribution. The remainder-of-world series subtracts Vietnam and China from the world total; it is an accounting aggregate rather than a homogeneous observed supplier.

The descriptive design uses a 2017 pre-escalation anchor, shows earlier years, and preserves the 2023 contraction. It does not select only growth years. All prices remain nominal; expenditure changes may reflect inflation, composition, quantities, and exchange-rate movements.

## 4. Observed trade reallocation

![Indexed imports and origin shares.](../../figures/trade_reallocation.png)

Between 2017 and 2024, imports from Vietnam increased by USD 89.84 billion, or 193.30%. Their annual compound growth rate was 16.62%. Vietnam's share of U.S. goods imports increased from 1.99% to 4.18%, while China's share decreased from 21.59% to 13.49%. These shifts are consistent with reallocation toward Vietnam, but they do not establish one-for-one replacement of Chinese production.

Vietnam's expansion also predates 2018. A comparison that treats its entire subsequent increase as a new tariff benefit would omit the earlier growth trajectory. In addition, imports from Vietnam fell from USD 127.45 billion in 2022 to USD 114.38 billion in 2023 before recovering to USD 136.32 billion in 2024. Market access did not guarantee uninterrupted expansion.

The U.S. goods deficit with Vietnam reached USD 123.25 billion in 2024. The balance records gross bilateral flows, including the value of inputs sourced elsewhere.

### 4.1 The arithmetic of third-country gains

Across the seven years the United States purchased USD 924.30 billion more goods from all sources. The change comprises an increase of USD 89.84 billion for Vietnam, a decline of USD 64.85 billion for China and an increase of USD 899.31 billion for the remaining origins, subject to rounding. Vietnam's gain in dollars exceeds China's loss. Describing the former as a fraction of the latter would produce a number above one even though Vietnam gained only about 27% as many percentage points of market share as China lost. These ratios answer different questions because expenditure grew substantially.

The share calculation imposes a common denominator within each year. As China's share fell by roughly 8.10 percentage points, the remaining origins outside Vietnam and China together gained about 5.91 points. The identity that shares sum to one makes the residual exact before rounding. It leaves open whether the countries gaining share sold the same goods as those losing share. For instance, spending could move from a category where China initially specialized to a category where both Vietnam and the residual group were already strong. Every within-category sourcing proportion could remain unchanged.

This possibility can be written as a second decomposition. For each product h, define m(h) as its share of total import expenditure and v(h) as Vietnam's share of that product. The aggregate Vietnamese share equals the sum of m(h)v(h). Its change is the sum of changes in v(h) weighted by average m(h), plus changes in m(h) weighted by average v(h). The first component measures changes in sourcing within a category. The second measures the effect of shifts in the product mix. For a category with zero total purchases in one year, the corresponding within-category share is undefined. Reporting entry and exit separately avoids assigning an arbitrary baseline share to that category.

### 4.2 Years in which values and shares move apart

In 2018 Vietnamese sales increased by USD 2.66 billion as their share slipped from 1.99% to 1.94%. In the following year the sales increase reached USD 17.30 billion even as the total U.S. import market contracted by USD 44.45 billion. In 2020 total imports fell again, this time by USD 160.22 billion. The shares of both Vietnam and China rose that year. China's sales actually declined in dollars. These observations supply direct examples of how the same direction of change in market share can coexist with opposite movements in sales.

The recovery from 2023 offers a different comparison. Between 2023 and 2024 Vietnamese shipments rose by USD 21.93 billion, yet the gain over the previous 2022 high was USD 8.87 billion. Using the trough as a starting point mixes a recovery of earlier losses with the expansion beyond that high. Over the same recovery year Chinese sales rose by USD 13.09 billion while their share fell. An interpretation based on the signs of bilateral dollar changes alone would miss the continuing divergence in shares. All annual comparisons use the [same unrounded series](../../results/annual_indicators.csv).

## 5. Market expansion and changes in import shares

Write Vietnam shipments as total U.S. imports multiplied by Vietnam's import share. The symmetric decomposition allocates their interaction equally to the market-size and share-shift components. It assigns USD 28.48 billion, or 31.70%, to market expansion and USD 61.36 billion, or 68.30%, to changing share over 2017-2024.

![Market growth contributes USD 28.48bn and share shifts USD 61.36bn to the USD 89.84bn increase.](../../figures/growth_decomposition.png)

The share component measures growth beyond proportional expansion of the U.S. market. It combines shifts in product composition, investment, relative prices and logistics with any tariff response. The 68.30% figure therefore describes the allocation of observed growth across accounting components.

Alternative windows are included in the output table: 2010-2017, 2017-2019, 2019-2024, 2020-2024, and 2022-2023. These windows show why a single selected baseline should not substitute for a research design. No significance tests or confidence intervals are attached to identities calculated from published totals.

### 5.1 Order dependence in growth attribution

Consider first a market expanding at Vietnam's initial share. Of the USD 89.84 billion increase, USD 18.36 billion would arise at that constant share. Applying the share change to the larger final market then adds USD 71.48 billion. Reversing the order gives a share effect of USD 51.24 billion in the original market and a market effect of USD 38.60 billion at the final share. The difference of USD 20.24 billion between the two valuations of the same share gain is the product of the two changes. It is large because both the share and the overall market grew.

The symmetric calculation averages these two sequences. A buyer asking how much Vietnam would have sold in 2024 at its old share has a different use for the first sequence. Adding USD 18.36 billion to the 2017 level gives USD 64.84 billion. Actual purchases exceed that mechanical projection by USD 71.48 billion. Calling the latter number the symmetric share effect would assign all interaction to the change in sourcing. Stating the valuation year resolves the difference between these otherwise plausible descriptions of growth.

### 5.2 Chaining the decomposition through each year

The midpoint identity can instead be evaluated for every adjacent pair of years and then summed. This values each change in share near the market size prevailing when it occurred. The annual share contributions from 2018 through 2024, in billions of dollars, are −1.19, 18.32, 18.02, 4.92, 10.01, −6.82 and 14.54. Using unrounded entries gives USD 57.79 billion for share changes and USD 32.05 billion for market growth. The share fraction is about 64.32%. The total change is identical to the endpoint calculation because the annual changes in the level of imports telescope.

The difference of USD 3.57 billion between the share totals contains information about timing. Large gains in 2019 and 2020 occurred at market sizes below the average of the distant endpoints. Subsequent expansion of the market then applied to a larger Vietnamese share. Chaining assigns more of that later growth to market expansion. This also explains why the 2020–2024 window gives USD 35.38 billion to market size and USD 21.35 billion to share changes. Starting in 2020 places much of the preceding change in sourcing inside the initial conditions.

These accounting conventions serve distinct decisions. An assessment of a supplier's current penetration relative to its former position can use the final market as the valuation base. A comparison across two dates with equal standing can use the symmetric identity. An analysis of how growth accumulated over successive business years can use the chain. The two symmetric calculations agree that share gains account for most of the full period increase, while the shorter interval demonstrates that this ranking depends on which years enter the question.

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

### 6.3 Vietnam’s share of diverted spending

Let a denote China's initial expenditure share and let k equal the tariff-inclusive Chinese price raised to one minus the elasticity of substitution. With all other prices unchanged the denominator of the CES shares becomes D = 1 − a(1 − k). Every untaxed supplier's receipts increase by the same factor 1/D. This follows because the supplier's own price term cancels when its new share is divided by its original share. Vietnam's percentage gain therefore depends on China's starting weight and the size of the tariff response. Vietnam's own weight determines the dollar amount to which that percentage applies.

With the benchmark elasticity, k equals 1.25 raised to the power −3, or 0.512. Chinese spending inclusive of the duty falls from USD 21.59 to USD 12.36 per hundred. Vietnam's spending rises from USD 1.99 to USD 2.22. The exact fraction of expenditure released by China that flows to Vietnam is Vietnam's initial share divided by the combined initial share of the untaxed origins, approximately 2.53%. The remaining 97.47% goes to other suppliers. The calculation follows from subtracting initial spending from final spending for each untaxed source. Each difference is its initial expenditure times the same growth rate.

The Chinese exporter receives only USD 9.89 of the USD 12.36 spent by the buyer. The duty accounts for the other USD 2.47. Consequently the decline in Chinese customs receipts is larger than the amount reallocated among suppliers. Using customs values on one side of the comparison and buyer spending on the other would incorrectly count the tax as a transfer to a competing producer. A parallel distinction applies to purchasing power. To restore the original import aggregate at the new prices, the buyer would need an additional USD 3.78. The measured tax is collected on quantities chosen with the original nominal budget. Restoring purchasing power would itself alter quantities and the tax base.

An extreme case makes the restriction imposed by constant substitution especially clear. As the duty grows without bound, k approaches zero, and the largest possible proportional gain at unchanged competitor prices is a divided by one minus a. With the 2017 weights this ceiling is roughly 27.54%. It holds even when Chinese purchases disappear entirely because untaxed sources retain their relative proportions. The ceiling belongs to a model with unchanged preferences, supplier availability and spending. Historical growth above this percentage can arise through market expansion, changing relative prices among untaxed origins and new products, all of which the single shock holds fixed.

### 6.4 Initial exposure and substitution

Replacing the 2017 weights with 2019 and then 2024 weights lowers the benchmark percentage gain to 9.64% and 7.05%. China's smaller share reduces the amount of expenditure exposed to a new duty. Vietnam's own initial position moves in the opposite direction. Per hundred dollars the increases for Vietnam are approximately 0.234, 0.257 and 0.294 dollars respectively. The calibration with the smallest percentage response has the largest absolute gain. A supplier projecting incremental sales needs both the starting level of business and the percentage response.

Holding the 2017 weights fixed, increasing the elasticity from two to eight raises the gain from 4.51% to 20.57%. Over the same comparison the tariff take falls from USD 3.61 to USD 1.09 and the real bundle loss narrows from 4.32% to 2.64%. Greater substitutability allows buyers to avoid more of the taxed variety. It simultaneously enlarges the transfer of purchases to other origins, reduces the taxable base and limits the increase in the unit cost of the composite. These responses all come from the same price index. They cannot be independently selected as assumptions about the consequences of a given tariff.

The role of relative prices also emerges when Vietnam faces a 10% duty while China faces 25%. At unchanged producer costs and the benchmark elasticity, Vietnam's share of buyer spending falls to 1.68% and its customs receipts decline by 23.23%. Although the price of Vietnamese goods improves relative to Chinese goods, it worsens relative to all the remaining suppliers. The buyer additionally remits part of its Vietnamese expenditure as tax. A binary comparison of tariff rates would omit the largest group of available alternatives and overstate the amount reaching exporters.

### 6.5 A local measure of the capacity constraint

For a small change in the logarithm of the Chinese delivered price, Vietnamese demand at an unchanged own price increases in logs by the shock times the Chinese spending share times the substitution elasticity less one. Call this demand shift g. The absolute own-price elasticity of Vietnamese quantity demanded is e = σ − (σ − 1)sᵥ, where sᵥ is its current expenditure share. This expression includes the change in the price index caused by Vietnam's own price. At the benchmark weights e is about 3.94, slightly below the pairwise substitution elasticity of four.

If the log Vietnamese producer price increases by x, the first-order change in log demand is g − ex. The corresponding supply change is ηx. Equating them gives x = g/(e + η), a quantity response of ηg/(e + η) and a revenue response of (1 + η)g/(e + η). Since e exceeds one, a larger supply elasticity raises the local revenue response while reducing the increase in price. At η = e the quantity adjustment absorbs half of the initial demand shift in logs. The remaining half is offset by the movement along the demand curve. Unit supply elasticity has a separate meaning, namely equal contributions of price and quantity to log revenue.

This approximation describes a marginal policy change. Applying the starting Chinese weight throughout a large increase would exaggerate incremental exposure because buyers progressively leave the taxed source. At the benchmark the Chinese spending share falls from 21.59% to 12.36% in the fixed-price experiment. The derivative of log Vietnamese receipts with respect to the log Chinese price accordingly falls from about 0.648 to 0.371. The exact finite calculation in the [model specification](methods.md) incorporates that decline.

## 7. From export revenue to domestic value capture

The domestic value proxy multiplies Vietnamese customs value by an assumed local value-added fraction. Holding that fraction fixed makes the percentage gain identical to gross receipt growth. An improvement in local sourcing would instead change both the fraction and potentially the cost of production.

Evidence of spillovers would include supplier training, wage progression, technical assistance and productivity improvements among domestic firms. Tracking these outcomes alongside disbursements would clarify how investment affects local capabilities.

The World Bank identifies domestic supplier connections, skills, services and deeper integration as priorities for Vietnam. These priorities suggest linking customs records to enterprise surveys to trace purchases and employment along the supply chain. [World Bank's Viet Nam 2045 report](https://www.worldbank.org/en/country/vietnam/publication/viet-nam-2045-trading-up-in-a-changing-world)

### 7.1 Divergence between receipts and domestic value

A scale effect and a change in input content enter multiplicatively. Let R be final gross receipts divided by initial receipts and let the domestic fraction change from λ₀ to λ₁. Domestic value grows if λ₁ exceeds λ₀/R. Starting from an illustrative fraction of 50%, a gross gain of 11.78% permits the fraction to fall to about 44.73% before domestic value returns to its initial level. Under unit supply elasticity the corresponding boundary rises to about 47.79%. With receipts falling by 3.15% in the higher-cost case, the fraction must rise to approximately 51.63% just to maintain domestic value. The differences are economically important when new orders use a different mix of imported components.

A plant can increase its local purchasing share by buying from a domestic distributor that resells imported parts. Counting the entire invoice as domestic production would then overstate local content. Conversely, a component purchased domestically may embody engineering, testing and transport supplied by several local firms. Tracking the first supplier alone misses how value is distributed across them. A production account should record imported intermediates at each stage and consolidate purchases within the chain to avoid counting the same transaction twice. The illustrative fraction represents the result such an account would seek to measure.

### 7.2 Capacity investment and the duration of demand

For a proposed production line the relevant return is the discounted contribution from incremental orders after variable costs, maintenance and any displacement of existing sales. The fixed-capacity case illustrates why capital budgeting based on aggregate receipts can be misleading. All additional revenue there accrues on existing output. A new line would expand supply and could lower the clearing price on both old and new units. Valuing every additional unit at the earlier scarcity price overstates receipts if the producer or group of producers is large enough to affect that price.

The economic case for investment is stronger when equipment can serve several customers after a tariff differential closes. Specialized tooling may offer higher efficiency for a contracted order but lower resale value. These considerations motivate collecting contract length, minimum purchase commitments, equipment utilization and alternative uses alongside announced investment. In a plant panel the sequence from order confirmation to machine installation to sustained output would help distinguish expansion of productive capacity from a temporary increase in shifts. A rise in production per worker would still require decomposition into hours, capital intensity and product mix before drawing conclusions about technical efficiency.

## 8. SDG 17 and policy interpretation

The [United Nations targets](https://sdgs.un.org/goals/goal17) provide a framework for evaluating cooperation rather than a causal index estimated here. Target 17.10 concerns the multilateral trading system; 17.3 concerns financial resource mobilization; 17.6 and 17.9 address cooperation and capacity building. Target 17.5 specifically refers to investment-promotion regimes for least developed countries, so it should not be used as a generic Vietnam-specific FDI target.

The framework implies three assessment criteria. Market access should be predictable enough to support productive investment. New export activity should strengthen domestic supplier capabilities rather than depend indefinitely on a favorable tariff gap. Origin administration should distinguish genuine transformation from unsupported accusations and avoid unnecessary trade frictions.

Supplier development, worker skills, reliable infrastructure, diversified export markets, and transparent customs processes address these criteria. They are proposed priorities derived from the mechanisms and institutional evidence, not evaluated policy interventions. Environmental and distributional outcomes remain necessary parts of any subsequent assessment.

## 9. Limitations and a feasible empirical extension

Aggregate annual data do not identify tariff exposure, product-level substitution, domestic value added, firm relocation, or circumvention. The CES model assumes separability and constant substitution, treats the rest of the world as one origin, abstracts from pre-existing tariffs, and holds competing supply prices and investment fixed. The domestic-value fraction is exogenous; varying it does not model upgrading costs.

A stronger causal study would assemble U.S. HS-product-by-origin monthly imports, tariff-list implementation dates and exclusions, unit values, and Vietnamese production and input data. Product-level exposure could be compared across tariff rounds using event-time interactions and suitable origin/product/time controls. Pre-trend diagnostics, anticipation windows, product-code concordances, clustered uncertainty, and placebo outcomes would be necessary. Common untreated-origin assumptions are demanding because trade diversion itself affects comparison countries. This design is proposed and has not been executed.

### 9.1 Separating product exposure from general import demand

A useful panel would include every origin supplying each product before a tariff round and record subsequent zeros as well as positive shipments. For a product with a given change in the duty on China, the model predicts a larger initial response where China's pre-policy share is larger. Exposure can therefore be specified as the change in the logarithm of one plus the duty multiplied by that predetermined share. Reporting the two factors separately would reveal whether the result is driven by the schedule of duty changes or by persistent differences between products with high and low initial Chinese penetration.

Two comparisons answer complementary questions. Within Vietnam, products with high and low exposure can be compared over time, conditional on broad industry trends. That comparison may confound the shock with changing U.S. demand for particular products. Within the same product and month, Vietnam can instead be compared with other untaxed origins using product-by-month effects to absorb common demand. This second contrast removes a response shared by all untaxed origins. In fact the fixed-price CES experiment predicts exactly zero change in their relative expenditure shares, even as Vietnam gains in levels. A zero relative coefficient in the second design can therefore coexist with economically important diversion in the first.

This restriction provides a specific test of the simple model. For continuing relationships, compare the Vietnamese share of purchases from untaxed suppliers before and after the tariff. A persistent increase conditional on product and stable relative producer prices would suggest that the common elasticity or the fixed set of available suppliers misses an important margin. Investigating supplier entry, contract changes and capacity differences would then be more informative than adjusting the common elasticity to fit a single aggregate gain. Where product quantities are available, separate tests on unit values and volumes would help distinguish a change in the price of continuing varieties from a shift toward higher-quality goods.

Tracking goods across time requires a consistent classification. A code split can make one line appear to exit just as its successor enters. Aggregating to the smallest stable family, documenting exclusions and repeating the analysis on unchanged codes would reveal sensitivity to that choice. Policy timing should distinguish announcement, shipment and entry into customs. Increases before implementation could reflect accelerated delivery, so cumulative purchases over a wider interval are an important companion to monthly responses. These data requirements follow directly from the decisions made by buyers and plants.

## 10. Conclusion

Changing market share accounts for 68.30% of the 2017–2024 increase in U.S. imports from Vietnam. The earlier rise in share and the contraction in 2023 show why attributing this entire component to tariffs would require a much stronger historical counterfactual.

In the tariff experiment, allowing a unit supply elasticity reduces the revenue response from 11.78% to 4.62%, with only 2.28% more output. At fixed capacity the entire gain comes from prices. Assessing industrial upgrading therefore begins with matched product prices and quantities and extends to the domestic purchases and employment associated with new production.
