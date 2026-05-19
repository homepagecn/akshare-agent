---
description: 创建A股行业研究报告，基于申万行业分类，覆盖竞争格局、政策分析、估值百分位及重点公司对比
argument-hint: "[申万行业名称]"
---

# A股行业研究

为指定申万行业创建行业研究报告。

解析输入参数：
- **申万行业名称**：如 "白酒"、"银行"、"新能源汽车" 等

如果未提供行业名称，询问用户目标行业，或列出31个申万一级行业供选择。

加载 `sector-overview` 技能，执行以下工作流：

1. 获取行业列表及成分股 → `ak.stock_board_industry_name_em()` / `ak.stock_board_industry_cons_em()`
2. 行业汇总数据（PE/PB/市值）→ `ak.stock_board_industry_summary_em()`
3. 行业历史走势及估值百分位分析
4. 与沪深300对比（超额收益）
5. 竞争格局（CR3/CR5）和政策环境分析
6. 生成15-25页行业研究报告
