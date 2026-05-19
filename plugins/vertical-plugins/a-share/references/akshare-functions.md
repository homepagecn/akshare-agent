# akshare 函数参考

> 本文件基于 akshare 最新版本。akshare 通过爬虫获取数据，函数签名可能随源网站变动而变化。使用前请确认 `pip install akshare --upgrade`。

## 通用说明

- 所有函数均返回 `pandas.DataFrame`，除非特别说明
- 东方财富(EM)数据源的函数后缀为 `_em`，新浪为 `_sina`，同花顺为 `_ths`
- 日期参数格式通常为 `"YYYYMMDD"`（字符串），部分接受 datetime
- 股票代码(symbol)格式因函数而异：纯数字(如 `"600519"`) 或带前缀(如 `"sh600519"`)
- 网络异常时函数可能抛出超时或解析错误，生产环境应加 try-except 和重试逻辑
- 大量请求可能被源站限流，建议请求间加适当延迟

---

## 1. 行情数据

### stock_zh_a_spot_em()

**功能**: 获取全市场 A 股实时行情快照（东方财富数据源）。

**返回**: DataFrame，每行一只股票，含以下字段：

| 字段 | 说明 |
|------|------|
| 序号 | 排名序号 |
| 代码 | 6位股票代码 |
| 名称 | 股票简称 |
| 最新价 | 当前最新成交价 |
| 涨跌幅 | 涨跌幅百分比 |
| 涨跌额 | 涨跌绝对金额 |
| 成交量 | 成交量（股） |
| 成交额 | 成交金额（元） |
| 振幅 | 振幅百分比 |
| 最高 | 当日最高价 |
| 最低 | 当日最低价 |
| 今开 | 当日开盘价 |
| 昨收 | 上一交易日收盘价 |
| 量比 | 量比 |
| 换手率 | 换手率百分比 |
| 市盈率-动态 | 动态市盈率(TTM) |
| 市净率 | 市净率(MRQ) |
| 总市值 | 总市值（元） |
| 流通市值 | 流通市值（元） |
| 涨速 | 涨速 |
| 5分钟涨跌 | 最近5分钟涨跌 |
| 60日涨跌幅 | 近60日涨跌幅 |
| 年初至今涨跌幅 | 年初至今涨跌幅 |

**参数**: 无参数

**示例**:

```python
import akshare as ak

# 获取全市场实时行情
df = ak.stock_zh_a_spot_em()

# 筛选涨幅前10
top_gainers = df.nlargest(10, '涨跌幅')[['代码', '名称', '最新价', '涨跌幅', '成交额']]

# 筛选成交额超过10亿的个股
active = df[df['成交额'] > 1e9][['代码', '名称', '涨跌幅', '成交额']]

# 按总市值排序
by_cap = df.sort_values('总市值', ascending=False).head(50)
```

**注意事项**:
- 盘前/盘后调用返回前一交易日收盘数据
- 停牌股票仍出现在列表中，最新价等于昨收，成交量为0
- 数据不含北交所股票（需单独获取）
- 返回数据量约5000行，不宜高频调用

---

### stock_zh_a_hist()

**功能**: 获取单只 A 股历史 K 线行情（东方财富数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 6位股票代码，如 `"600519"` |
| period | str | 否 | K线周期：`"daily"`(默认)/`"weekly"`/`"monthly"` |
| start_date | str | 否 | 起始日期 `"YYYYMMDD"`，如 `"20250101"` |
| end_date | str | 否 | 截止日期 `"YYYYMMDD"`，默认当天 |
| adjust | str | 否 | 复权方式：`"qfq"`(前复权)/`"hfq"`(后复权)/`""`(不复权，默认) |

**返回**: DataFrame，字段包括：

| 字段 | 说明 |
|------|------|
| 日期 | 交易日期 |
| 开盘 | 开盘价 |
| 收盘 | 收盘价 |
| 最高 | 最高价 |
| 最低 | 最低价 |
| 成交量 | 成交量（股） |
| 成交额 | 成交额（元） |
| 振幅 | 振幅百分比 |
| 涨跌幅 | 涨跌幅百分比 |
| 涨跌额 | 涨跌额（元） |
| 换手率 | 换手率百分比 |

**示例**:

```python
# 贵州茅台日K线（前复权）
df = ak.stock_zh_a_hist(
    symbol="600519",
    period="daily",
    start_date="20250101",
    end_date="20260519",
    adjust="qfq"
)

# 周K线
df_weekly = ak.stock_zh_a_hist(
    symbol="000858",
    period="weekly",
    adjust="qfq"
)

# 计算技术指标示例
df['MA20'] = df['收盘'].rolling(20).mean()
df['MA60'] = df['收盘'].rolling(60).mean()
```

**注意事项**:
- 前复权(`qfq`)用于技术分析，后复权(`hfq`)用于收益计算
- 不复权数据反映真实交易价格，但存在除权缺口
- start_date 若早于上市日期，自动从上市日开始
- 返回数据按日期升序排列

---

### stock_zh_index_spot_em()

**功能**: 获取主要指数实时行情快照。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 指数系列：`"上证系列指数"`/`"深证系列指数"`/`"指数系列"` |

**返回**: DataFrame，字段包括代码、名称、最新价、涨跌幅、成交额等。

**示例**:

```python
# 上证系列指数
df_sh = ak.stock_zh_index_spot_em(symbol="上证系列指数")

# 深证系列指数
df_sz = ak.stock_zh_index_spot_em(symbol="深证系列指数")

# 全部指数
df_all = ak.stock_zh_index_spot_em(symbol="指数系列")
```

---

### stock_zh_index_daily_em()

**功能**: 获取指数历史日线数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 指数代码，带前缀：`"sh000300"`(沪深300)、`"sh000001"`(上证指数)、`"sz399001"`(深证成指)、`"sz399006"`(创业板指)、`"sh000688"`(科创50)、`"sh000905"`(中证500)、`"sh000852"`(中证1000) |

**返回**: DataFrame，字段包括日期、开盘、收盘、最高、最低、成交量、成交额。

**示例**:

```python
# 沪深300历史日线
df = ak.stock_zh_index_daily_em(symbol="sh000300")

# 创业板指
df_cy = ak.stock_zh_index_daily_em(symbol="sz399006")

# 计算均线
df['MA250'] = df['收盘'].rolling(250).mean()  # 年线
```

**注意事项**:
- symbol 前缀规则：沪市 `sh`，深市 `sz`
- 数据起始日期较早（可追溯至指数基日）
- 不支持复权（指数本身不需要复权）

---

## 2. 财务数据

### stock_financial_report_sina()

**功能**: 获取三大财务报表数据（新浪数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| stock | str | 是 | 带市场前缀的代码：沪市 `"sh600519"`，深市 `"sz000858"` |
| symbol | str | 是 | 报表类型：`"利润表"`/`"资产负债表"`/`"现金流量表"` |

**返回**: DataFrame，列名为会计科目（中文），每行一个报告期。

**示例**:

```python
# 利润表
income = ak.stock_financial_report_sina(stock="sh600519", symbol="利润表")
# 关键字段：营业收入、营业成本、营业利润、利润总额、净利润、
#           归属于母公司所有者的净利润、少数股东损益

# 资产负债表
balance = ak.stock_financial_report_sina(stock="sh600519", symbol="资产负债表")
# 关键字段：货币资金、应收账款、存货、固定资产、短期借款、
#           长期借款、股本、资本公积、未分配利润、归属于母公司所有者权益合计

# 现金流量表
cashflow = ak.stock_financial_report_sina(stock="sh600519", symbol="现金流量表")
# 关键字段：经营活动产生的现金流量净额、投资活动产生的现金流量净额、
#           筹资活动产生的现金流量净额、现金及现金等价物净增加额
```

**注意事项**:
- 返回数据为**累计口径**（见 cas-accounting.md 的季报特点章节）
- 列名为中文会计科目名，不同公司科目可能略有差异
- 数据按报告期倒序排列
- 新浪数据更新可能有1-2天延迟

---

### stock_financial_analysis_indicator()

**功能**: 获取财务分析指标汇总（新浪数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 带前缀代码：`"sh600519"` |

**返回**: DataFrame，包含已计算好的财务比率。

**典型返回字段**:

| 字段 | 说明 |
|------|------|
| 净资产收益率(加权)(%) | 加权平均ROE |
| 净资产收益率(摊薄)(%) | 摊薄ROE |
| 毛利率(%) | 毛利率 |
| 净利率(%) | 净利率 |
| 资产负债率(%) | 资产负债率 |
| 流动比率 | 流动比率 |
| 速动比率 | 速动比率 |
| 每股收益(元) | 基本每股收益 |
| 每股净资产(元) | 每股净资产 |
| 每股经营现金流(元) | 每股经营现金流 |

**示例**:

```python
df = ak.stock_financial_analysis_indicator(symbol="sh600519")

# ROE趋势分析
roe_data = df[['报告日', '净资产收益率(加权)(%)']].dropna()
```

---

### stock_financial_abstract_ths()

**功能**: 获取财务摘要数据（同花顺数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 6位股票代码：`"600519"` |
| indicator | str | 否 | 指定摘要类别（按需查阅文档） |

**返回**: DataFrame，包含核心财务数据摘要。

**示例**:

```python
df = ak.stock_financial_abstract_ths(symbol="600519")
# 返回主要财务指标汇总，适合快速查看公司财务概况
```

**注意事项**:
- 数据来自同花顺，更新频率和新浪可能不同
- 适合用于快速财务概览，深度分析应使用 stock_financial_report_sina()

---

## 3. 市场结构数据

### stock_board_industry_name_em()

**功能**: 获取申万行业板块列表及实时行情。

**参数**: 无参数

**返回**: DataFrame，字段包括板块名称、板块代码、涨跌幅、成交额等。

**示例**:

```python
df = ak.stock_board_industry_name_em()

# 按涨跌幅排序
df_sorted = df.sort_values('涨跌幅', ascending=False)

# 获取行业列表
industries = df['板块名称'].tolist()
```

---

### stock_board_industry_cons_em()

**功能**: 获取指定行业板块的成分股列表。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 行业名称，如 `"白酒"`、`"银行"`、`"半导体"`，需与 stock_board_industry_name_em() 返回的板块名称一致 |

**返回**: DataFrame，每行一只成分股，含代码、名称、涨跌幅、市值等。

**示例**:

```python
# 白酒行业成分股
df = ak.stock_board_industry_cons_em(symbol="白酒")

# 银行行业成分股
banks = ak.stock_board_industry_cons_em(symbol="银行")
# 按总市值排序
banks_sorted = banks.sort_values('总市值', ascending=False)
```

**注意事项**:
- symbol 参数必须严格匹配行业名称，建议先从 stock_board_industry_name_em() 获取
- 成分股列表会随申万分类调整而变化

---

### stock_board_industry_summary_em()

**功能**: 获取全部行业板块汇总统计数据。

**参数**: 无参数

**返回**: DataFrame，包含各行业的总市值、平均PE、PB、涨跌幅等汇总数据。

**示例**:

```python
df = ak.stock_board_industry_summary_em()

# 筛选低估值行业
low_pe = df[df['市盈率'] < 15].sort_values('市盈率')
```

---

### stock_board_industry_hist_em()

**功能**: 获取行业板块历史K线数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 行业名称，如 `"白酒"` |
| period | str | 否 | K线周期：`"日k"`(默认)/`"周k"`/`"月k"` |
| start_date | str | 否 | 起始日期 `"YYYYMMDD"` |
| end_date | str | 否 | 截止日期 `"YYYYMMDD"` |

**返回**: DataFrame，含日期、开盘、收盘、最高、最低、成交量、成交额。

**示例**:

```python
# 白酒行业历史日K
df = ak.stock_board_industry_hist_em(
    symbol="白酒",
    period="日k",
    start_date="20250101",
    end_date="20260519"
)

# 银行行业周K
df_bank = ak.stock_board_industry_hist_em(
    symbol="银行",
    period="周k",
    start_date="20240101",
    end_date="20260519"
)
```

---

## 4. 资金流向

### stock_hsgt_north_net_flow_in_em()

**功能**: 获取北向资金（沪深港通）净流入数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 方向：`"北上"`(北向资金合计)/`"沪股通"`/`"深股通"` |

**返回**: DataFrame，字段包括日期、当日净流入金额、累计净流入等。

**示例**:

```python
# 北向资金合计净流入
df = ak.stock_hsgt_north_net_flow_in_em(symbol="北上")

# 沪股通单独
df_sh = ak.stock_hsgt_north_net_flow_in_em(symbol="沪股通")

# 深股通单独
df_sz = ak.stock_hsgt_north_net_flow_in_em(symbol="深股通")

# 近30日净流入趋势
recent = df.tail(30)
net_inflow = recent['当日净流入'].sum()
```

**注意事项**:
- 北向资金是A股市场重要的情绪指标
- 数据为日频
- 金额单位通常为亿元

---

### stock_individual_fund_flow()

**功能**: 获取个股资金流向明细。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| stock | str | 是 | 6位股票代码：`"600519"` |
| market | str | 是 | 市场标识：`"sh"`(沪市)/`"sz"`(深市) |

**返回**: DataFrame，含日期、主力净流入、超大单净流入、大单净流入、中单净流入、小单净流入等。

**示例**:

```python
# 贵州茅台资金流向
df = ak.stock_individual_fund_flow(stock="600519", market="sh")

# 宁德时代资金流向
df = ak.stock_individual_fund_flow(stock="300750", market="sz")

# 主力净流入趋势
df['主力净流入_ma5'] = df['主力净流入'].rolling(5).mean()
```

**注意事项**:
- 资金流向按委托单金额大小划分：超大单(>100万)、大单(20-100万)、中单(4-20万)、小单(<4万)
- 主力净流入 = 超大单净流入 + 大单净流入
- 数据可能存在统计口径差异，建议结合成交量综合判断

---

## 5. 特殊数据

### stock_zh_a_limit_up()

**功能**: 获取指定日期的涨停股票列表。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| date | str | 是 | 日期 `"YYYYMMDD"` |

**返回**: DataFrame，含股票代码、名称、涨停价、封板资金、首次封板时间、最后封板时间、炸板次数、连板数等。

**示例**:

```python
# 今日涨停
df = ak.stock_zh_a_limit_up(date="20260519")

# 连板股（连板数 >= 2）
multi_board = df[df['连板数'] >= 2].sort_values('连板数', ascending=False)

# 封板资金最大
strong = df.nlargest(10, '封板资金')
```

---

### stock_zh_a_limit_down()

**功能**: 获取指定日期的跌停股票列表。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| date | str | 是 | 日期 `"YYYYMMDD"` |

**返回**: DataFrame，含股票代码、名称、跌停价、封板资金等。字段结构与 stock_zh_a_limit_up() 类似。

**示例**:

```python
df = ak.stock_zh_a_limit_down(date="20260519")

# 涨跌停数量对比（市场情绪指标）
limit_up_count = len(ak.stock_zh_a_limit_up(date="20260519"))
limit_down_count = len(df)
sentiment = limit_up_count - limit_down_count
```

---

### stock_lhb_detail_em()

**功能**: 获取龙虎榜（交易所公开披露的大额交易信息）详情。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start_date | str | 是 | 起始日期 `"YYYYMMDD"` |
| end_date | str | 是 | 截止日期 `"YYYYMMDD"` |

**返回**: DataFrame，含股票代码、名称、上榜原因、买入金额、卖出金额、净买入、买入营业部、卖出营业部等。

**示例**:

```python
# 近5日龙虎榜
df = ak.stock_lhb_detail_em(
    start_date="20260514",
    end_date="20260519"
)

# 按净买入排序
df_sorted = df.sort_values('净买入', ascending=False)

# 机构专用席位
institutional = df[df['买入营业部'].str.contains('机构专用', na=False)]
```

**注意事项**:
- 龙虎榜数据披露规则：日涨跌幅偏离值达7%、日换手率达20%、连续涨跌停等触发上榜
- 营业部名称含"机构专用"表示机构专用席位
- 龙虎榜仅披露部分买卖信息，非完整交易数据

---

### stock_lhb_stock_statistic_em()

**功能**: 获取个股龙虎榜上榜统计数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 统计周期：`"近一月"`/`"近三月"`/`"近六月"`/`"近一年"` |

**返回**: DataFrame，含股票代码、名称、上榜次数、累计买入、累计卖出、净买入等。

**示例**:

```python
# 近一月龙虎榜统计
df = ak.stock_lhb_stock_statistic_em(symbol="近一月")

# 上榜次数最多的个股
hot_stocks = df.nlargest(20, '上榜次数')
```

---

## 6. 融资融券

### stock_margin_sse()

**功能**: 获取上交所融资融券汇总数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| start_date | str | 是 | 起始日期 `"YYYYMMDD"` |
| end_date | str | 是 | 截止日期 `"YYYYMMDD"` |

**返回**: DataFrame，含日期、融资余额、融资买入额、融券余额、融券卖出量、融资融券余额等。

**示例**:

```python
df = ak.stock_margin_sse(start_date="20260101", end_date="20260519")

# 融资余额趋势
df['融资余额_亿元'] = df['融资余额'] / 1e8
```

---

### stock_margin_szse()

**功能**: 获取深交所融资融券汇总数据。参数和返回结构同 stock_margin_sse()。

**示例**:

```python
df = ak.stock_margin_szse(start_date="20260101", end_date="20260519")
```

---

### stock_margin_detail_szse()

**功能**: 获取深市个股融资融券明细。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| date | str | 是 | 查询日期 `"YYYYMMDD"` |

**返回**: DataFrame，含证券代码、证券名称、融资买入额、融资余额、融券卖出量、融券余量等。

**示例**:

```python
df = ak.stock_margin_detail_szse(date="20260519")

# 融资余额前20
top_margin = df.nlargest(20, '融资余额')
```

**注意事项**:
- 仅返回深市数据，沪市个股明细需其他数据源
- 并非所有股票都是融资融券标的，只有标的股才有数据

---

## 7. 估值数据

### stock_pe_history()

**功能**: 获取个股历史市盈率(PE)数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 带前缀代码：`"sh600519"` |
| indicator | str | 否 | PE类型（按需查阅文档） |

**返回**: DataFrame，含日期、PE(TTM)等。

**示例**:

```python
df = ak.stock_pe_history(symbol="sh600519")

# 计算当前PE在历史中的百分位
current_pe = df['PE(TTM)'].iloc[-1]
percentile = (df['PE(TTM)'] < current_pe).sum() / len(df) * 100
```

---

### stock_pb_history()

**功能**: 获取个股历史市净率(PB)数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 带前缀代码：`"sh600519"` |
| indicator | str | 否 | PB类型（按需查阅文档） |

**返回**: DataFrame，含日期、PB等。

**示例**:

```python
df = ak.stock_pb_history(symbol="sh600519")

# 历史PB百分位
current_pb = df['PB'].iloc[-1]
percentile = (df['PB'] < current_pb).sum() / len(df) * 100

# 5年PB百分位
recent = df.tail(1250)  # 约5年交易日
pct_5y = (recent['PB'] < current_pb).sum() / len(recent) * 100
```

---

### stock_zh_index_value_csindex()

**功能**: 获取中证指数公司发布的指数估值数据（PE、PB、股息率及百分位）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 指数代码（不含前缀），如 `"000300"`(沪深300)、`"000905"`(中证500)、`"000852"`(中证1000) |

**返回**: DataFrame，含日期、指数代码、指数名称、PE、PB、股息率、PE百分位、PB百分位等。

**示例**:

```python
# 沪深300估值
df = ak.stock_zh_index_value_csindex(symbol="000300")

# 中证500估值
df_500 = ak.stock_zh_index_value_csindex(symbol="000905")

# 判断估值水平
latest = df.iloc[-1]
pe_pct = latest['PE百分位']
if pe_pct < 25:
    print("估值偏低")
elif pe_pct > 75:
    print("估值偏高")
else:
    print("估值合理")
```

**注意事项**:
- 数据来自中证指数有限公司，官方权威来源
- 百分位区间通常基于近10年数据
- 这是最便捷的指数估值查询方式

---

## 8. 宏观经济数据

### macro_china_gdp()

**功能**: 获取中国 GDP 数据（季度）。

**返回**: DataFrame，含日期、GDP（亿元）、GDP同比增长等。

**示例**:

```python
df = ak.macro_china_gdp()

# GDP同比增速趋势
gdp_growth = df[['日期', 'GDP同比增长']].dropna()
```

---

### macro_china_cpi()

**功能**: 获取居民消费价格指数(CPI)数据（月度）。

**返回**: DataFrame，含日期、CPI当月同比、CPI累计同比等。

**示例**:

```python
df = ak.macro_china_cpi()

# CPI同比走势
cpi_yoy = df[['月份', 'CPI当月同比']].dropna()
```

---

### macro_china_ppi()

**功能**: 获取工业生产者出厂价格指数(PPI)数据（月度）。

**返回**: DataFrame，含日期、PPI当月同比等。

**示例**:

```python
df = ak.macro_china_ppi()

# CPI-PPI剪刀差分析
cpi = ak.macro_china_cpi()
ppi = df
# 合并计算剪刀差...
```

---

### macro_china_pmi()

**功能**: 获取制造业采购经理指数(PMI)数据。

**返回**: DataFrame，含日期、制造业PMI、非制造业PMI等。通常包含统计局PMI和财新PMI。

**示例**:

```python
df = ak.macro_china_pmi()

# 制造业PMI走势（50为荣枯线）
pmi = df[['月份', '制造业-PMI']].dropna()
above_50 = (pmi['制造业-PMI'] >= 50).all()
```

**注意事项**:
- PMI > 50 表示制造业扩张，< 50 表示收缩
- 统计局PMI侧重大型企业，财新PMI侧重中小型企业
- PMI为月度环比指标

---

### macro_china_money_supply()

**功能**: 获取货币供应量数据（M0、M1、M2）。

**返回**: DataFrame，含日期、M0/M1/M2存量及同比增速等。

**示例**:

```python
df = ak.macro_china_money_supply()

# M2同比增速
m2_growth = df[['月份', 'M2-同比增长']].dropna()

# M1-M2剪刀差（反映资金活化程度）
df['M1_M2_scissors'] = df['M1-同比增长'].astype(float) - df['M2-同比增长'].astype(float)
```

**注意事项**:
- M1增速 > M2增速：资金活化，经济活跃
- M2增速 > M1增速：资金沉淀，经济偏弱
- 央行每月中旬公布上月数据

---

### macro_china_shrzgm()

**功能**: 获取社会融资规模增量数据（A股最重要的信贷流动性指标）。

**返回**: DataFrame，含日期、社会融资规模增量（亿元）及分项数据。

**示例**:

```python
df = ak.macro_china_shrzgm()

# 月度社融增量
monthly = df[['月份', '社会融资规模增量']].dropna()
```

**注意事项**:
- 社融数据每月公布，是A股最重要的宏观指标之一
- 社融超预期通常利好股市
- 关注新增人民币贷款、企业债券融资等分项
- 1月/3月/6月/9月通常为社融大月（季节性）

---

### macro_china_lpr()

**功能**: 获取贷款市场报价利率(LPR)历史数据。

**返回**: DataFrame，含日期、1年期LPR、5年期LPR。

**示例**:

```python
df = ak.macro_china_lpr()

# LPR走势
lpr_1y = df[['TRADE_DATE', 'LPR1Y']].dropna()
lpr_5y = df[['TRADE_DATE', 'LPR5Y']].dropna()
```

**注意事项**:
- LPR每月20日公布（遇节假日顺延）
- 1年期LPR影响企业贷款利率
- 5年期LPR影响房贷利率
- LPR下调通常利好股市（降低企业融资成本、刺激经济）

---

## 9. 其他数据

### stock_individual_info_em()

**功能**: 获取个股基本信息（东方财富数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 6位股票代码：`"600519"` |

**返回**: DataFrame，含公司全称、行业、上市日期、总股本、流通股本等基本信息。

**示例**:

```python
df = ak.stock_individual_info_em(symbol="600519")

# 提取关键信息
info_dict = dict(zip(df['item'], df['value']))
company_name = info_dict.get('公司名称', '')
industry = info_dict.get('行业', '')
list_date = info_dict.get('上市时间', '')
```

---

### stock_institute_hold()

**功能**: 获取机构持仓数据（季报披露）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 报告期：`"20242"`(2024年2季度)、`"20243"`(2024年3季度)等 |

**返回**: DataFrame，含机构名称、持股数量、持股比例、持股市值等。

**示例**:

```python
# 2024年Q2机构持仓
df = ak.stock_institute_hold(symbol="20242")

# 按持股比例排序
df_sorted = df.sort_values('持股比例', ascending=False)
```

**注意事项**:
- 数据来源于季报披露，有滞后性
- 机构类型包括：基金、QFII、社保、保险、券商等
- 仅披露前十大流通股东中的机构持仓

---

### stock_zh_a_st_em()

**功能**: 获取当前ST/*ST股票列表。

**参数**: 无参数

**返回**: DataFrame，含股票代码、名称、涨跌幅、最新价等。名称中包含"ST"或"*ST"标识。

**示例**:

```python
df = ak.stock_zh_a_st_em()

# *ST股票（退市风险警示）
risk_st = df[df['名称'].str.contains('\\*ST', na=False)]

# ST股票数量统计
st_count = len(df)
risk_count = len(risk_st)
```

**注意事项**:
- ST(Special Treatment): 连续两年亏损或其他风险情形
- *ST: 退市风险警示（连续三年亏损或触发其他退市条件）
- ST股票涨跌幅限制为 ±5%
- 投资ST股票风险极高

---

### stock_zh_a_gdhs()

**功能**: 获取股东户数数据（反映筹码集中度）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 范围：`"全部"`/`"沪市主板"`/`"深市主板"`/`"创业板"`/`"科创板"` |
| date | str | 否 | 指定日期 |

**返回**: DataFrame，含股票代码、名称、股东户数、较上期变化等。

**示例**:

```python
df = ak.stock_zh_a_gdhs(symbol="全部")

# 股东户数大幅减少（筹码集中）
df['变化率'] = df['较上期变化'].pct_change()
concentrating = df[df['较上期变化'] < -10]  # 减少10%以上
```

**注意事项**:
- 股东户数减少通常意味着筹码集中，可能是主力吸筹信号
- 股东户数增加通常意味着筹码分散，需警惕
- 数据更新频率为季度（跟随财报披露）

---

### stock_report_disclosure_date()

**功能**: 获取财报预约披露日期。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| stock | str | 是 | 6位股票代码：`"600519"` |

**返回**: DataFrame，含报告期、预约披露日期、实际披露日期、修改次数等。

**示例**:

```python
df = ak.stock_report_disclosure_date(stock="600519")

# 即将披露的财报
upcoming = df[df['实际披露日期'].isna()].sort_values('预约披露日期')
```

**注意事项**:
- 业绩好的公司倾向于提前披露，业绩差的可能推迟
- 披露日期变更超过2次需警惕
- 年报最晚4月30日，一季报最晚4月30日，半年报最晚8月31日，三季报最晚10月31日

---

### stock_restricted_release_queue_sina()

**功能**: 获取限售股解禁排队数据。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| stock | str | 是 | 带前缀代码：`"sh600519"` |

**返回**: DataFrame，含解禁日期、解禁数量、解禁市值、解禁类型等。

**示例**:

```python
df = ak.stock_restricted_release_queue_sina(stock="sh600519")

# 即将解禁的大额限售股
df['解禁日期'] = df['解禁日期'].astype(str)
upcoming = df[df['解禁日期'] > '20260519'].sort_values('解禁日期')

# 解禁市值超过10亿的
large_unlock = df[df['解禁市值'] > 1e9]
```

**注意事项**:
- 限售股解禁不等于减持，但增加可卖供给
- 解禁前后股价通常承压
- 关注首发原股东限售股解禁（通常解禁意愿较强）
- 定增解禁需关注定增参与方的浮盈/浮亏情况

---

### stock_fhps_em()

**功能**: 获取分红配送（送转股、派息）数据。

**参数**: 无参数（返回全市场分红数据）

**返回**: DataFrame，含股票代码、股票名称、分红方案、除权除息日、股权登记日、每股派息等。

**示例**:

```python
df = ak.stock_fhps_em()

# 筛选高股息股票
df['每股派息'] = df['每股派息(元)'].astype(float)
high_dividend = df[df['每股派息'] > 0.5].sort_values('每股派息', ascending=False)

# 某只股票的分红记录
stock_div = df[df['代码'] == '600519']
```

**注意事项**:
- 分红方案通常在年报中公布
- A股分红需扣红利税（持股超1年免税，1个月至1年扣10%，不足1个月扣20%）
- 高送转(每10股送转10股以上)曾经是A股热门炒作题材，近年监管趋严

---

### stock_rank_forecast_cninfo()

**功能**: 获取分析师盈利预测数据（巨潮资讯数据源）。

**参数**:

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | str | 是 | 6位股票代码：`"600519"` |
| indicator | str | 否 | 预测指标类别 |

**返回**: DataFrame，含研究机构、预测年份、预测净利润、预测EPS、评级等。

**示例**:

```python
df = ak.stock_rank_forecast_cninfo(symbol="600519")

# 分析师一致预期
if len(df) > 0:
    consensus_eps = df['预测EPS'].astype(float).mean()
    consensus_profit = df['预测净利润'].astype(float).mean()
```

**注意事项**:
- 分析师预测存在乐观偏差
- 覆盖分析师数量越多，一致预期越可靠
- 关注预测调整方向（上调/下调）

---

## 附录：常用数据源对照

| 后缀 | 数据源 | 稳定性 | 速度 |
|------|--------|--------|------|
| `_em` | 东方财富 | 较高 | 中等 |
| `_sina` | 新浪财经 | 中等 | 较快 |
| `_ths` | 同花顺 | 中等 | 中等 |
| `_csindex` | 中证指数公司 | 高 | 中等 |
| `_cninfo` | 巨潮资讯 | 高 | 较慢 |

## 附录：错误处理模板

```python
import akshare as ak
import time

def safe_get(func, max_retries=3, delay=1, **kwargs):
    """带重试的 akshare 调用封装"""
    for attempt in range(max_retries):
        try:
            df = func(**kwargs)
            return df
        except Exception as e:
            if attempt < max_retries - 1:
                time.sleep(delay * (attempt + 1))
            else:
                print(f"获取数据失败: {func.__name__}, 错误: {e}")
                return None

# 使用示例
df = safe_get(
    ak.stock_zh_a_hist,
    symbol="600519",
    period="daily",
    start_date="20250101",
    adjust="qfq"
)
if df is not None:
    print(df.head())
```
