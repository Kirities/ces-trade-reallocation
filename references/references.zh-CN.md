# 参考来源与核验说明

[English](references.md)

1. **美国人口普查局（U.S. Census Bureau）**：[越南年度商品贸易表](https://www.census.gov/foreign-trade/balance/c5520.html)。2026 年 11 月 6 日提取 2010—2024 年 TOTAL 行，归档于 `data/raw/`。
2. **美国人口普查局**：[中国年度商品贸易表](https://www.census.gov/foreign-trade/balance/c5700.html)。使用相同窗口与提取批次。
3. **美国人口普查局**：[全球非季调年度商品贸易表](https://www.census.gov/foreign-trade/balance/c0015.html)。用于进口份额分母，范围仅包括商品。
4. **美国贸易代表办公室（USTR）**：[中国第 301 条关税行动与豁免档案](https://ustr.gov/issue-areas/enforcement/section-301-investigations/tariff-actions)。支持政策背景，未据此构建产品层面税率序列。
5. **Choi, Bo-Young；Nguyen, Thuy Linh（2023）**：Trade diversion effects of the US-China trade war on Vietnam，*Pacific Economic Review*，28(4)，570—588。[DOI](https://doi.org/10.1111/1468-0106.12435)。通过出版机构及[作者所属大学记录](https://research.knu.ac.kr/en/publications/trade-diversion-effects-of-the-uschina-trade-war-on-vietnam/)核对元数据和摘要，没有复制全文中的估计系数。
6. **Dang, Alicia；Krishna, Kala；Zhao, Yingyan（2023）**：Winners and Losers from the U.S.-China Trade War，NBER 工作论文 31922。[DOI](https://doi.org/10.3386/w31922)；[NBER 记录](https://www.nber.org/papers/w31922)。用于摘要层面的相关研究定位，没有声称完成复刻。
7. **Armington, Paul S.（1969）**：A Theory of Demand for Products Distinguished by Place of Production，*IMF Staff Papers*，16(1)，159—178。[IMF 记录](https://www.elibrary.imf.org/view/journals/024/1969/001/article-A007-en.xml)。来源差异化思想用于模型动机，实际实现的标准化和公式在方法文档中明确推导。
8. **世界银行（2024）**：Viet Nam 2045: Trading Up in a Changing World—Pathways to a High-Income Future。[报告页面](https://www.worldbank.org/en/country/vietnam/publication/viet-nam-2045-trading-up-in-a-changing-world)。用于定性升级优先方向，没有提取新的企业层面估计。
9. **联合国经济和社会事务部**：[可持续发展目标 17 官方目标](https://sdgs.un.org/goals/goal17)。用于规范性合作框架，并非所估计的结果指标。
10. **格罗宁根增长与发展中心**：[Penn World Table 10.01 官方发布页面](https://www.rug.nl/ggdc/productivity/pwt/pwt-releases/pwt1001?lang=en)。为撤下的资本存量比较提供核验起点，未在数值分析中使用 PWT 数据。

链接和元数据于 2026 年 11 月 6 日核对。核验深度如上所述，摘要访问不被写成全文审阅。参考来源保留真实外部研究归属，不延续原 PDF 中缺乏支持的论断。

## 2026 年 12 月 18—19 日复核

逐年读取第 1–3 项官方 HTML 表的 TOTAL 行，按伙伴和年份匹配 2010–2024 年的出口、进口与差额。越南、中国和世界各 45 个数值，合计 135 个，均与[存档](../data/raw/census_annual_extract.csv)一致，精度为 10 万美元。差额直接取自官方表，分项四舍五入可能使手算结果略有出入。原报告留存文本中的 114.3、136.5011 和 136.6 十亿美元无法还原到同一版次，复核仅确认当前表值，未重新取得原 PDF 或更早的网页快照。

第 4 项列出关税行动，不能据此推算情景中的统一税率。第 5、6 项以 Crossref 记录及高校、NBER 摘要核对研究范围，第 7 项按 IMF 摘要与当期目录核对来源地差异化假设。三者均未提供本文的情景参数。第 8 项的升级建议见[世界银行发布说明](https://www.worldbank.org/en/news/press-release/2024/11/21/world-bank-report-outlines-path-to-high-income-for-viet-nam-through-higher-value-trade-and-economic-reforms)。第 9 项的 17.5 专指最不发达国家。第 10 项覆盖 1950–2019 年，不能直接支持 2021 年的资本存量数值。
