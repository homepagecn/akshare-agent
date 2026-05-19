---
name: pb-analysis
description: A股市净率(P/B)深度分析——银行、保险、重资产行业的核心估值工具。包括历史P/B百分位（1/3/5/10年）、P/B-ROE框架回归分析、行业对比、银行专项P/B vs ROE vs 不良率 vs 拨备矩阵，以及基于P/B百分位的隐含估值区间推算。
---

# A股市净率(P/B)深度分析

## 适用场景

- "XX公司P/B分析"
- "XX公司市净率分析"
- "银行估值分析"
- "金融股估值"
- "保险估值"
- "重资产行业估值"
- 股票代码 + "PB/市净率"

**不适用于：** 轻资产/科技行业（使用 `[[comps-analysis]]` 或 `[[dcf-valuation]]`）、纯相对估值对比（使用 `[[comps-analysis]]`）

## P/B在A股的特殊地位

P/B在A股的重要性高于西方市场，原因如下：

1. **金融行业占比高**：银行、保险、券商合计占A股权重约25-30%，P/B是金融股第一估值倍数
2. **国企/重资产企业多**：大量制造业、能源、基建类公司，账面价值参考意义大
3. **破净常态化**：A股银行股P/B长期低于1x是常态（不同于西方市场的"破净恐慌"）
4. **P/B历史百分位**是A股最常用的估值判断工具之一
5. **中特估政策**：2022年以来，国企P/B修复成为政策方向

## 完整工作流

### 第1步：获取历史P/B数据

```python
import akshare as ak
import pandas as pd
import numpy as np
from scipy import stats

# 1a. 个股历史P/B
pb_hist = ak.stock_pb_history(symbol="sh600519")
# 返回：日期、P/B值

# 1b. 个股历史PE（用于交叉参考）
pe_hist = ak.stock_pe_history(symbol="sh600519")
```

### 第2步：计算历史P/B百分位

```python
# 计算不同时间窗口的P/B百分位
current_pb = pb_hist["PB"].iloc[-1]  # 最新P/B

for window_name, window_days in [("近1年", 250), ("近3年", 750),
                                   ("近5年", 1250), ("近10年", 2500)]:
    window_data = pb_hist.tail(window_days)
    percentile = (window_data["PB"] < current_pb).sum() / len(window_data) * 100
    pb_min = window_data["PB"].min()
    pb_max = window_data["PB"].max()
    pb_median = window_data["PB"].median()
```

**输出表格格式：**

| 时间范围 | P/B Min | P/B Max | P/B 中位数 | P/B 当前 | 百分位 |
|----------|---------|---------|-----------|---------|--------|
| 近1年 | | | | | |
| 近3年 | | | | | |
| 近5年 | | | | | |
| 近10年 | | | | | |

**百分位解读标准：**
- P/B < 25th 百分位：估值偏低，可能存在安全边际
- P/B 25th-75th：估值合理区间
- P/B > 75th 百分位：估值偏高，需谨慎
- 注意：百分位分析不适用于基本面发生重大变化的公司

### 第3步：行业P/B对比

```python
# 3a. 行业汇总数据（含行业PE/PB中位数）
summary = ak.stock_board_industry_summary_em()
# 提取：行业名称、总市值、平均PE、平均PB

# 3b. 同行成分股
peers = ak.stock_board_industry_cons_em(symbol="银行")

# 3c. 全市场行情（获取同行PB）
all_stocks = ak.stock_zh_a_spot_em()
peer_codes = peers["代码"].tolist()
peer_data = all_stocks[all_stocks["代码"].isin(peer_codes)]
```

**行业对比输出：**

| 公司 | P/B | ROE(%) | 与行业P/B中位数偏离 | 偏离原因分析 |
|------|-----|--------|-------------------|-------------|
| 目标公司 | xxx | xxx | xxx% | |
| 行业中位数 | xxx | xxx | — | |
| 行业75th | xxx | | | |
| 行业25th | xxx | | | |

### 第4步：P/B-ROE框架分析

#### 4a. 理论基础

```
P/B = ROE × (1 - b) / (r - g)

其中：
  b = 留存比率 = 1 - 分红率
  r = 股权成本(Ke)
  g = 永续增长率 = ROE × b

简化为：
  合理P/B = ROE / (r - g) × (1 - b)

直觉：
  - 高ROE → 应配高P/B（高盈利能力支撑高估值）
  - 低ROE → 配低P/B（盈利能力不足以支撑高估值）
  - 偏离度 = 实际P/B - 理论P/B
    - P/B < 理论P/B → 可能低估
    - P/B > 理论P/B → 可能高估
```

#### 4b. 实证回归分析

```python
# 收集同行公司的ROE和P/B数据
roe_pb_data = pd.DataFrame({
    "公司": [...],
    "ROE": [...],  # 加权平均ROE
    "PB": [...]    # 当前P/B
})

# 线性回归
slope, intercept, r_value, p_value, std_err = stats.linregress(
    roe_pb_data["ROE"], roe_pb_data["PB"]
)

# 计算目标公司的理论P/B
theoretical_pb = slope * target_roe + intercept

# 计算偏离度
deviation = (actual_pb - theoretical_pb) / theoretical_pb * 100
```

#### 4c. P/B-ROE散点图

绘制同行P/B vs ROE散点图：
- X轴：ROE(%)
- Y轴：P/B
- 标注：同行公司名称
- 回归线：虚线
- 目标公司：红色高亮大圆点
- 合理P/B区间：回归线两侧±1标准差区域

### 第5步：隐含估值区间

基于P/B百分位和P/B-ROE框架推算合理价值区间：

```
方法1：历史P/B百分位法
  悲观估值 = P/B_25th × 每股净资产
  基准估值 = P/B_50th × 每股净资产
  乐观估值 = P/B_75th × 每股净资产

方法2：P/B-ROE回归法
  理论P/B = f(ROE)
  悲观ROE → 对应P/B → 估值
  基准ROE → 对应P/B → 估值
  乐观ROE → 对应P/B → 估值

方法3：行业P/B中位数法
  隐含股价 = 行业P/B中位数 × 每股净资产
  SOE折价调整（如适用）
```

**综合估值结论表：**

| 估值方法 | 悲观 | 基准 | 乐观 |
|----------|------|------|------|
| 历史P/B百分位法 | xxx | xxx | xxx |
| P/B-ROE回归法 | xxx | xxx | xxx |
| 行业P/B中位数法 | — | xxx | — |
| 综合合理区间 | xxx - xxx | | |

### 第6步：银行股专项分析

银行是A股P/B分析最核心的应用领域。以下为银行专项分析框架。

#### 6a. 银行P/B参考范围

| 类型 | P/B范围 | ROE范围 | 典型代表 |
|------|---------|---------|----------|
| 国有大行 | 0.4-0.7x | 10-13% | 工商银行、建设银行、农业银行 |
| 股份制银行 | 0.5-0.8x | 10-14% | 招商银行、兴业银行、平安银行 |
| 城商行 | 0.6-1.0x | 11-15% | 宁波银行、成都银行、杭州银行 |
| 农商行 | 0.5-0.9x | 9-13% | 常熟银行、渝农银行 |

**关键判断标准：**
- P/B > 1.0：通常被认为资产质量优异或成长性好（如招商银行）
- P/B 0.5-1.0：银行股正常估值区间
- P/B 0.3-0.5：需关注是否存在资产质量隐忧
- P/B < 0.3：市场定价严重悲观，可能存在错误定价或实质风险

#### 6b. P/B vs ROE vs 不良率 vs 拨备矩阵

```
          不良率 < 1%    不良率 1-1.5%    不良率 > 1.5%
ROE > 14%  P/B溢价+20%    P/B溢价+10%     P/B平价
ROE 11-14% P/B溢价+10%    P/B平价         P/B折价-10%
ROE < 11%  P/B平价        P/B折价-10%     P/B折价-20%

拨备覆盖率修正：
  拨备 > 300%：P/B上浮5%
  拨备 200-300%：中性
  拨备 < 200%：P/B下浮5%
  拨备 < 150%：P/B下浮10%
```

#### 6c. 银行P/B驱动因素分析

```
P/B溢价因素（高P/B银行共性）：
  ✓ ROE持续高于行业平均
  ✓ 不良率低于同业
  ✓ 拨备覆盖率充裕
  ✓ 零售业务占比高（零售银行享有溢价）
  ✓ 资产质量透明度高
  ✓ 分红率稳定

P/B折价因素（低P/B银行共性）：
  ✗ ROE持续低于行业平均
  ✗ 不良率上升或高于同业
  ✗ 表外资产/非标投资占比高
  ✗ 对公贷款集中度高（尤其房地产/地方平台）
  ✗ 净息差持续收窄
  ✗ 资本充足率接近监管红线
```

## 输出格式

### P/B分析报告

```
1. 执行摘要（1页）
   - 当前P/B及历史百分位
   - 与行业对比结论
   - 隐含估值区间

2. 历史P/B分析（1-2页）
   - 历史P/B走势图（含1/3/5/10年百分位线）
   - 百分位表格
   - P/B区间分布直方图

3. 行业对比（1页）
   - 同行P/B排名
   - 与行业P/B中位数偏离分析

4. P/B-ROE框架（1-2页）
   - P/B-ROE散点图（含回归线）
   - 目标公司位置分析
   - 偏离度解读

5. 隐含估值区间（1页）
   - 三种方法的估值结果
   - 综合合理价值区间

6. 银行专项（仅银行股）
   - P/B vs ROE vs 不良率矩阵
   - 拨备覆盖率分析
   - 资产质量评估
```

### Excel数据表

```
Sheet 1: 历史P/B数据（日度数据 + 百分位计算）
Sheet 2: 同行对比（经营指标 + P/B + ROE）
Sheet 3: P/B-ROE回归分析（回归参数 + 理论P/B计算）
Sheet 4: 隐含估值（三种方法 + 综合区间）
```

## 数据获取汇总

| 数据项 | akshare函数 | 用途 |
|--------|------------|------|
| 历史P/B | `ak.stock_pb_history()` | P/B百分位分析 |
| 历史PE | `ak.stock_pe_history()` | 交叉参考 |
| 全市场行情 | `ak.stock_zh_a_spot_em()` | 当前P/B |
| 行业汇总 | `ak.stock_board_industry_summary_em()` | 行业P/B中位数 |
| 同行公司 | `ak.stock_board_industry_cons_em()` | P/B-ROE回归数据 |
| 财务指标 | `ak.stock_financial_analysis_indicator()` | ROE、每股净资产 |
| 公司信息 | `ak.stock_individual_info_em()` | 基础信息 |
| 财务报表 | `ak.stock_financial_report_sina()` | 净资产、银行专项指标 |

## 注意事项

- P/B分析假设账面价值可靠，银行需关注贷款减值准备是否充分
- P/B-ROE回归要求样本量 >= 5家同行公司
- 百分位分析的历史窗口越长越稳定，但需剔除基本面重大变化
- 银行P/B受政策影响大（降准、LPR调整等），需结合宏观环境
- A股银行P/B长期低于1x是常态，不能简单以"破净"判断低估
- 保险行业应结合内含价值(EV)和P/EV倍数（P/B仅为辅助）
- 重资产行业P/B需考虑资产重估增值（如持有大量土地/房产）

## 相关技能

- `[[comps-analysis]]`：可比公司分析（P/B同行对比）
- `[[dcf-valuation]]`：DCF估值（终值P/B交叉验证）
- `[[earnings-analysis]]`：季报分析（ROE更新）
- `[[macro-dashboard]]`：宏观环境（利率政策影响P/B）
- `[[references/valuation-methods-cn]]`：A股估值方法论参考
