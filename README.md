# A股智能投研助手

基于 [akshare](https://github.com/akfamily/akshare) 开源数据源的 A股垂直投研插件，运行于 [Claude Code](https://claude.com/code)。覆盖投资研究、估值建模、并购交易、财富管理、合规风控、市场分析六大领域，提供 23 个专业技能。

> **免责声明**：本工具不构成任何投资、法律、税务或会计建议。所有输出均为分析师工作草稿，供合格专业人士审阅。使用者有责任验证输出内容的准确性，并确保遵守适用的法律法规。

## 快速开始

### 安装

```bash
# 安装数据源
pip install akshare>=1.14.0

# 添加插件市场
claude plugin marketplace add homepagecn/akshare-agent

# 安装A股插件
claude plugin install a-share@claude-for-financial-services
```

### 使用

安装后即可在 Claude Code 中使用：

**斜杠命令** — 输入 `/a-share:命令名` 调用：

```
/a-share:morning-briefing                    # 今日晨会纪要
/a-share:earnings-analysis 600519 2025Q3     # 分析贵州茅台季报
/a-share:dcf-valuation 000858                # 五粮液DCF估值
/a-share:stock-screen PE<20 ROE>15 市值>100亿 # 多条件筛选
/a-share:dragon-tiger 2026-05-19             # 龙虎榜日报
/a-share:macro-dashboard                     # 宏观经济仪表盘
```

**自然语言** — 直接描述需求，自动匹配技能：

```
"帮我分析比亚迪的最新财报"     → 季报分析
"沪深300现在估值高不高"        → 指数分析
"找一些低估值高ROE的股票"      → 股票筛选
"宁德时代能买吗，写个首次覆盖"  → 首次覆盖报告
"今天龙虎榜有什么看点"         → 龙虎榜分析
"帮我看看这只股票有没有雷"     → 风险筛查
```

## 功能概览

### 投资研究（7项技能）

| 技能 | 说明 |
|------|------|
| 晨会纪要 | 每日早盘分析、涨跌停、北向资金、板块轮动 |
| 季报分析 | CAS格式财报解读、归母/扣非净利润、单季转换 |
| 首次覆盖 | 5任务工作流：公司研究→建模→估值→图表→报告 |
| 行业研究 | 基于申万行业分类的行业分析、政策驱动 |
| 股票筛选 | 估值/成长/质量/市值/股息/北向资金多维度筛选 |
| 论点追踪 | 投资论点动态追踪、机构持仓、龙虎榜信号 |
| 催化剂日历 | 限售股解禁、财报窗口、政策会议 |

### 估值建模（3项技能）

| 技能 | 说明 |
|------|------|
| DCF估值 | 中国国债无风险利率、沪深300 beta、WACC 8-15%、5×5敏感性表 |
| 可比公司 | 申万同行、P/B为核心倍数、SOE折价、行业特异指标 |
| 市净率分析 | P/B-ROE框架、历史百分位、银行/金融估值专用 |

### 市场分析（4项技能）

| 技能 | 说明 |
|------|------|
| 指数分析 | 沪深300/中证500/科创50等、PE/PB百分位、技术指标 |
| 龙虎榜 | A股独有：游资/机构席位追踪、大额交易分析 |
| 融资融券 | 多空余额趋势、市场情绪指标、标的股分析 |
| 宏观仪表盘 | GDP/CPI/PPI/PMI/社融/M2/LPR、经济周期定位 |

### 并购交易（4项技能）

| 技能 | 说明 |
|------|------|
| 并购模型 | 证监会审批流程、增厚/稀释分析、业绩对赌 |
| 买方清单 | 国企整合候选、QFII/PE买方分类 |
| 流程函件 | 意向书/投标文件/中国并购惯例用语 |
| 交易追踪 | 证监会并购委审批、公告披露时间线 |

### 财富管理（3项技能）

| 技能 | 说明 |
|------|------|
| 客户回顾 | 沪深300基准、打新额度追踪、再平衡建议 |
| 持仓分析 | 板块配置、风格分析、因子暴露 |
| 财务规划 | 公募基金/银行理财/信托/个人养老金、A股免税政策 |

### 合规风控（2项技能）

| 技能 | 说明 |
|------|------|
| 合规检查 | 证监会法规、QFII额度、负面清单 |
| 风险筛查 | ST/退市预警、股权质押风险、财务造假信号 |

## A股特色功能

本插件针对A股市场特性进行了深度适配，区别于通用金融工具：

| 特性 | 说明 |
|------|------|
| 申万行业分类 | 使用申万一级/二级/三级行业分类体系（非GICS） |
| 北向资金 | 沪深港通北向资金流向追踪，A股重要情绪指标 |
| 龙虎榜 | A股独有的大额交易披露数据，追踪游资和机构席位 |
| 涨跌停分析 | 主板±10%、科创板/创业板±20%、ST±5%涨跌停板 |
| 融资融券 | 两融余额和标的股分析，A股独有的市场情绪指标 |
| 限售股解禁 | IPO/定增/股权激励限售股解禁日历，重要催化剂 |
| P/B-ROE框架 | A股银行/金融股标准估值框架 |
| ST/退市预警 | 特别处理和退市风险标识追踪 |
| 股权质押 | 控股股东质押比例预警，A股独有风险因素 |
| CAS会计准则 | 中国企业会计准则格式，归母/扣非净利润 |
| 社融/M2/LPR | 中国独有的宏观指标体系 |
| T+1交易规则 | 次日交收制度对策略和风控的影响 |

## 数据源

使用 [akshare](https://github.com/akfamily/akshare) 开源 Python 库，数据来源包括：

- **东方财富** — 行情、板块、融资融券
- **新浪财经** — 财务报表、历史行情
- **同花顺** — 财务摘要、估值数据
- **巨潮信息网** — 公告、财报披露日期
- **中证指数公司** — 指数估值（PE/PB）

> akshare 提供延迟数据，适合研究和分析。实时交易请使用 Wind、同花顺 Choice 等专业终端。

## 参考文档

| 文档 | 内容 |
|------|------|
| [akshare函数参考](plugins/vertical-plugins/a-share/references/akshare-functions.md) | 40+ akshare API 函数详细说明 |
| [A股市场结构](plugins/vertical-plugins/a-share/references/a-share-market-structure.md) | 交易所、板块、交易规则、指数体系、申万行业 |
| [中国会计准则](plugins/vertical-plugins/a-share/references/cas-accounting.md) | CAS与US GAAP/IFRS差异、A股特有指标、财务比率 |
| [A股估值方法](plugins/vertical-plugins/a-share/references/valuation-methods-cn.md) | DCF参数、P/B-ROE框架、行业适用倍数 |

## 仓库结构

```
plugins/
  vertical-plugins/
    a-share/                    # A股垂直插件
      .claude-plugin/plugin.json  # 插件元数据
      .mcp.json                   # akshare MCP server 配置
      commands/                   # 23个斜杠命令
      skills/                     # 23个专业技能
      references/                 # 4个参考文档
    financial-analysis/          # 核心金融建模（西方市场）
    equity-research/             # 股权研究
    investment-banking/          # 投资银行
    private-equity/              # 私募股权
    wealth-management/           # 财富管理
    fund-admin/                  # 基金运营
    operations/                  # 运营/KYC
  agent-plugins/                 # 命名Agent
  partner-built/                 # 合作伙伴插件（LSEG、S&P Global）
managed-agent-cookbooks/         # Claude Managed Agent 模板
scripts/                         # 部署和验证脚本
```

## 开发

```bash
# 验证插件完整性
python3 scripts/check.py

# 同步技能到Agent插件
python3 scripts/sync-agent-skills.py
```

## 许可证

[Apache License 2.0](./LICENSE)
