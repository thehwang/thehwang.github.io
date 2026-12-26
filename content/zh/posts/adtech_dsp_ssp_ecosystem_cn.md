---
title: "数字广告基础（一）：DSP、SSP、Ad Exchange、Publisher、Advertiser：一篇看懂程序化广告（Programmatic Advertising）生态"
date: 2026-12-26T10:00:00-06:00
draft: false
author: Author
categories: ["广告技术"]
tags: ["adtech", "dsp", "ssp", "rtb", "openrtb"]
description: "用广告位和一次 RTB 流程，解释 Advertiser、Publisher、DSP、SSP、Ad Exchange 五个角色如何协作。"
ShowToc: true
---

> 面向有一定技术背景、但希望先建立行业整体认识的读者。本文用一个"网站/App
> 有广告位（ad placement / ad slot）、广告主想买广告"的例子，解释五个核心角色如何协作，并介绍一次
> RTB（实时竞价）的大致流程。

## 先用一句话理解五个角色

- **Advertiser（广告主）**：出钱做广告，希望触达目标受众（target audience）并获得品牌曝光（brand exposure）、点击（click）或转化（conversion）。
- **Publisher（媒体/流量拥有者）**：拥有网站、App、视频或其他媒体内容，也拥有可以出售的广告展示机会（impression opportunity）。
- **DSP（Demand-Side Platform，需求方平台）**：代表广告主或代理商（agency）自动购买广告展示机会，帮助买方（buyer）决定"买什么、向谁展示、出多少钱"。
- **SSP（Supply-Side Platform，供应方平台）**：代表 Publisher管理和出售广告库存（ad inventory），帮助卖方（seller）提高库存变现（inventory monetization）效率。
- **Ad
Exchange（广告交易平台）**：连接买方和卖方，接收竞价请求（bid request）、组织竞价并传递竞价结果（auction result）。可以把它理解为广告展示机会的自动化交易市场（marketplace）。

最简单的记忆方法是：

**Advertiser 想买广告；Publisher 提供广告位；DSP 帮买方买；SSP
帮卖方卖；Ad Exchange 负责撮合买卖和组织交易。**

## 一、先理解广告交易的"商品"是什么

在程序化广告中，交易的通常不是整块网页，也不是一整天的广告时段，而是一个具体的广告展示机会，常称为**Impression Opportunity**。

例如：

小明打开一个新闻 App。页面上有一个 300×250的广告位。这个广告位即将展示一次广告，于是系统可以把这次展示机会拿出来出售。

这次机会可能包含一些上下文信息（context），例如：

- 广告位尺寸和格式：Banner、Video、Native 等；
- 页面、App 或内容环境；
- 设备类型、操作系统等设备信息；
- 地理位置或其他合规（compliance）允许使用的上下文；
- Publisher、广告位及交易相关标识（identifier）；
- 适用的价格底线（Floor Price）或交易条款（deal terms）。

**注意：**
一次广告展示机会不等于一次已经发生的曝光。竞价成功后，广告还需要实际交付（delivery）；曝光是否成立，通常还要依据相应的展示或计费（billing）规则判断。

## 二、五个角色分别做什么？

### 1. Advertiser：广告主，预算（budget）和营销目标（marketing objective）的拥有者

Advertiser是购买广告的一方。例如汽车品牌、电商公司、游戏公司或金融服务公司。

广告主通常会设定：

- **Campaign**：广告活动及其整体目标；
- **Budget**：总预算或每日预算；
- **Audience / Targeting**：希望触达的人群或上下文；
- **Creative**：广告素材，例如图片、视频、文案；
- **KPI**：衡量效果的指标，例如曝光量、点击量、转化量、CPA 或 ROAS。

举例：一家电商公司准备投入 10万美元推广某款产品，希望触达对相关品类感兴趣的用户，并尽量控制获客成本（customer acquisition cost）。

广告主通常不会亲自对每一次广告展示机会发送竞价请求，而是通过代理商、Trading Desk 或 DSP 等技术和服务来执行购买。

### 2. Publisher：媒体，广告库存的提供者

Publisher 是拥有内容和受众的一方，例如：

- 新闻网站；
- 视频或流媒体（streaming）平台；
- 手机 App；
- 游戏应用；
- 其他依靠广告变现的数字媒体。

Publisher 在页面、视频或 App 中设置广告位。这些广告位在合适的时机形成可出售的广告展示机会，也就是广告库存。

Publisher 关心的问题通常包括：

- 广告库存能否卖出去（Fill Rate）？
- 每千次广告曝光能获得多少收入（eCPM）？
- 广告是否影响用户体验（user experience）？
- 广告内容是否安全、合规？
- 不同销售渠道（sales channel）带来的收入（revenue）和成本（cost）如何？

Publisher 可以直接销售（direct sales）广告，也可以借助 SSP、Ad Exchange
或其他中间平台（intermediary platform）销售。

### 3. DSP：需求方平台，替广告主自动买广告

DSP 全称是 **Demand-Side Platform**。

可以把 DSP想象成广告主的自动采购系统。它接收来自多个交易渠道的广告机会，根据广告主的Campaign  
设置和内部决策逻辑，判断是否参与竞价、出价多少，以及使用哪个广告素材。

DSP 通常需要处理：

- Campaign 和预算管理；
- 定向条件（targeting criteria）和受众选择；
- Bid Request 解析；
- 出价计算（Bidding）；
- 频次控制（Frequency Capping）；
- 广告素材选择；
- 竞价结果、花费（spend）和效果数据回传。

例如，DSP收到一个广告机会后，判断该机会符合广告主的目标受众，而且预测转化价值足够高，于是出价  
4.50 美元 CPM；如果机会不符合目标，则可能不出价（No-bid）。

DSP的核心目标不是"每次都赢"，而是在预算、投放约束（delivery constraint）和营销目标下，尽可能买到有价值的广告展示机会。

### 4. SSP：供应方平台，替 Publisher 自动卖广告

SSP 全称是 **Supply-Side Platform**。

可以把 SSP 理解为 Publisher 的自动销售和收益管理系统。它帮助 Publisher把广告库存接入多个需求来源（demand source），并根据库存、价格、交易规则和广告质量（ad quality）等因素管理销售过程。

SSP 常见职责包括：

- 管理 Publisher、App、Site 和 Ad Slot；
- 管理广告库存及销售规则；
- 设置或应用价格底线；
- 接入 Ad Exchange、DSP 和其他需求来源；
- 支持 Header Bidding 等销售机制；
- 管理广告质量、屏蔽规则（block rule）和收益报告；
- 分析 Fill Rate、eCPM 和 Publisher Revenue。

例如，Publisher 有一个视频广告位。SSP可以把这个广告机会提供给多个需求渠道参与竞争，并根据平台规则帮助  
Publisher 获得更好的收益。

SSP的目标通常是提高库存变现效率，但并不意味着单纯追求最高出价：广告质量、用户体验、交易成本、延迟（latency）和长期合作关系也很重要。

### 5. Ad Exchange：广告交易平台，组织买卖双方竞价

Ad Exchange是自动化广告交易市场。它连接供应方和需求方，负责接收广告机会、向买方发出竞价请求、收集出价，并按照适用的竞价规则确定结果。

在典型的 OpenRTB 交易中，Exchange 或其他供应方会向一个或多个 Bidder 发送Bid Request；Bidder 返回 Bid Response 或No-bid；交易平台再依据竞价规则处理出价并确定结果。

Exchange 通常承担以下工作：

- 接收并处理广告展示机会；
- 将机会信息传递给需求方；
- 收集和校验竞价响应（bid response）；
- 执行或协调竞价；
- 返回胜出结果及相关通知；
- 提供交易、结算（settlement）或报告所需的信息。

需要注意：**Ad Exchange 和 SSP在现实市场中并不总是两个完全独立的公司或系统。** 有的平台同时提供 SSP 和  
Exchange能力；有些交易路径也会经过多个中间平台。理解角色比死记公司名称更重要。

## 三、五个角色如何连接？

先看一个简化关系图：

```text
                    购买方（Demand Side）
┌──────────────────────────────────────────────┐
│                                              │
│  Advertiser（广告主）                         │
│       │                                      │
│       │ 预算、Campaign、素材和目标             │
│       ▼                                      │
│  DSP（需求方平台）                            │
│       │                                      │
└───────┼──────────────────────────────────────┘
        │ Bid Request / Bid Response
        ▼
┌──────────────────────────────────────────────┐
│  Ad Exchange（广告交易平台）                  │
│  接收请求、组织竞价、返回竞价结果              │
└──────────────────────────────────────────────┘
        ▲
        │ 广告机会 / 竞价结果
┌───────┼──────────────────────────────────────┐
│       │                                      │
│  SSP（供应方平台）                            │
│       ▲                                      │
│       │ 广告库存和销售规则                    │
│  Publisher（媒体）                            │
│                                              │
└──────────────────────────────────────────────┘
                    卖方（Supply Side）
```

这个图是帮助理解角色的简化模型，不代表所有公司的实际系统都严格按这个顺序部署。实际环境中可能有多个
Exchange、SSP、DSP、Header Bidding Wrapper、广告服务器（ad server）和其他中间商（intermediary）。

## 四、一次 RTB 广告交易是怎样发生的？

用"小明打开新闻 App"这个例子，按时间顺序看一次典型的实时竞价（Real-Time
Bidding，RTB）。

### 第 1 步：用户打开 Publisher 的 App

小明打开新闻 App，页面准备展示一个广告位。

Publisher 的 App 或广告服务器发起广告请求（ad request）。Publisher
侧系统识别这个广告位，并确定它可以通过哪些销售渠道出售。

### 第 2 步：SSP / Exchange 准备广告机会

供应侧系统整理这次广告机会的相关信息，例如：

- 广告位 ID 和尺寸；
- Banner、Video 或 Native 等格式；
- App、Site、Publisher 等上下文；
- 设备和其他允许传递的信息；
- Floor Price 或 Deal 信息（如果适用）。

随后，Exchange 或其他供应侧组件把这些信息组织成竞价请求。

### 第 3 步：Exchange 向 DSP 发送 Bid Request

在 OpenRTB 交易中，Bid Request 是买卖双方自动化沟通的重要消息。

可以把它理解成一张"广告机会说明书"：

> 现在有一个广告展示机会。它来自哪个媒体环境？广告位是什么格式？有哪些可用的上下文？有什么交易或价格限制？你是否愿意参与竞价？

一个 Bid Request 可以包含一个或多个 Impression 对象。每个 Impression
描述一个可供购买的展示机会及其格式、上下文等信息。

### 第 4 步：DSP 决定是否出价

DSP 收到请求后，通常会经过一系列处理：

1. 检查请求是否合法、是否重复或是否满足基本条件；
2. 判断是否符合广告主的 Campaign 和定向条件；
3. 检查预算、频次和投放节奏（pacing）；
4. 预测这次展示机会的价值；
5. 计算出价；
6. 选择广告素材，或决定 No-bid。

例如，DSP
判断这次机会符合广告主的投放要求，决定以某个价格参与竞价，于是返回 Bid
Response。

### 第 5 步：Exchange 处理出价并确定结果

Exchange
收集参与者的竞价响应，根据适用的拍卖规则（auction rules）和交易条款处理出价，选出胜出方。

如果没有有效出价，或者所有出价都不符合规则，这次机会也可能没有通过该交易路径（transaction path）售出。

**重要：** 真实市场并不只有一种统一的拍卖流程。竞价规则、Deal
条款、Header
Bidding、广告服务器决策以及多个供应链（supply chain）中间商，都可能影响最终结果。

### 第 6 步：胜出广告被返回并展示

胜出结果被传回相关系统，广告素材或素材引用被交付给 Publisher
侧的广告展示链路，最终在 App 中呈现给小明。

这里要区分几个概念：

- **Bid**：买方提交的出价；
- **Win**：竞价结果显示该买方胜出；
- **Ad Render / Delivery**：广告素材被交付或渲染；
- **Impression**：按照约定的测量（measurement）或计费规则认定的一次曝光；
- **Click**：用户点击广告；
- **Conversion**：用户完成购买、注册或其他目标行为。

这些事件不是同一个概念，也不一定在同一时刻发生。

### 第 7 步：事件数据被记录并用于后续优化

交易链路会产生不同类型的数据：

- 竞价请求和响应；
- 出价、胜出或失败通知（loss notification）；
- 广告渲染和曝光事件；
- 点击事件；
- 转化事件；
- 花费、收入和结算数据。

DSP 可以用这些数据分析 Campaign 表现并调整投放策略（delivery strategy）；SSP 和 Publisher
可以分析库存变现效果；Advertiser 则用报告评估营销投入。

这也是 Ad Tech Data Platform
的重要价值：把分散在不同系统、不同时间产生的事件，转化成可信、可追踪、可分析的数据产品（data product）。

## 五、OpenRTB 在这里扮演什么角色？

**OpenRTB 是 IAB Tech Lab 推动的实时竞价通信标准，不是 DSP、SSP 或 Ad
Exchange 本身。**

可以这样理解：

- DSP、SSP、Exchange 是生态中的平台或业务角色；
- OpenRTB
定义了这些系统之间如何交换竞价信息的一套标准化接口（standard interface）和数据结构（data structure）；
- 它让不同公司的买方和卖方系统能够用相对统一的方式沟通。

在 OpenRTB 2.6 中，常见核心对象包括：

| 对象 | 通俗理解 |
| --- | --- |
| `BidRequest` | 一次竞价请求 |
| `Imp` | 这次请求中可出售的广告展示机会 |
| `Site` / `App` | 广告机会来自网站还是 App 等媒体环境 |
| `Device` | 设备相关上下文 |
| `User` | 用户相关信息（受隐私和标识规则约束） |
| `BidResponse` | 买方对请求的竞价响应 |
| `Bid` | 具体出价及相关信息 |
| `Deal` | 买卖双方预先约定的交易条件 |

OpenRTB
的目标是让买卖双方更容易集成和交易；它并不规定每家公司内部必须怎样实现竞价算法（bidding algorithm）、预算优化（budget optimization）或业务逻辑。

## 六、现实中的交易链路为什么比图上复杂？

上面的例子是入门模型。真实 Ad Tech 生态通常更加复杂，主要有以下原因。

### 1. 一次广告机会可能经过多个中间商

广告库存从 Publisher 到最终买方之间，可能经过一个或多个
SSP、Exchange、网络或其他供应链参与者。

每增加一层中间商，都可能带来额外的技术成本、延迟、费用和透明度问题。

因此行业会关注 **Supply Path
Optimization（SPO，供应路径优化）**：买方希望找到更高效、更透明、更有价值的供应路径。

### 2. Header Bidding 改变了传统的竞价组织方式

在 Header Bidding 等机制中，Publisher 侧可以让多个需求来源参与竞争，再由
Publisher 的广告服务器或相关决策组件结合其他需求进行选择。

所以不能简单认为所有广告交易都只有一个 Exchange 负责唯一的最终决策点。

### 3. Private Marketplace（PMP）和 Deal 不完全等同于公开竞价（open auction）

买卖双方可以提前约定某些交易条件，例如可购买的库存、价格或参与资格。Deal
信息可以在竞价请求中传递，但具体执行规则取决于双方协议和平台实现。

### 4. 不同广告格式的数据和交付方式不同

Display、Video、CTV、Mobile In-App
都可能使用程序化交易，但广告请求、素材、播放、渲染、测量和身份信息的处理方式并不完全相同。

例如，视频广告可能涉及 VAST、广告 Pod、视频播放事件；CTV 还可能涉及
SSAI（服务器端广告插入）等机制。

### 5. 交易事件、曝光和计费事件必须区分

Bid、Win、Render、Impression、Billing
不应被当作同一事件。不同平台可能根据合同、广告格式和测量标准采用不同的计费或确认规则。

对 Data Engineer
来说，这直接影响事件建模（event modeling）、指标口径（metric definition）、数据对账（reconciliation）和收入分析。

## 七、从 Data Platform Engineer 的角度，应该重点理解什么？

如果你的工作是 Ad Tech Platform / Data
Engineering，学习这五个角色不只是为了记住行业术语，而是为了理解数据为什么产生、由谁产生、被谁使用。

建议从下面几个问题入手：

1. **事件从哪里产生？** Bid Request 是谁发出的？Impression
是由哪个系统或测量组件确认的？
2. **事件如何关联？** Request ID、Auction ID、Impression ID、Click
ID、Conversion ID 如何关联？哪些关联可能缺失？
3. **数据何时到达？** 竞价事件、曝光事件和转化事件的延迟特征是否不同？
4. **怎样避免重复和错误？**
重试、重复通知、迟到事件（late event）、丢失事件（lost event）如何处理？
5. **指标由谁定义？** DSP Spend、SSP Revenue、Publisher Revenue、Win
Rate、Fill Rate 的口径是否一致？
6. **如何做数据对账？**
买方花费、卖方收入和中间平台记录为什么可能不一致？
7. **隐私如何影响数据？**
用户标识（user identifier）、同意状态（consent status）、数据保留（data retention）和跨设备关联（cross-device linking）受到哪些限制？

一个很实用的练习是：选一条你熟悉的广告交易链路，画出从 Bid Request 到
Conversion 的事件流，并在每个节点标注产生系统、事件
ID、时间戳（timestamp）、数据消费者（data consumer）和可能的失败场景。

## 八、总结：记住五个角色的分工

| 角色 | 站在哪一边 | 核心任务 | 最关心的问题 |
| --- | --- | --- | --- |
| Advertiser | 买方 | 提供预算和营销目标 | 广告花得值不值？ |
| DSP | 买方 | 自动购买广告机会 | 买什么、向谁买、出多少钱？ |
| Ad Exchange | 交易连接方 | 组织竞价和交易 | 如何处理请求、出价和竞价结果？ |
| SSP | 卖方 | 管理并出售广告库存 | 如何更有效地卖出库存？ |
| Publisher | 卖方 | 提供媒体内容和广告位 | 如何提升广告收入并保护用户体验？ |

一句话总结：

**Advertiser 提供需求和预算，Publisher 提供内容和广告库存；DSP
代表买方做自动化采购，SSP 代表卖方管理库存销售，Ad Exchange
则帮助买卖双方通过标准化接口和竞价机制完成交易。**

理解这五个角色，是进一步学习
RTB、OpenRTB、广告数据架构、Measurement、Yield Optimization 和 AI
广告优化的基础。

------------------------------------------------------------------------

## 参考资料

本文以通俗解释为主，并参考 IAB Tech Lab / IAB
的公开技术材料。实际系统实现和商业关系可能因平台、交易类型及合同而不同。

1. **IAB Tech Lab --- OpenRTB**  
https://iabtechlab.com/standards/openrtb/\
介绍实时竞价的基本概念、OpenRTB 标准及版本信息。
2. **IAB Tech Lab --- OpenRTB 2.6 Specification**  
https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md\
了解 Bid Request、Bid Response、Impression、Site、App、Device、Deal
等对象，以及 Exchange 与 Bidder 的交互。
3. **IAB --- Data in Advertising: Ecosystem**  
https://data.iab.com/ecosystem.html\
了解 DSP、SSP、Exchange 等广告生态角色的定义。
4. **IAB Tech Lab --- Programmatic Supply Chain Working Group**  
https://iabtechlab.com/working-groups/programmatic-supply-chain-working-group/\
了解程序化广告供应链、交易透明度及相关标准工作。
5. **IAB Tech Lab --- CTV Programmatic Guide**  
https://iabtechlab.com/standards-old/ctv-programmatic-guide/\
作为进一步了解 CTV 程序化广告和视频广告请求的入门资料。

> 学习建议：先读本文建立整体概念，再阅读 OpenRTB 2.6 中的
> Introduction、OpenRTB Basics 和 Bid Request
> Specification。第一次不必逐字段通读规范；先理解消息在交易链路中的作用。
