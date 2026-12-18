# 越南如何扩大在美国进口市场的份额

*贸易增长分解与三来源地 CES 模型下的关税情景分析*

[English](README.md) · [研究报告](docs/zh-CN/report.md) · [分析代码](src/trade_model.py)

2017—2024 年，美国自越南进口的商品总额从 464.8 亿美元增至 1,363.2 亿美元。按两期平均市场规模计算，越南市场份额上升 2.19 个百分点对应 613.6 亿美元，占增量的 **68.30%**。美国进口市场扩大对应其余 284.8 亿美元。

![2010—2024年美国自越南和中国进口的指数与份额：越南份额扩大，中国份额在2018年后下降。](figures/trade_reallocation.png)

## [进口增长分解](results/growth_decomposition.csv)

2010—2017 年，越南的份额已提高 1.21 个百分点。随后七年，份额增幅扩大到 2.19 个百分点，名义进口额的年复合增长率却从 17.68% 降至 16.62%。这两项指标的差异反映了美国整体进口需求的变化。

## [成本上涨多少会抵消关税优势？](results/scenario_grid.csv)

假设美国对中国商品征收 25% 的关税，买家可以转向越南，也可以选择其他供应国。三来源 CES 模型固定美国进口支出，采用 2017 年支出权重，替代弹性取 4。越南生产成本不变时，其对美出口额比零关税基准高 **11.78%**。成本上涨 **3.86%** 即可抵消这一优势，涨幅达到 5% 时，出口额反而比基准低 **3.15%**。

## 阅读路径

- [研究报告](docs/zh-CN/report.md)：研究问题、证据、解释、投资机制及国际合作含义。
- [方法与数学推导](docs/zh-CN/methods.md)：数据口径、增长分解、CES 配置、关税核算和成本阈值。
- [证据审计](docs/zh-CN/evidence-audit.md)：原材料中的数值冲突与缺乏依据的推论及其修正。
- [复现说明与数据字典](docs/zh-CN/reproducibility.md)：运行命令、输出定义及核验边界。
- [参考来源](references/references.zh-CN.md)：原始数据、理论、机构证据及相关实证研究。

## 分析材料

项目包含 **45 条国家（地区汇总）—年份观测**、**288 组参数化进口配置**，并在三个国内增加值比例假设下形成 **864 条情景记录**。四幅图均提供 PNG 和可编辑 SVG 版本。全部数值分析可使用归档数据离线运行。

| 目录 | 内容 |
|---|---|
| `data/raw/` | Census 年度表格提取及来源清单 |
| `config/scenarios.json` | 可修改、明确列示的参数假设 |
| `src/trade_model.py` | 仅依赖 Python 标准库的 CES 模型 |
| `scripts/` | 数据分析、绘图与核验脚本 |
| `results/` | 年度指标、增长分解、情景表、摘要与核验记录 |
| `figures/` | 历史数据图与示意性敏感性分析图 |
| `docs/en/`、`docs/zh-CN/` | 分开编排、结论一致的英文和中文文档 |

## 复现

已使用 Python 3.12 运行。在仓库根目录执行：

```sh
python -m venv .venv
# 按当前终端的要求激活虚拟环境。
python -m pip install -r requirements.txt
python scripts/reproduce.py
```

数值表格与模型测试仅使用标准库：

```sh
python scripts/analyze.py
python -m unittest discover -s tests -v
python scripts/validate.py
```

## 数据来源

美国人口普查局的年度序列覆盖 2010—2024 年，包含截至 2026 年 11 月 6 日已公布的修订。[数据核对说明](docs/zh-CN/evidence-audit.md)记录了原报告中数据差异的处理方法。估计关税对历史进口额的影响还需要各类商品实际面临的税率变化。
