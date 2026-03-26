# TRADINGVIEW PINE CODING

一个用于整理 TradingView Pine Script 指标源码、逻辑解释和索引文档的仓库。

这个仓库当前更偏向“指标资料库 + 学习笔记库”：

- `指标/Markdown/` 中保存 Markdown 格式的原始指标脚本
- `指标/Pine/` 中保存可直接复制到 TradingView 的 `.pine` 文件
- `指标逻辑解释/` 中保存逐个指标的逻辑说明
- `指标说明索引.md` 用于把原始脚本和解释文档对应起来

## 目录结构

```text
TRADINGVIEW PINE CODING/
├─ 指标/
│  ├─ Markdown/
│  └─ Pine/
├─ 指标逻辑解释/
├─ 指标说明索引.md
├─ README.md
└─ 表格.base
```

## 使用方式

如果你只是想查看指标：

1. 打开 [指标](./指标) 目录
2. 查看 [Markdown](./指标/Markdown) 里的 `.md` 文件，适合阅读和整理
3. 复制 [Pine](./指标/Pine) 里的 `.pine` 文件，适合直接粘贴到 TradingView

如果你想快速理解指标逻辑：

1. 先打开 [指标说明索引.md](./指标说明索引.md)
2. 按类别找到目标指标
3. 点击跳转到对应的“逻辑解释”文件

如果你在 Obsidian 中使用这个仓库：

- 推荐先看 `指标说明索引.md`
- 再从索引跳到原始指标或逻辑解释

## 当前已整理内容

### MACD类

- 肥猫MACD XD修改 (MTF)
- 多级别MACD共振指标

### ZigZag / 摆动结构类

- ZigZag 拐点支撑压力线
- ZigZag with Multiple Time Levels + Swing HighLow + Triple Zig Zag

### 趋势系统类

- QQE MOD全中文高级看板与均线系统
- QQE Matrix Ichimoku Pro
- 全能趋势监控系统

### 支撑阻力类

- 支撑阻力综合指标

### 供需 / SMC / 结构交易类

- smc
- 供需区间

### 成交量 / 清算 / 市场行为类

- VP
- Liquidation Analysis Suite

### 振荡器类

- 振荡器

### 策略类

- 连续双K线策略 (增强版+EMA趋势过滤)

## 当前进度

- 原始指标文件：15 个
- 已完成逻辑解释：14 个
- 已建立分类索引：1 份

尚未补充逻辑解释的文件：

- [综合技清算水平.md](./指标/Markdown/综合技清算水平.md)

## 说明

- 本仓库中的“逻辑解释”以源码实际实现为基础，重点解释计算逻辑、信号条件和图表展示含义。
- 这些说明更适合用来学习和整理思路，不应直接视为投资建议。

## 快速入口

- [指标说明索引.md](./指标说明索引.md)
- [指标](./指标)
- [指标/Markdown](./指标/Markdown)
- [指标/Pine](./指标/Pine)
- [指标逻辑解释](./指标逻辑解释)
