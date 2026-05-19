# 任务4：图表生成 — 详细工作流

## 输出

25-35张PNG/JPG图表，打包为ZIP文件

**文件名**：`[公司名称]_图表包_[日期].zip`

**仅输出此1个ZIP文件，不得创建其他文档。**

ZIP文件内包含：
- 所有图表文件（chart_01_xxx.png 格式命名）
- chart_index.txt（图表清单索引）

## 前置条件

**任务1（公司研究）、任务2（财务建模）、任务3（估值分析）必须全部完成。**

验证清单：
```
- [ ] 任务1：公司研究文档存在？
- [ ] 任务2：财务模型Excel存在？
- [ ] 任务3：估值分析文档 + Excel估值Sheet存在？
- [ ] 可以获取外部市场数据？

如果任何一项未通过：停止并提示用户先完成缺失的任务。
```

## 图表清单（25-35张）

### A类：投资摘要图表（3-5张）

| 编号 | 图表名称 | 图表类型 | 数据来源 |
|------|----------|----------|----------|
| chart_01 | 股价与沪深300相对走势 | 双轴折线图 | 外部行情数据 |
| chart_02 | 投资论点可视化 | 信息图 | 任务1内容 |
| chart_03 | 收入按产品拆分（历史+预测） | 堆叠面积图 ⭐ | 任务2 Sheet1 |
| chart_04 | 收入按地区拆分（历史+预测） | 堆叠柱状图 ⭐ | 任务2 Sheet1 |

### B类：公司概览图表（5-7张）

| 编号 | 图表名称 | 图表类型 | 数据来源 |
|------|----------|----------|----------|
| chart_05 | 公司发展时间线 | 横向时间线图 | 任务1 |
| chart_06 | 股权结构穿透图 | 桑基图/树状图 | 任务1 |
| chart_07 | 管理层结构 | 组织架构图 | 任务1 |
| chart_08 | 产品矩阵 | 矩阵/气泡图 | 任务1 |
| chart_09 | 客户/市场细分 | 饼图+柱状图 | 任务1 |
| chart_10 | 行业规模与增速 | 柱状图+折线图 | 任务1 |

### C类：财务数据图表（8-10张）

| 编号 | 图表名称 | 图表类型 | 数据来源 |
|------|----------|----------|----------|
| chart_11 | 营业收入趋势（5年历史+5年预测） | 柱状图+折线图 | 任务2 Sheet2 |
| chart_12 | 归母净利润趋势 | 柱状图+折线图 | 任务2 Sheet2 |
| chart_13 | 毛利率/净利率趋势 | 双折线图 | 任务2 Sheet2 |
| chart_14 | 费用率趋势（四费拆分） | 堆叠面积图 | 任务2 Sheet2 |
| chart_15 | 经营现金流 vs 归母净利润 | 双轴折线图 | 任务2 Sheet3 |
| chart_16 | 资产负债率趋势 | 面积图 | 任务2 Sheet4 |
| chart_17 | ROE杜邦拆解 | 瀑布图 | 任务2指标计算 |
| chart_18 | 应收/存货周转天数 | 折线图 | 任务2指标计算 |
| chart_19 | 情景对比（悲观/基准/乐观） | 分组柱状图 | 任务2 Sheet5 |

### D类：A股特有图表（4-6张）— A股覆盖报告必须有

| 编号 | 图表名称 | 图表类型 | 数据来源 | 说明 |
|------|----------|----------|----------|------|
| chart_20 | 北向资金持股变化趋势 | 面积图+折线图 | akshare | 沪深港通持股比例变化 |
| chart_21 | 融资融券余额变化 | 双柱状图 | akshare | 融资买入/融券卖出 |
| chart_22 | 龙虎榜数据（如有） | 表格图 | akshare | 最近上榜记录 |
| chart_23 | 机构持仓变化 | 堆叠柱状图 | akshare | 公募/社保/QFII/险资 |
| chart_24 | 限售股解禁时间表 | 横向甘特图 | akshare | 未来12个月解禁节奏 |
| chart_25 | 股权质押比例变化 | 面积图 | akshare | 质押比例趋势 |

### E类：估值分析图表（4-6张）

| 编号 | 图表名称 | 图表类型 | 数据来源 |
|------|----------|----------|----------|
| chart_26 | DCF敏感性分析热力图 | 2维热力图 ⭐ | 任务3 DCF Sheet |
| chart_27 | DCF各年FCFF贡献 | 瀑布图 | 任务3 DCF Sheet |
| chart_28 | 可比公司PE/PB对比 | 分组柱状图 | 任务3可比公司Sheet |
| chart_29 | P/B vs ROE散点图（含同行） | 散点图+回归线 | 任务3 |
| chart_30 | 估值足球场图 ⭐ | 水平条形图 | 任务3估值汇总Sheet |
| chart_31 | PE历史百分位 | 折线图+阴影区间 | 任务3 |

## 4张必须图表（Mandatory Charts）

以下4张图表为A股首次覆盖报告**必须包含**的核心图表：

1. **chart_03**：收入按产品拆分（堆叠面积图）⭐
   - 展示公司收入结构和增长趋势
   - 包含5年历史 + 5年预测
   - 每个产品线用不同颜色区分

2. **chart_04**：收入按地区拆分（堆叠柱状图）⭐
   - 展示公司地域分布和扩张趋势
   - 包含5年历史 + 5年预测

3. **chart_26**：DCF敏感性分析热力图 ⭐
   - WACC vs 永续增长率的5×5矩阵
   - 颜色深浅表示估值高低
   - 标注当前股价对应的位置

4. **chart_30**：估值足球场图 ⭐
   - 水平条形图
   - 每种估值方法的估值区间
   - 垂直虚线标注当前股价

## 图表格式规范

### 通用规范
- **分辨率**：300 DPI（打印质量）
- **尺寸**：16:9（1920×1080 px）或 4:3（1440×1080 px）
- **格式**：PNG（优先）或 JPG
- **中文字体**：SimHei（黑体）或 Microsoft YaHei（微软雅黑）
- **标题**：每张图必须有中文标题
- **数据来源**：每张图底部标注数据来源

### 配色规范（国内券商研报风格）
- **主色系**：蓝色系（#1E3A8A, #2563EB, #60A5FA）
- **辅助色**：灰色系（#6B7280, #9CA3AF, #D1D5DB）
- **强调色**：红色(#EF4444)、绿色(#22C55E)
- **背景**：白色或浅灰色(#F9FAFB)

### 特殊规范
- **A股红色=涨、绿色=跌**（与国际惯例相反）
- 图表标题中文，坐标轴标签中文
- 图例清晰，位置不遮挡数据

## Python绘图参考

```python
import matplotlib.pyplot as plt
import matplotlib
import numpy as np

# 设置中文字体
matplotlib.rcParams['font.sans-serif'] = ['SimHei']
matplotlib.rcParams['axes.unicode_minus'] = False

# 设置券商风格
plt.style.use('seaborn-v0_8-whitegrid')

# 示例：收入趋势图
fig, ax1 = plt.subplots(figsize=(12, 6), dpi=300)

# 柱状图：营业收入
years = ['FY-4', 'FY-3', 'FY-2', 'FY-1', 'FY0', 'FY+1E', ...]
revenue = [...]
ax1.bar(years, revenue, color='#2563EB', alpha=0.7, label='营业收入(亿)')

# 折线图：同比增速
ax2 = ax1.twinx()
growth = [...]
ax2.plot(years, growth, color='#EF4444', marker='o', label='同比增速(%)')

# 标注
ax1.set_title('[公司名称] 营业收入及增速', fontsize=14, fontweight='bold')
ax1.set_ylabel('营业收入(亿元)', fontsize=11)
ax2.set_ylabel('同比增速(%)', fontsize=11)

# 数据来源
fig.text(0.5, 0.01, '数据来源：公司财报、akshare', ha='center', fontsize=9, color='gray')

plt.tight_layout()
plt.savefig('chart_11_revenue_trend.png', dpi=300, bbox_inches='tight')
```

## 图表索引文件

ZIP包内必须包含 `chart_index.txt`，格式如下：

```
[公司名称] 首次覆盖报告 — 图表索引
生成日期：[YYYY-MM-DD]

A类：投资摘要（4张）
chart_01_stock_relative_performance.png — 股价与沪深300相对走势
chart_02_investment_thesis.png — 投资论点可视化
chart_03_revenue_by_product.png — 收入按产品拆分 ⭐
chart_04_revenue_by_region.png — 收入按地区拆分 ⭐

B类：公司概览（6张）
chart_05_company_timeline.png — 公司发展时间线
...

C类：财务数据（9张）
...

D类：A股特有图表（6张）
chart_20_northbound_holding.png — 北向资金持股变化
chart_21_margin_trading.png — 融资融券余额变化
...

E类：估值分析（6张）
chart_26_dcf_sensitivity.png — DCF敏感性热力图 ⭐
...

总计：XX张图表
必须图表：4张（chart_03, chart_04, chart_26, chart_30）
```

## 质量检查

- [ ] 图表总数达到25张（最低要求）
- [ ] 4张必须图表（chart_03, 04, 26, 30）全部存在
- [ ] A股特有图表至少4张（chart_20-25）
- [ ] 所有图表300 DPI分辨率
- [ ] 中文标题和标签
- [ ] 数据来源标注
- [ ] A股涨跌颜色规范（红涨绿跌）
- [ ] 图表索引文件已创建
- [ ] ZIP包已打包完成

参考 `[[akshare-functions]]` 获取北向资金、融资融券等A股特有数据接口。
