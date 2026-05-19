---
description: 生成A股晨会纪要，涵盖指数行情、板块轮动、涨跌停分析、北向资金、个股异动及策略建议
argument-hint: ""
---

# A股晨会纪要

生成今日A股早盘简报。

加载 `morning-briefing` 技能，按以下流程执行：

1. 获取主要指数（上证综指、深证成指、沪深300、科创50、创业板指）开盘/最新数据 → `ak.stock_zh_index_spot_em()`
2. 涨跌幅前50个股 → `ak.stock_zh_a_spot_em()`
3. 北向资金净流入 → `ak.stock_hsgt_north_net_flow_in_em()`
4. 涨停/跌停股票 → `ak.stock_zh_a_limit_up()` / `ak.stock_zh_a_limit_down()`
5. 板块涨跌排行 → `ak.stock_board_industry_name_em()`
6. 隔夜外围市场概述
7. 生成结构化晨会纪要（指数概览 → 板块轮动 → 个股异动 → 北向资金 → 策略建议）
