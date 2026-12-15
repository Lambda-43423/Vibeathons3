# LocoBike 智能备件管理与需求预测系统

我认为这个比赛题目表面上是一个库存管理系统，但真正的核心是解决 **库存信息不准确、需求不可预测，以及采购决策滞后** 这三个相互关联的问题。

如果仅仅做一个带有出入库功能的管理后台，可能很难在比赛中脱颖而出。建议将产品定位为一个具备预测和决策能力的智能供应链管理工具。

可以暂时命名为 **LocoStock — Intelligent Spare Parts Management**。

---

## 一、整体解决思路

将整个系统划分为三个层次，对应题目中的三个核心问题。

| 核心问题 | 解决方案 | 核心功能 |
|---|---|---|
| What do we have? | 实时库存管理 | 扫码出入库、多地点库存、库存流水、盘点 |
| What will we need? | 智能需求预测 | 历史消耗分析、Kiosk 需求预测、异常需求检测 |
| When should we reorder? | 智能采购决策 | 安全库存、补货时间计算、采购数量建议、风险预警 |

在此基础上，可以增加第四个具有比赛竞争力的模块。

| 扩展问题 | 解决方案 | 核心功能 |
|---|---|---|
| How can we optimize? | 智能库存调度 | Kiosk 之间的库存调拨、缺货模拟、采购成本优化 |

最终形成一个完整的业务闭环。

```mermaid
flowchart LR
    A[备件入库] --> B[实时库存]
    B --> C[分配至 Kiosk]
    C --> D[维修消耗]
    D --> E[历史使用数据]
    E --> F[需求预测]
    G[Kiosk 当前请求] --> F
    F --> H[库存风险分析]
    B --> H
    I[供应商交货周期] --> H
    H --> J[智能补货建议]
    J --> K[采购订单]
    K --> A
```

---

# 二、核心功能设计

## 1. 实时库存管理 Inventory Management

解决题目中提到的员工忘记录入、库存数量不准确的问题。

### 1.1 多地点库存管理

将中央仓库和各个 Kiosk 都视为独立的库存节点。

```text
                  Central Warehouse
                   中央备件仓库
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
     Kiosk A         Kiosk B         Kiosk C
      沙田站           大埔站           屯门站
```

系统可以同时查看每一种备件在不同地点的库存情况。

以下为模拟数据。

| 备件 | 中央仓库 | 沙田 | 大埔 | 屯门 | 总库存 |
|---|---:|---:|---:|---:|---:|
| Brake Pads 刹车片 | 120 | 15 | 8 | 12 | 155 |
| Inner Tube 内胎 | 85 | 10 | 20 | 6 | 121 |
| Chain 链条 | 24 | 5 | 3 | 2 | 34 |
| Pedal 脚踏 | 60 | 8 | 12 | 10 | 90 |
| Brake Cable 刹车线 | 12 | 2 | 1 | 3 | 18 |

管理员可以快速知道整个公司的库存分布。

### 1.2 QR Code 扫码出入库

这是解决实际业务痛点非常重要的一环。

如果每次领取备件都需要打开电脑、登录后台、搜索零件、填写表单，员工很容易忘记录入。

建议为每种备件或货架生成二维码。

员工只需要用手机完成以下操作。

```text
扫描备件二维码
       ↓
自动识别备件及所在仓库
       ↓
选择操作类型
       ↓
输入数量并确认
       ↓
实时更新库存
```

支持的操作包括：

- **Stock In** — 采购到货入库
- **Stock Out** — 维修领用
- **Transfer** — 仓库与 Kiosk 之间调拨
- **Return** — 未使用备件退回
- **Stock Count** — 实际库存盘点
- **Adjustment** — 损坏、遗失及库存修正

对于高频操作，还可以提供 `+1`、`+5`、`+10` 等快捷按钮。

比赛 Demo 可以直接使用手机摄像头扫描二维码，现场演示电脑端 Dashboard 的库存同步变化。

### 1.3 库存流水与追踪

每一次库存变化都生成一条独立记录。

| 时间 | 备件 | 操作 | 数量 | 操作人 | 目的地 |
|---|---|---|---:|---|---|
| 09:30 | Brake Pads | 入库 | +100 | Admin | 中央仓库 |
| 10:15 | Brake Pads | 调拨 | -20 | Alex | 沙田站 |
| 11:20 | Chain | 维修消耗 | -2 | Tom | 大埔站 |
| 14:00 | Inner Tube | 盘点修正 | -3 | Mary | 屯门站 |

这样可以实现库存变化的可追溯性。

同时要考虑到扫码仍然无法完全避免员工漏记，因此可以加入：

- 定期库存盘点提醒
- 高频消耗备件的循环盘点
- 实际库存与系统库存差异分析
- 异常出库数量提醒
- 调拨发货、收货双向确认

---

# 三、智能需求预测 Demand Forecasting

这是整个项目最值得投入精力的部分，也是与传统库存管理系统拉开差距的地方。

## 2.1 按 Kiosk 独立预测需求

不同 Kiosk 的维修需求可能存在明显差异。

例如某些地区骑行量较大，某些地区的道路状况容易造成轮胎磨损。

因此，建议以 **备件 × Kiosk × 时间** 作为预测粒度。

例如预测未来七天的备件需求。

| 备件 | 沙田 | 大埔 | 屯门 | 全部预计需求 |
|---|---:|---:|---:|---:|
| Brake Pads | 18 | 12 | 15 | 45 |
| Inner Tube | 10 | 14 | 8 | 32 |
| Chain | 4 | 3 | 5 | 12 |
| Brake Cable | 6 | 5 | 4 | 15 |

这样既可以预测中央仓库未来的整体压力，也可以提前为各个 Kiosk 分配物资。

## 2.2 预测模型的输入数据

建议将数据分为三类。

| 数据类型 | 数据内容 | 用途 |
|---|---|---|
| 历史数据 | 每日维修消耗、历史维修次数 | 判断基础需求 |
| 实时数据 | Kiosk 请求、当前库存、未完成订单 | 修正短期预测 |
| 外部数据 | 天气、节假日、骑行量、活动 | 判断需求波动 |

对于比赛 Demo，前两类数据就可以支撑完整的预测功能。第三类可以作为扩展亮点。

这里有一个非常重要的设计原则：

**仓库调拨数量和实际维修消耗量必须分开记录。**

假设中央仓库向沙田 Kiosk 调拨了 30 个刹车片，但实际只使用了 10 个，那么真实消耗量就是 10 个。

如果将调拨也计算为消耗，预测模型很容易重复计算需求。

---

## 2.3 预测算法选择

可以根据开发时间选择不同复杂度的算法。

| 算法 | 实现难度 | 适用场景 | Demo 推荐 |
|---|---|---|---|
| Moving Average | 低 | 需求相对稳定 | ★★★★ |
| Weighted Moving Average | 低 | 近期趋势比较重要 | ★★★★★ |
| Exponential Smoothing | 低至中 | 需求随时间变化 | ★★★★★ |
| Prophet | 中 | 存在周期性和季节性 | ★★★★ |
| XGBoost / LightGBM | 中至高 | 多维度特征预测 | ★★★★★ |
| Croston / TSB | 中 | 低频、不连续的备件需求 | ★★★★ |
| LSTM / Transformer | 高 | 大量复杂时间序列数据 | ★★ |

### 我的建议

比赛初期使用 **加权移动平均 + 实时请求修正 + 异常检测**，优先把整个业务闭环做好。

如果时间充足，再加入 LightGBM 等机器学习模型进行比较。

例如某个 Kiosk 最近四周刹车片的消耗量为：

| 时间 | 消耗量 | 权重 |
|---|---:|---:|
| 四周前 | 20 | 10% |
| 三周前 | 25 | 20% |
| 两周前 | 30 | 30% |
| 上周 | 35 | 40% |

那么下周预测需求为：

\[
Forecast = 20(0.1)+25(0.2)+30(0.3)+35(0.4)
\]

\[
Forecast=30
\]

系统预测该 Kiosk 下周需要 30 个刹车片。

这种算法实现简单，可解释性强，也方便比赛答辩。

---

## 2.4 结合实时 Kiosk 请求

题目中特别提到两个场景：

- 多个 Kiosk 同时请求同一种备件。
- 某个 Kiosk 突然请求大量备件。

因此，单纯依赖历史预测是不够的。

假设系统原本预计某个 Kiosk 未来七天需要 30 个刹车片。

今天该 Kiosk 突然提交了 50 个刹车片的请求。

系统应该立即重新计算库存压力。

在请求和预测覆盖相同时间、相同用途，并已扣除当地可用库存的情况下，可以采用：

\[
AdjustedDemand = \max(ForecastDemand,\ ConfirmedRequests)
\]

这样可以避免将已经包含在预测中的请求重复计算。

| 情况 | 历史预测 | 已确认请求 | 修正后需求 |
|---|---:|---:|---:|
| 正常请求 | 30 | 15 | 30 |
| 接近预测 | 30 | 28 | 30 |
| 突发请求 | 30 | 50 | 50 |

如果请求属于额外的专项维修活动，则可以单独作为新增需求叠加。

这部分非常适合做成 Demo 中的实时变化效果。

---

## 2.5 异常需求检测

系统自动检测异常请求，例如：

> ⚠️ Unusual Demand Detected  
> 沙田 Kiosk 请求了 50 个刹车片，较过去四周平均每周需求高出 150%。  
> 此请求可能导致中央仓库在三天内耗尽库存。

可以采用以下方式：

- 与历史平均需求比较
- Z-Score 异常检测
- IQR 四分位距检测
- 同类 Kiosk 横向比较

异常请求可以标记为需要管理员审核，同时立即纳入风险情景分析。

---

# 四、智能补货决策 Smart Reordering

需求预测告诉我们未来需要多少备件，采购决策则进一步告诉我们应该采取什么行动。

这是整个系统最具有商业价值的部分之一。

## 3.1 为每种备件配置供应商信息

不同备件的采购周期不同。

以下为模拟数据。

| 备件 | 供应商 | Lead Time | 最小采购量 |
|---|---|---:|---:|
| Brake Pads | Supplier A | 7 天 | 50 |
| Inner Tube | Supplier B | 3 天 | 20 |
| Chain | Supplier C | 14 天 | 10 |
| Brake Cable | Supplier D | 21 天 | 30 |

即使两种备件当前库存完全一样，它们的采购紧急程度也可能完全不同。

---

## 3.2 Safety Stock 安全库存

安全库存用于应对突发需求和供应商交货延迟。

初期 Demo 可以采用简单计算方式。

\[
SafetyStock=AverageDailyDemand\times BufferDays
\]

例如：

- 每日平均消耗 10 个
- 预留 3 天缓冲

则安全库存为 30 个。

后续可以使用统计学方法，根据需求波动动态计算安全库存。

在假设交货周期固定、每日需求相互独立的情况下：

\[
SS=Z\times \sigma_d\times\sqrt{L}
\]

其中：

- \(Z\) 为目标服务水平对应的系数
- \(\sigma_d\) 为每日需求的标准差
- \(L\) 为供应商交货天数

需求越不稳定，系统就会建议保留更多安全库存。

## 3.3 Reorder Point 补货点

补货点是系统判断何时需要采购的关键指标。

\[
ROP=AverageDailyDemand\times LeadTime+SafetyStock
\]

例如某种刹车片：

| 指标 | 数值 |
|---|---:|
| 当前库存 | 85 |
| 每日预测需求 | 10 |
| 供应商交货周期 | 7 天 |
| 安全库存 | 30 |
| 补货点 | 100 |

由于当前库存 85 已经低于补货点 100，在没有在途采购及其他预留的情况下，系统建议立即采购。

实际计算时，应使用库存位置：

\[
InventoryPosition=OnHand+OnOrder-Backorders
\]

这样可以避免已经下单的备件被重复采购。同时，对于无法及时到货的采购订单，需要单独进行逐日库存模拟。

---

## 3.4 预测库存耗尽时间

系统可以进一步计算 Days of Cover，即当前库存还能支撑多少天。

\[
DaysOfCover=\frac{AvailableStock}{AverageDailyDemand}
\]

同时计算最迟建议下单时间。

\[
DaysUntilReorder=
\frac{AvailableStock-SafetyStock}{AverageDailyDemand}
-LeadTime
\]

例如：

| 备件 | 库存 | 每日需求 | 可支撑天数 | 交货周期 | 缓冲天数 | 建议 |
|---|---:|---:|---:|---:|---:|---|
| Brake Pads | 85 | 10 | 8.5 | 7 | 3 | 🔴 立即采购 |
| Inner Tube | 100 | 5 | 20 | 3 | 2 | 🟢 15 天后采购 |
| Chain | 24 | 2 | 12 | 14 | 3 | 🔴 预计断货 |
| Pedal | 60 | 3 | 20 | 10 | 3 | 🟡 7 天后采购 |

其中 Chain 即使今天立即采购，也可能在到货前缺货。

这种情况下系统需要进一步建议：

- 紧急采购
- 联系供应商加快运输
- 从其他 Kiosk 调拨
- 对现有库存进行优先级分配

---

## 3.5 推荐采购数量

除了提醒采购时间，系统还应该告诉管理员需要购买多少。

可以使用 Order-up-to 策略。

\[
TargetStock=
DailyDemand\times(LeadTime+ReviewPeriod)+SafetyStock
\]

\[
OrderQty=\max(0,\ TargetStock-InventoryPosition)
\]

然后根据最小采购量和包装规格进行调整。

最终向用户展示类似以下内容。

```text
┌──────────────────────────────────────────┐
│ 🔴 Brake Pads       REORDER NOW          │
│                                          │
│ Current Stock                 85 pcs     │
│ Predicted Daily Demand        10 pcs     │
│ Days of Cover                 8.5 days   │
│ Supplier Lead Time            7 days     │
│ Reorder Point                 100 pcs    │
│                                          │
│ Recommended Order             100 pcs    │
│ Estimated Cost                HK$1,200   │
│                                          │
│ [View Analysis]    [Create Purchase Order]│
└──────────────────────────────────────────┘
```

此处示例假设目标库存覆盖交货期及额外七天需求，并按每包 50 个向上取整。

---

# 五、比赛创新点设计

如果只完成上述三个模块，已经能够满足比赛题目的主要要求。

但如果希望获得更好的比赛成绩，我建议增加以下几个亮点。

## 创新点一：智能库存调拨 Smart Redistribution

这是我最推荐的创新功能。

当一个 Kiosk 缺货时，系统可以自动寻找附近拥有多余库存的 Kiosk。

例如：

```text
                   Brake Pads

    沙田 Kiosk                         大埔 Kiosk
    库存：50                           库存：2
    预计需求：15                       预计需求：20
    安全库存：10                       安全库存：5

                   调拨 23 个
              ─────────────────►

    调拨后：27                         调拨后：25
```

系统综合考虑：

- 各 Kiosk 当前库存
- 未来预测需求
- 安全库存
- Kiosk 之间的距离
- 运输成本
- 紧急程度

自动推荐最合理的调拨方案。

### 商业价值

- 减少不必要的紧急采购
- 提高整个网络的库存利用率
- 缩短维修等待时间
- 降低中央仓库压力

这也很好地回应了题目中多个 Kiosk 同时请求备件的问题。

---

## 创新点二：What-if Scenario Simulation 情景模拟

这是非常适合现场比赛展示的功能。

用户可以调整一些参数，模拟未来可能发生的情况。

例如：

```text
Scenario Simulator
─────────────────────────────────────

Demand Increase          +30%  ━━━●━━━━

Supplier Delay           +5d   ━━●━━━━━

Additional Requests      +50   ━━━━●━━━

Forecast Period          30 Days

[ Run Simulation ]
```

系统重新计算未来库存走势。

可以模拟：

- 周末骑行需求突然增加 30%
- 某个 Kiosk 临时请求 50 个内胎
- 供应商因运输问题延迟 5 天
- 某地区新增两个维修 Kiosk
- 多个 Kiosk 同时提交大额请求

然后展示模拟前后的差异。

| 指标 | 原始情况 | 模拟情况 |
|---|---:|---:|
| 预计缺货备件 | 2 | 7 |
| 可支撑天数 | 14 天 | 8 天 |
| 建议采购量 | 100 | 180 |
| 紧急采购成本 | HK$0 | HK$960 |

以上数据仅用于说明 Demo 效果。

这个功能能够让评委非常直观地看到系统如何帮助企业提前处理风险。

---

## 创新点三：AI Inventory Assistant

增加一个自然语言交互助手。

管理员可以直接询问：

> Which parts are likely to run out in the next 14 days?

系统回答：

> 未来 14 天预计有三种备件存在缺货风险。
>
> 1. Brake Cable，预计 5 天后耗尽，供应商需要 21 天交货。
> 2. Chain，预计 12 天后耗尽，供应商需要 14 天交货。
> 3. Brake Pads，预计 8.5 天后耗尽，已低于安全补货点。
>
> 建议立即采购 Brake Cable 和 Chain，并从沙田 Kiosk 调拨部分刹车片。

还可以支持：

- Why is this part at risk?
- Which kiosk consumes the most spare parts?
- What should I order today?
- What happens if the supplier is delayed by 5 days?
- How can we reduce procurement costs?

建议由预测引擎和业务规则负责计算具体数字，LLM 负责理解问题、调用查询工具和解释结果，避免模型自行编造库存数据。

---

## 创新点四：维修需求驱动预测

这是一个更贴近共享单车行业的创新方向。

除了使用历史备件消耗量，还可以利用车辆运营数据预测维修需求。

例如：

```text
骑行次数
累计骑行里程
车辆使用年限
历史故障记录
天气情况
       │
       ▼
预计维修车辆数量
       │
       ▼
预计各类备件需求
```

举例来说，如果某个区域的单车累计骑行里程快速上升，根据历史维修规律，系统可以提前判断未来轮胎、刹车片等易损件的维修需求可能上升。

如果比赛没有提供这些数据，可以使用模拟数据展示概念，并作为未来发展方向。

---

# 六、整体系统架构设计

建议采用一个相对轻量、容易快速开发的模块化架构。

```mermaid
flowchart TB

    subgraph Client["用户交互层"]
        A[Web 管理后台]
        B[Mobile PWA 扫码端]
        C[Kiosk 请求端]
    end

    subgraph Backend["后端业务层"]
        D[REST API]
        E[用户权限管理]
        F[库存管理模块]
        G[调拨与请求模块]
        H[采购管理模块]
        I[通知与预警模块]
    end

    subgraph Intelligence["智能决策层"]
        J[需求预测引擎]
        K[库存风险分析]
        L[智能补货算法]
        M[库存调拨优化]
        N[情景模拟引擎]
        O[AI Assistant]
    end

    subgraph Data["数据层"]
        P[(PostgreSQL)]
        Q[定时预测任务]
        R[外部数据接口]
    end

    A --> D
    B --> D
    C --> D

    D --> E
    D --> F
    D --> G
    D --> H
    D --> O

    F --> P
    G --> P
    H --> P

    P --> J
    Q --> J
    R --> J

    J --> K
    K --> L
    K --> M
    K --> I
    J --> N

    L --> H
    M --> G
    O --> K
    O --> L
    O --> N
```

架构上建议先使用模块化单体应用，各模块之间保持清晰的接口，比赛阶段无需引入复杂的微服务部署。

---

# 七、技术栈推荐

考虑到比赛通常开发时间有限，又需要有较好的视觉效果和数据分析能力，我推荐以下组合。

| 层级 | 技术选型 | 用途 |
|---|---|---|
| Frontend | Next.js + TypeScript | 管理后台及用户界面 |
| UI | Tailwind CSS + shadcn/ui | 快速构建现代化界面 |
| Charts | ECharts | 库存趋势、预测及风险图表 |
| Mobile | PWA | 手机扫码、仓库操作 |
| Backend | Python FastAPI | API 及业务逻辑 |
| Database | PostgreSQL / Supabase | 库存及历史数据 |
| Realtime | Supabase Realtime | 多端库存同步 |
| Forecasting | Pandas + NumPy + Statsmodels | 时间序列预测 |
| Machine Learning | LightGBM / Scikit-learn | 进阶需求预测 |
| Optimization | OR-Tools | 备件调拨优化 |
| AI Assistant | LLM + Function Calling | 自然语言查询 |
| Deployment | Vercel + Railway / Render | Demo 部署 |

### 为什么推荐 Python 后端？

这个项目包含较多的数据分析、时间序列预测和优化计算，Python 可以直接使用成熟的算法库。

前端则可以利用 React 生态快速制作具备商业产品质感的 Dashboard。

如果团队人手较少，也可以进一步简化为：

```text
Next.js
   │
   ├── Dashboard
   ├── Mobile Scanner
   ├── Inventory API
   ├── Reorder Rules
   │
   └── Supabase
          ├── PostgreSQL
          ├── Authentication
          └── Realtime
```

初期预测算法直接使用 TypeScript 实现，后续再接入 Python 预测服务。

---

# 八、数据库设计

建议围绕以下核心实体进行设计。

```mermaid
erDiagram
    SUPPLIERS ||--o{ PARTS : supplies
    PARTS ||--o{ INVENTORY : has
    LOCATIONS ||--o{ INVENTORY : stores

    PARTS ||--o{ STOCK_MOVEMENTS : records
    LOCATIONS ||--o{ STOCK_MOVEMENTS : involves
    USERS ||--o{ STOCK_MOVEMENTS : operates

    LOCATIONS ||--o{ PART_REQUESTS : submits
    PARTS ||--o{ PART_REQUESTS : requested

    PARTS ||--o{ DEMAND_FORECASTS : predicts
    LOCATIONS ||--o{ DEMAND_FORECASTS : forecasts

    SUPPLIERS ||--o{ PURCHASE_ORDERS : receives
    PURCHASE_ORDERS ||--|{ PURCHASE_ORDER_ITEMS : contains
    PARTS ||--o{ PURCHASE_ORDER_ITEMS : includes

    PARTS ||--o{ ALERTS : triggers
```

### 核心数据表

| 数据表 | 主要字段 | 作用 |
|---|---|---|
| `parts` | id, name, sku, category, unit_cost, supplier_id | 备件基本信息 |
| `locations` | id, name, type, latitude, longitude | 仓库及 Kiosk |
| `inventory` | part_id, location_id, quantity, reserved_qty | 当前库存 |
| `stock_movements` | part_id, type, quantity, from_location, to_location, user_id, timestamp | 库存变化流水 |
| `part_requests` | location_id, part_id, quantity, required_date, status | Kiosk 需求申请 |
| `suppliers` | id, name, contact, default_lead_time | 供应商 |
| `supplier_parts` | supplier_id, part_id, lead_time, moq, price | 具体备件采购条件 |
| `purchase_orders` | supplier_id, order_date, expected_date, status | 采购订单 |
| `purchase_order_items` | order_id, part_id, quantity, unit_price | 采购明细 |
| `demand_forecasts` | part_id, location_id, forecast_date, predicted_qty, model_version | 预测结果 |
| `alerts` | part_id, location_id, severity, message, status | 风险预警 |
| `users` | id, name, role, location_id | 用户与权限 |

其中 `stock_movements` 是整个系统最重要的数据来源之一。

每次修改库存时，应当使用数据库事务同时更新库存余额和库存流水，并加入并发控制及重复提交保护，避免多个 Kiosk 同时申请时出现超额分配。

---

# 九、产品界面设计

建议将 Demo 设计成一个现代化的 B2B SaaS 管理平台，以英文作为主要界面语言，适应比赛题目的语言环境。

左侧导航栏可以设计为：

```text
🚲 LocoStock
──────────────────────────

OVERVIEW
  Dashboard
  Alerts

OPERATIONS
  Inventory
  Stock Movements
  Kiosk Requests
  Transfers

INTELLIGENCE
  Demand Forecast
  Reorder Planner
  Scenario Simulator

PROCUREMENT
  Purchase Orders
  Suppliers

SYSTEM
  Settings
  AI Assistant
```

## 页面一：Dashboard

这是评委打开 Demo 后看到的第一个页面，需要在几秒钟内传达系统价值。

```text
┌──────────────────────────────────────────────────────────────┐
│ Dashboard                              Central Warehouse  ▼ │
│                                                              │
│ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ ┌───────────┐│
│ │ Stock Value │ │ Low Stock   │ │ Stockout   │ │ Requests  ││
│ │ HK$128,400  │ │  8 Parts    │ │  3 Risks   │ │    12     ││
│ └─────────────┘ └─────────────┘ └────────────┘ └───────────┘│
│                                                              │
│ ┌────────────────────────────────┐ ┌────────────────────────┐│
│ │ Demand & Forecast              │ │ Critical Alerts        ││
│ │                                │ │                        ││
│ │      Historical   Predicted    │ │ 🔴 Brake Cable         ││
│ │          ╱╲          ····      │ │ 🔴 Chain               ││
│ │    ╱╲   ╱  ╲    ·····          │ │ 🟠 Brake Pads          ││
│ │ ──╯  ╰─╯    ╰──·               │ │ 🟠 Inner Tube          ││
│ └────────────────────────────────┘ └────────────────────────┘│
│                                                              │
│ ┌────────────────────────────────┐ ┌────────────────────────┐│
│ │ Kiosk Inventory Map            │ │ Recommended Actions    ││
│ │                                │ │                        ││
│ │       🟢      🟠                │ │ Order 100 Brake Pads   ││
│ │            🔴       🟢          │ │ Transfer 20 Chains     ││
│ │    🟢           🟢              │ │ Review 3 Requests      ││
│ └────────────────────────────────┘ └────────────────────────┘│
└──────────────────────────────────────────────────────────────┘
```

首页重点展示：

- 当前库存总价值
- 低库存备件数量
- 预计缺货风险
- 待处理 Kiosk 请求
- 历史需求与预测趋势
- 各 Kiosk 库存健康状态
- 今日建议执行的操作

## 页面二：Inventory

提供：

- 备件搜索、筛选
- 各地点库存切换
- 库存健康状态
- 剩余可支撑天数
- 快捷出入库
- 二维码生成
- 备件详情及操作历史

## 页面三：Demand Forecast

这是核心数据分析界面。

建议展示：

- 历史实际消耗量，使用实线
- 未来预测需求量，使用虚线
- 预测置信区间，使用半透明区域
- Kiosk 当前请求
- 各 Kiosk 需求热力图
- 未来 7 / 14 / 30 天需求切换
- 预测准确率

## 页面四：Reorder Planner

采购人员主要使用的页面。

| Part | Stock | Days Left | Lead Time | Order By | Suggested Qty | Risk |
|---|---:|---:|---:|---|---:|---|
| Brake Cable | 12 | 4 | 21 | Overdue | 120 | 🔴 Critical |
| Chain | 24 | 12 | 14 | Overdue | 40 | 🔴 Critical |
| Brake Pads | 85 | 8.5 | 7 | Today | 100 | 🟠 High |
| Pedal | 60 | 20 | 10 | In 7 days | 50 | 🟡 Medium |

管理员可以直接选择多个备件，按供应商生成采购订单。

## 页面五：Mobile Scanner

专门为仓库员工和维修人员设计。

```text
┌─────────────────────────┐
│       LocoStock         │
│       Sha Tin Kiosk     │
│                         │
│    ┌───────────────┐    │
│    │               │    │
│    │    QR Scan    │    │
│    │               │    │
│    └───────────────┘    │
│                         │
│    Brake Pads           │
│    Available: 25        │
│                         │
│  [Use] [Receive] [Move] │
│                         │
│      [−]   2   [+]      │
│                         │
│    [ Confirm Usage ]    │
│                         │
└─────────────────────────┘
```

移动端尽量减少操作步骤，重点体现产品在现实环境中的可用性。

---

# 十、Demo 数据准备

如果主办方没有提供真实历史数据，可以自行生成具有合理业务规律的模拟数据。

建议的数据规模如下。

| 数据类型 | 建议规模 |
|---|---:|
| 中央仓库 | 1 个 |
| Kiosk | 8–12 个 |
| 备件种类 | 20–40 种 |
| 供应商 | 5–8 个 |
| 历史数据 | 180–365 天 |
| 库存流水 | 10,000–50,000 条 |
| 预测周期 | 30 天 |

模拟数据应该有意识地设计一些规律：

- 周末维修需求增加
- 不同 Kiosk 的维修量不同
- 部分备件存在季节性变化
- 部分备件长期低频使用
- 突发的大额备件请求
- 不同供应商拥有不同交货周期
- 供应商偶尔延迟交货
- 部分仓库存在库存盘点差异

这样预测图表和预警系统才会具有真实的业务意义。

同时可以采用历史数据回测验证模型。

| 评估指标 | 意义 |
|---|---|
| MAE | 平均预测误差 |
| WAPE | 整体需求预测相对误差 |
| Stockout Rate | 缺货率 |
| Fill Rate | 需求满足率 |
| Inventory Holding Cost | 库存持有成本 |
| Emergency Orders | 紧急采购次数 |

比赛答辩时，可以比较传统固定库存阈值与智能补货策略在相同模拟数据下的表现。所有改善百分比应由实际回测得出，并明确标注模拟数据来源。

---

# 十一、现场 Demo 演示流程

我建议将整个演示设计成一个连续发生的业务故事，控制在 3–5 分钟。

## Scene 1 — 正常运营

打开 Dashboard。

> LocoBike 当前拥有一个中央仓库和十个维修 Kiosk。管理员可以实时查看所有地点的库存和未来需求。

展示库存地图、正常的预测曲线。

## Scene 2 — 员工领取备件

现场使用手机扫描二维码，领取 5 个刹车片。

电脑端实时变化：

- 库存减少
- 新增操作流水
- 可支撑天数更新
- 风险状态重新计算

证明系统解决了库存记录问题。

## Scene 3 — 突发大量请求

模拟三个 Kiosk 同时提交刹车片请求。

```text
Sha Tin      +30
Tai Po       +25
Tuen Mun     +20
────────────────
Total        +75
```

Dashboard 立即出现红色预警。

预测库存曲线发生改变，原本预计可以支撑两周的库存，现在可能只能支撑几天。

## Scene 4 — 系统提出解决方案

系统自动生成：

- 缺货日期预测
- 供应商交货时间分析
- 推荐采购数量
- 可行的跨 Kiosk 调拨方案
- 紧急需求优先级

管理员确认调拨方案，并一键生成采购订单。

## Scene 5 — 模拟供应商延迟

打开 Scenario Simulator，将供应商交货时间增加 5 天。

系统重新计算风险，并推荐替代方案。

最后通过 AI Assistant 询问：

> What should I do today to prevent stockouts?

系统汇总当天应该执行的行动。

这样的演示能够直接覆盖比赛题目提出的所有痛点，同时体现智能决策能力。

---

# 十二、开发优先级建议

比赛项目最容易出现的问题是功能太多，最终每个功能都只做了一半。因此建议明确优先级。

## P0 — 必须完成的 MVP

- [ ] Dashboard
- [ ] 备件与多地点库存管理
- [ ] 扫码出入库
- [ ] 库存操作流水
- [ ] Kiosk 备件请求
- [ ] 历史需求预测
- [ ] 实时请求修正
- [ ] 供应商 Lead Time
- [ ] 安全库存及补货点计算
- [ ] 缺货时间预测
- [ ] 智能采购建议

## P1 — 比赛加分项

- [ ] 多端实时库存同步
- [ ] 库存调拨推荐
- [ ] What-if 情景模拟
- [ ] 异常需求检测
- [ ] 采购订单生成
- [ ] 预测模型历史回测

## P2 — 时间充足后加入

- [ ] AI Assistant
- [ ] 机器学习模型
- [ ] 香港 Kiosk 地图
- [ ] 天气数据接入
- [ ] 供应商表现分析
- [ ] 基于骑行里程的维修预测

---

# 十三、我的最终建议

如果是以比赛获奖为目标，我会重点打造以下五个功能。

| 功能 | 业务价值 | 展示效果 | 开发难度 |
|---|---|---|---|
| 手机扫码实时出入库 | 高 | 高 | 低 |
| Kiosk 级别需求预测 | 高 | 高 | 中 |
| 智能补货时间与数量计算 | 极高 | 高 | 中 |
| 跨 Kiosk 智能调拨 | 高 | 极高 | 中 |
| What-if 情景模拟 | 高 | 极高 | 中 |

AI Assistant 可以放在最后实现。真正体现技术深度的是可信的库存数据、合理的预测模型，以及能够解释原因的采购决策。

整个产品可以用一句英文概括：

> **LocoStock — Know your inventory, predict demand, and replenish before you run out.**

比赛答辩时可以进一步强调三个关键词：

- **Visibility** — 实时掌握所有地点的库存。
- **Predictability** — 提前预测每一个 Kiosk 的需求。
- **Actionability** — 明确告诉管理员何时采购、采购多少，以及如何调拨。

最终让 LocoBike 从依赖员工经验的被动库存管理，转变为以数据驱动的主动供应链管理。

以上为初步方案与架构设计，当前没有创建或修改任何文件。
