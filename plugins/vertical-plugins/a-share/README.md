# A股 (A-Share) 垂直插件

A股市场垂直插件：投资研究、估值建模、并购交易、财富管理、合规风控、市场分析。集成 akshare 开源数据源。

## 安装

### 1. 安装数据源

```bash
pip install akshare>=1.14.0
```

akshare 通过网页抓取东方财富、新浪财经、巨潮信息网、中证指数公司等数据源。函数 API 可能在版本间变动，建议定期 `pip install akshare --upgrade`。

### 2. 启用插件

在 Claude Code 中将 `a-share` 插件添加到当前工作区。插件已在 `marketplace.json` 中注册，可直接从插件市场搜索"A股"安装。

## 使用方式

### 方式一：斜杠命令

在 Claude Code 对话中输入 `/a-share:命令名` 直接调用：

```
/a-share:morning-briefing                          # 今日晨会纪要
/a-share:earnings-analysis 600519 2025Q3           # 分析贵州茅台季报
/a-share:initiate-coverage 600519                  # 贵州茅台首次覆盖
/a-share:sector-overview 白酒                      # 白酒行业研究
/a-share:stock-screen PE<20 ROE>15 市值>100亿       # 多条件筛选股票
/a-share:dcf-valuation 000858                      # 五粮液DCF估值
/a-share:comps-analysis 300750                     # 宁德时代可比公司分析
/a-share:pb-analysis 银行                          # 银行板块市净率分析
/a-share:index-analysis 000300                     # 沪深300指数分析
/a-share:dragon-tiger 2026-05-19                   # 龙虎榜日报
/a-share:margin-trading 600519                     # 贵州茅台融资融券
/a-share:macro-dashboard                           # 宏观经济仪表盘
/a-share:thesis-tracker 300750                     # 宁德时代论点追踪
/a-share:catalyst-calendar 2026Q3                  # Q3催化剂日历
/a-share:merger-model 600028 收购 000301           # 并购模型
/a-share:buyer-list 某科技公司                      # 生成买方清单
/a-share:process-letter 意向书                      # 起草并购意向书
/a-share:deal-tracker                              # 交易追踪
/a-share:client-review 张三                         # 客户回顾材料
/a-share:portfolio-analysis 某账户                  # 持仓分析
/a-share:financial-plan 李四                        # 个人财务规划
/a-share:compliance-check 600519                   # 合规检查
/a-share:risk-screening 000001                     # 风险筛查
```

### 方式二：自然语言

直接用中文描述需求，插件会根据触发条件自动匹配对应技能：

| 你说的话 | 自动触发技能 |
|---------|------------|
| "帮我分析比亚迪的最新财报" | `earnings-analysis` |
| "沪深300现在估值高不高" | `index-analysis` |
| "找一些低估值高ROE的股票" | `stock-screen` |
| "宁德时代能买吗，写个首次覆盖" | `initiating-coverage` |
| "今天龙虎榜有什么看点" | `dragon-tiger` |
| "银行板块现在能不能买" | `pb-analysis` + `sector-overview` |
| "帮我看看这只股票有没有雷" | `risk-screening` |
| "生成今日晨会纪要" | `morning-briefing` |
| "帮我做个DCF" | `dcf-valuation` |
| "宏观经济现在什么情况" | `macro-dashboard` |

### 方式三：多技能组合

复杂任务可以组合多个技能，Claude 会按依赖顺序执行：

- "全面分析贵州茅台" → `risk-screening` → `earnings-analysis` → `dcf-valuation` → `comps-analysis`
- "我要做白酒行业投研" → `sector-overview` → `stock-screen` → 选定个股后 `initiating-coverage`
- "检查我的持仓有没有问题" → `portfolio-analysis` → `risk-screening` → `compliance-check`

## 数据说明

- akshare 提供的是**延迟数据**，非实时 tick 数据，适合研究和分析用途
- 实时交易决策请使用 Wind、同花顺 Choice 等专业终端
- 季报数据为**累计值**（Q1、H1、Q1-Q3、年度），单季度数据需自行计算（Q2 = H1 - Q1）
- 股票代码格式：6位数字，如 `600519`（上交所）、`000858`（深交所）、`300750`（创业板）、`688981`（科创板）

## 技能概览

### 投资研究 (7)
| 技能 | 说明 |
|------|------|
| `morning-briefing` | A股晨会纪要 |
| `earnings-analysis` | 季报/年报分析 |
| `initiating-coverage` | 首次覆盖报告（5任务工作流） |
| `sector-overview` | 行业研究（申万分类） |
| `stock-screen` | 股票筛选 |
| `thesis-tracker` | 投资论点追踪 |
| `catalyst-calendar` | 催化剂日历 |

### 估值建模 (3)
| 技能 | 说明 |
|------|------|
| `dcf-valuation` | DCF估值模型 |
| `comps-analysis` | 可比公司分析 |
| `pb-analysis` | 市净率分析 |

### 市场分析 (4)
| 技能 | 说明 |
|------|------|
| `index-analysis` | 指数分析 |
| `dragon-tiger` | 龙虎榜分析 |
| `margin-trading` | 融资融券分析 |
| `macro-dashboard` | 宏观经济仪表盘 |

### 并购交易 (4)
| 技能 | 说明 |
|------|------|
| `merger-model` | 并购模型 |
| `buyer-list` | 买方清单 |
| `process-letter` | 流程函件 |
| `deal-tracker` | 交易追踪 |

### 财富管理 (3)
| 技能 | 说明 |
|------|------|
| `client-review` | 客户回顾 |
| `portfolio-analysis` | 持仓分析 |
| `financial-plan` | 财务规划 |

### 合规风控 (2)
| 技能 | 说明 |
|------|------|
| `compliance-check` | 合规检查 |
| `risk-screening` | 风险筛查 |

## 参考文档

- `references/akshare-functions.md` — akshare API 函数参考
- `references/a-share-market-structure.md` — A股市场结构
- `references/cas-accounting.md` — 中国企业会计准则
- `references/valuation-methods-cn.md` — A股估值方法论

## MCP 配置

`.mcp.json` 配置了 akshare stdio MCP server。两种数据调用方式：

1. **MCP 模式**（推荐）：启动 `akshare_mcp_server` 后，Claude 通过 MCP 协议调用 akshare 函数
2. **Bash 备选**：当 MCP server 不可用时，技能通过 Bash 直接调用 `python -c "import akshare as ak; ..."`

## 参考文档

- `references/akshare-functions.md` — 40+ akshare API 函数详细说明
- `references/a-share-market-structure.md` — 交易所、板块、交易规则、指数体系
- `references/cas-accounting.md` — CAS vs US GAAP/IFRS 差异、A股特有指标
- `references/valuation-methods-cn.md` — DCF参数、P/B-ROE框架、行业倍数
