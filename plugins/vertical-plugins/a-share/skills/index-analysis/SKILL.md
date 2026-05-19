---
name: index-analysis
description: 对主要A股指数进行全面分析：上证综指、深证成指、沪深300、中证500、中证1000、科创50、创业板指。包括历史走势与技术指标（MA/MACD/RSI/布林带）、PE/PB估值百分位（1/3/5/10年）、成分股行业分布与权重、市场宽度分析。输出指数分析报告。
---

# A股指数分析

## 适用场景

- "沪深300分析"
- "中证500估值"
- "指数PE百分位"
- "科创50怎么样"
- "创业板指技术分析"
- "市场整体估值"
- 指数代码或名称 + "分析/估值/走势"

**不适用于：** 个股分析、行业板块分析（使用 `[[sector-overview]]`）

## 覆盖指数

| 指数名称 | 代码 | 成分股数 | 特点 | 主要用途 |
|----------|------|---------|------|----------|
| 上证综指 | 000001.SH | 全部上交所 | A股最广泛基准 | 市场整体走势参考 |
| 深证成指 | 399001.SZ | 500 | 深市核心 | 深市代表性指数 |
| 沪深300 | 000300.SH | 300 | **A股最重要基准** | 核心资产定价锚 |
| 中证500 | 000905.SH | 500 | 中盘股 | 中盘成长风格代表 |
| 中证1000 | 000852.SH | 1000 | 小盘股 | 小盘风格代表 |
| 科创50 | 000688.SH | 50 | 科创板 | 硬科技风向标 |
| 创业板指 | 399006.SZ | 100 | 创业板 | 新经济/成长风格 |

## 完整工作流

### 第1步：获取指数历史走势数据

```python
import akshare as ak
import pandas as pd
import numpy as np

# 1a. 指数日线数据
df = ak.stock_zh_index_daily_em(symbol="sh000300")
# 返回：日期(date)、开盘(open)、收盘(close)、最高(high)、
#       最低(low)、成交量(volume)、成交额(amount)

# 1b. 如需更多历史数据，指定日期范围
# 注：akshare通过网页抓取，数据量有限时可分段获取
```

### 第2步：获取指数估值数据

```python
# 2a. 中证指数公司的估值数据（最权威来源）
valuation = ak.stock_zh_index_value_csindex(symbol="000300")
# 返回：日期、市盈率(PE)、市净率(PB)、股息率、PE百分位、PB百分位

# 2b. 计算历史PE/PB百分位
# 如中证指数公司数据不足，可自行计算
pe_series = valuation["市盈率"]
current_pe = pe_series.iloc[-1]

for window_name, window_days in [("近1年", 250), ("近3年", 750),
                                   ("近5年", 1250), ("近10年", 2500)]:
    window_data = pe_series.tail(window_days)
    percentile = (window_data < current_pe).sum() / len(window_data) * 100
```

### 第3步：获取指数成分股

```python
# 3a. 指数成分股列表（含权重）
cons = ak.index_stock_cons(symbol="000300")
# 返回：成分股代码、名称、权重等

# 3b. 全市场行情（用于成分股行业分类）
all_stocks = ak.stock_zh_a_spot_em()
```

### 第4步：技术指标计算

#### 4a. 均线系统

```python
# 计算多周期移动平均线
close = df["close"]

ma5 = close.rolling(5).mean()     # 周线
ma20 = close.rolling(20).mean()   # 月线
ma60 = close.rolling(60).mean()   # 季线
ma120 = close.rolling(120).mean() # 半年线
ma250 = close.rolling(250).mean() # 年线

# 均线多头排列判断
bullish = (ma5 > ma20) & (ma20 > ma60) & (ma60 > ma120)
```

**均线分析要点：**
- MA5/MA20：短期趋势
- MA60：中期趋势（季线是A股重要技术位）
- MA120/MA250：长期趋势（半年线和年线是牛熊分界线）
- 均线多头排列（MA5>MA20>MA60>MA120>MA250）= 强势市场

#### 4b. MACD

```python
# MACD计算
ema12 = close.ewm(span=12).mean()
ema26 = close.ewm(span=26).mean()
dif = ema12 - ema26
dea = dif.ewm(span=9).mean()
macd_bar = 2 * (dif - dea)

# 信号判断：
# DIF上穿DEA = 金叉（买入信号）
# DIF下穿DEA = 死叉（卖出信号）
# MACD柱状图由绿转红 = 动能转多
```

#### 4c. RSI

```python
# RSI计算（14日）
delta = close.diff()
gain = delta.where(delta > 0, 0).rolling(14).mean()
loss = (-delta.where(delta < 0, 0)).rolling(14).mean()
rs = gain / loss
rsi14 = 100 - (100 / (1 + rs))

# RSI判断：
# RSI > 70：超买区域
# RSI < 30：超卖区域
# RSI背离 = 价格新高但RSI未新高 = 顶背离（看跌信号）
```

#### 4d. 布林带

```python
# 布林带计算（20日，2倍标准差）
ma20 = close.rolling(20).mean()
std20 = close.rolling(20).std()
upper_band = ma20 + 2 * std20
lower_band = ma20 - 2 * std20

# 布林带分析：
# 收盘价触及上轨：短期超买
# 收盘价触及下轨：短期超卖
# 布林带收窄后突破方向 = 后续趋势方向
```

### 第5步：PE/PB历史百分位分析

```python
# 5a. PE百分位表格
pe_data = valuation[["日期", "市盈率"]].copy()
pe_data["日期"] = pd.to_datetime(pe_data["日期"])

current_pe = pe_data["市盈率"].iloc[-1]

results = {}
for window_name, years in [("近1年", 1), ("近3年", 3),
                            ("近5年", 5), ("近10年", 10)]:
    cutoff = pe_data["日期"].max() - pd.DateOffset(years=years)
    window = pe_data[pe_data["日期"] >= cutoff]
    if len(window) > 0:
        results[window_name] = {
            "PE Min": window["市盈率"].min(),
            "PE 25th": window["市盈率"].quantile(0.25),
            "PE 中位数": window["市盈率"].median(),
            "PE 75th": window["市盈率"].quantile(0.75),
            "PE Max": window["市盈率"].max(),
            "PE 当前": current_pe,
            "百分位": (window["市盈率"] < current_pe).sum() / len(window) * 100
        }

# 5b. PB百分位（同样方法）
```

**输出表格：**

| 指标 | 近1年 | 近3年 | 近5年 | 近10年 |
|------|-------|-------|-------|--------|
| PE Min | | | | |
| PE 25th | | | | |
| PE 中位数 | | | | |
| PE 75th | | | | |
| PE Max | | | | |
| PE 当前 | | | | |
| **PE百分位** | | | | |
| PB Min | | | | |
| PB 25th | | | | |
| PB 中位数 | | | | |
| PB 75th | | | | |
| PB Max | | | | |
| PB 当前 | | | | |
| **PB百分位** | | | | |
| 股息率 | | | | |

### 第6步：成分股行业分布和权重

```python
# 6a. 获取成分股行业归属
cons = ak.index_stock_cons(symbol="000300")
all_stocks = ak.stock_zh_a_spot_em()

# 6b. 行业分布统计（申万一级）
# 需获取每个成分股的申万行业归属
industry_dist = cons.groupby("行业").agg({
    "权重": "sum",
    "代码": "count"
}).sort_values("权重", ascending=False)

# 6c. 前10大权重股
top10 = cons.nlargest(10, "权重")
```

**输出表格：**

| 行业 | 权重(%) | 成分股数量 | 主要代表 |
|------|---------|-----------|---------|
| 银行 | | | |
| 食品饮料 | | | |
| 非银金融 | | | |
| ... | | | |

**前10大权重股：**

| 排名 | 股票代码 | 股票名称 | 权重(%) |
|------|---------|---------|---------|
| 1 | | | |
| 2 | | | |
| ... | | | |

### 第7步：市场宽度分析

```python
# 7a. 成分股涨跌分布
cons_current = all_stocks[all_stocks["代码"].isin(cons["代码"])]
up_count = (cons_current["涨跌幅"] > 0).sum()
down_count = (cons_current["涨跌幅"] < 0).sum()
flat_count = (cons_current["涨跌幅"] == 0).sum()

# 7b. 高于/低于MA20的成分股比例
# 需获取每个成分股的MA20数据后计算
```

## 输出格式

### 指数分析报告

```
1. 指数概况（0.5页）
   - 指数名称、代码、当前点位
   - 日涨跌幅、周涨跌幅、月涨跌幅
   - 成分股数量、总市值

2. 走势分析（1-2页）
   - K线图（近1年，含MA5/20/60/250叠加）
   - MACD指标图
   - RSI指标图
   - 布林带图
   - 关键技术位标注（支撑/阻力）

3. 估值分析（1-2页）
   - PE/PB历史百分位表格
   - PE走势图（含百分位区域底色）
   - PB走势图
   - 股息率趋势

4. 成分股分析（1页）
   - 行业分布饼图
   - 前10大权重股表格
   - 成分股变动说明（如有近期调仓）

5. 市场宽度（0.5页）
   - 上涨/下跌家数
   - 高于MA20的比例
   - 涨停/跌停家数

6. 综合判断（0.5页）
   - 技术面结论
   - 估值面结论
   - 配置建议
```

## 数据获取汇总

| 数据项 | akshare函数 | 备注 |
|--------|------------|------|
| 指数日线 | `ak.stock_zh_index_daily_em()` | 沪深300用"sh000300" |
| 指数估值 | `ak.stock_zh_index_value_csindex()` | 中证指数公司权威数据 |
| 成分股 | `ak.index_stock_cons()` | 含权重信息 |
| 全市场行情 | `ak.stock_zh_a_spot_em()` | 成分股当前行情 |
| 行业列表 | `ak.stock_board_industry_name_em()` | 行业分类 |

## 注意事项

- 中证指数公司估值数据每日盘后更新，是PE/PB百分位最权威的数据源
- 指数成分股每半年调整一次（6月和12月），权重每日变动
- 估值百分位分析是A股指数分析的核心方法，技术分析为辅
- 上证综指因包含所有上交所股票，估值参考意义弱于沪深300
- 科创50和创业板指波动大，估值百分位历史较短，需谨慎解读
- 指数分析应结合宏观环境（`[[macro-dashboard]]`），尤其是货币政策和信用周期
- 不同指数代表不同风格，沪深300=大盘蓝筹、中证500=中盘、中证1000=小盘

## 相关技能

- `[[macro-dashboard]]`：宏观经济环境（政策对指数的影响）
- `[[dragon-tiger]]`：龙虎榜（市场微观情绪）
- `[[margin-trading]]`：融资融券（杠杆情绪指标）
- `[[comps-analysis]]`：可比公司分析（个股估值参考）
- `[[sector-overview]]`：行业板块分析（行业层面分析）
