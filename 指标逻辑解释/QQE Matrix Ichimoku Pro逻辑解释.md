# QQE Matrix Ichimoku Pro逻辑解释

## 1. 指标用途

这个脚本把两套趋势系统叠在同一张主图里：

- QQE 趋势主线
- Ichimoku 云图系统
- 额外 3 组 QQE 多周期投影

所以它不是单一信号指标，而是一个“QQE 趋势 + 一目均衡结构”的组合面板。

## 2. 总体结构

脚本大致分成 4 块：

- Ichimoku 计算与信号
- QQE 主逻辑
- QQE 多周期叠加
- 图表样式、标签、面板和警报

另外还有一个很重要的全局开关：

- `isMini`

开启后只保留核心线条，很多装饰都会被强制隐藏。

## 3. Ichimoku 怎么算

脚本先定义了一个 `donchian(len)`：

- 取这一段区间最高价与最低价的平均值

然后据此得到：

- 转换线 `conversionLine`
- 基准线 `baseLine`
- 先行 A `leadLine1`
- 先行 B `leadLine2`

其中：

- `leadLine1 = (转换线 + 基准线) / 2`
- `leadLine2 = 52 周期 Donchian`

### 当前云带位置

脚本并不是直接拿未来偏移后的值做判断，而是先取：

- `ssa_curr = leadLine1[displacement - 1]`
- `ssb_curr = leadLine2[displacement - 1]`

再得到：

- `cloudTop`
- `cloudBottom`

这相当于把 Ichimoku 云带在“当前 bar 对应位置”还原出来，用来判断价格相对云层的位置。

## 4. Ichimoku 信号分级

Ichimoku 的核心触发先看 TK 交叉：

- `tkCrossBull` = 转换线上穿基准线
- `tkCrossBear` = 转换线下穿基准线

然后再结合价格和迟行确认：

- `priceAboveCloud`
- `priceBelowCloud`
- `priceInCloud`
- `chikouBull`
- `chikouBear`

最后分成 3 档入场质量：

### Strong

- 多头：TK 金叉 + 价格在云上 + 迟行确认多头
- 空头：TK 死叉 + 价格在云下 + 迟行确认空头

### Neutral

- TK 交叉发生在云层内部

### Weak

- 多头交叉但价格还在云下
- 空头交叉但价格还在云上

所以这个脚本不是简单给一目交叉信号，而是把交叉按“结构位置好坏”分成强、中、弱三档。

## 5. Ichimoku 出场逻辑

出场提示比较直接：

- `exit_long`：收盘价下穿基准线
- `exit_short`：收盘价上穿基准线

也就是说，它把 Kijun 当成持仓管理的动态参考线。

## 6. QQE 核心计算

QQE 逻辑被封装在 `calcQQE()` 里。

它的主要步骤是：

1. 对输入价格 `_src` 先做清洗，避免空值
2. 计算 RSI
3. 对 RSI 再做 EMA 平滑，得到 `rsiMa`
4. 用 `rsiMa` 判断强弱过滤：
   - `isStrongLong = rsiMa > 50 + threshold`
   - `isStrongShort = rsiMa < 50 - threshold`
5. 对价格本身做 EMA，得到 `safePriceMa`
6. 用价格均线的变动幅度构造一个 ATR 风格的动态带宽 `dar`
7. 由此形成：
   - `longband`
   - `shortband`
8. 当 `safePriceMa` 上穿上一根空头带时，趋势切到多头
9. 当 `safePriceMa` 下穿上一根多头带时，趋势切到空头

最终函数返回：

- QQE 趋势线 `FastAtrPriceTL`
- 趋势方向 `trend`
- 中轴 `safePriceMa`
- 上下轨
- 强多 / 强空状态

## 7. QQE 为什么看起来像“价格趋势线”

这里的 QQE 不是传统副图型 QQE 写法。

它虽然用 RSI 做强弱过滤，但趋势翻转本身是基于“价格均线和动态带”的穿越，所以绘出来的是主图上的趋势跟随线。

这也是它叫 `QQE Matrix` 的原因之一：

- 用 QQE 的强弱思想做过滤
- 用价格轨道方式表达趋势切换

## 8. 数据源与平均 K 线

脚本支持两种输入方式：

- 普通价格源 `src_input`
- 平均 K 线 `Heikin Ashi`

如果开启 `useHA`，脚本会把 `syminfo.tickerid` 换成 `ticker.heikinashi(...)`，然后所有 `request.security()` 都跟着用平均 K 线数据。

所以这个开关影响的不只是当前周期，还会影响后面的多周期 QQE 结果。

## 9. QQE 多周期叠加

脚本固定会先算当前周期 QQE：

- `request.security(..., timeframe.period, calcQQE(...))`

然后提供 3 组可选额外周期：

- `tf_mtf1`
- `tf_mtf2`
- `tf_mtf3`

每个周期都会返回整套 QQE 数据：

- 趋势线
- 趋势方向
- 中轴
- 上下轨
- 强弱状态

这样你在一张图里就能同时看到：

- 当前周期主趋势
- 额外 1 到 3 个更高或更低周期的 QQE 轨迹

## 10. QQE 主信号怎么触发

QQE 买卖信号不是直接看价格，而是看趋势状态 `mtfTrend` 穿越零轴：

- `qqeBuy = ta.crossover(mtfTrend, 0)`
- `qqeSell = ta.crossunder(mtfTrend, 0)`

如果开启强弱过滤 `useThresh`，还要求同时满足：

- 买入时 `mtfStrongLong`
- 卖出时 `mtfStrongShort`

所以零轴穿越是“方向变化”，阈值过滤是“变化质量是否够强”。

## 11. 图上会出现哪些内容

### Ichimoku 层

可以显示：

- Tenkan
- Kijun
- Chikou
- Cloud
- 强 / 中 / 弱进场图标
- 出场方块
- 趋势背景色
- 简易信息面板

### QQE 层

可以显示：

- 主趋势线
- 中轴线
- 上下轨
- 通道填充
- 额外 3 条多周期 QQE 线
- 买卖三角
- `Q-BUY` / `Q-SELL` 标签
- K 线染色
- 背景染色
- 周期标签

## 12. 极简模式有什么影响

极简模式开启后，会强制隐藏很多东西：

- Ichimoku 信号图标
- Ichimoku 背景
- QQE 中轴、上下轨、填充
- QQE 三角、文字标签
- K 线染色和背景色
- Ichimoku 面板

但核心趋势线仍然保留。

所以极简模式的目标是“保留趋势骨架，去掉视觉噪音”。

## 13. Ichimoku 面板逻辑

右上角表格主要显示两项：

- `iChi Trend`
- `Signal`

其中趋势状态按价格和云层关系分成：

- `Bullish`
- `Bearish`
- `Range`

信号状态则优先显示最近一两根里是否出现：

- `Strong Buy`
- `Strong Sell`
- 否则显示 `Neutral`

所以这个小面板更像一个简化后的状态总览。

## 14. 警报逻辑

脚本提供 4 类警报：

- `QQE Buy`
- `QQE Sell`
- `Ichimoku Strong Buy`
- `Ichimoku Strong Sell`

这里只给最关键的趋势切换和高质量一目信号，没有把弱信号或出场提示也做成警报。

## 15. 使用时要注意

- 多周期 `request.security()` 本质上是把其它周期结果投影到当前图表上
- 开启 `useHA` 后，QQE 的判断依据会和普通 K 线不同
- Ichimoku 的强弱分级更偏“结构质量评估”，不是单纯交叉就进场
- QQE 与 Ichimoku 可能同向，也可能一个先翻、一个后确认，这正是这个脚本组合使用的价值

## 16. 一句话总结

这个指标的核心逻辑是：用 Ichimoku 负责结构位置与信号分级，用 QQE 负责主趋势跟踪和多周期共振，把两套体系叠加在同一张主图里做组合确认。
