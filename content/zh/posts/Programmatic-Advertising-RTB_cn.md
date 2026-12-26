---
title: "数字广告基础（二）：程序化广告与实时竞价：Programmatic Advertising 和 RTB"
date: 2026-12-26T11:00:00-06:00
draft: false
author: Author
categories: ["广告技术"]
tags: ["adtech", "programmatic", "rtb", "openrtb"]
description: "说明程序化广告和 RTB 的关系，以及一次 Bid Request 到 Impression 的实时竞价流程。"
ShowToc: true
---

> 第 1 周阅读材料。上一篇已经介绍过广告主、媒体、DSP、SSP、Ad Exchange 分别是谁。本篇只讲两件事：广告怎样用机器自动买卖，以及一次实时竞价从请求到展示如何走完。

读完应能回答：

1. 程序化广告（Programmatic Advertising）和实时竞价（RTB）是什么关系？
2. 一次 Bid Request → Bid Response → Auction → Impression 中间发生了什么？
3. 一价拍卖（First-price Auction）、出价率（Bid Rate）、胜出率（Win Rate）分别在量什么？

## 先用一个场景

小明打开新闻 App，页面上出现一块广告位（ad placement）。媒体希望这块位置马上卖掉。某个品牌希望自己的广告出现在合适的人面前。

如果靠人工，媒体销售要提前和广告主谈好：买哪几天、哪个位置、多少钱。这种方式叫直客销售（direct sales），合同文件通常是投放订单（insertion order）。它适合提前锁定的量，跟不上「这一次打开、这一块位置、这一个用户」的即时买卖。

程序化广告要解决的，就是把这种即时买卖交给系统完成。

## 程序化广告是什么

程序化广告指用自动化系统完成广告库存（ad inventory）的买卖，而不是每次都靠人工下单、传素材、对账。

这里的「库存」不是仓库里的货，而是媒体可以拿出来卖的一次次展示机会（impression opportunity）。小明这一次打开 App、这一块广告位即将展示，就是一次可以出售的机会。

IAB Tech Lab 的 [OpenRTB 标准页](https://iabtechlab.com/standards/openrtb/) 把实时竞价放在程序化交易里说明：单次广告展示可以当场拿出来竞价，做法类似金融市场的即时撮合。程序化是更大的买卖方式；RTB 是其中「当场拍卖每一次展示」的那一种。

常见的程序化成交大致有三类：

| 类型 | 英文 | 怎么成交 |
|------|------|----------|
| 公开实时竞价 | open auction / RTB | 一次展示当场询价，多家买方出价，按拍卖规则选出结果 |
| 私下交易市场 | Private Marketplace（PMP） | 买卖双方先约定库存、价格或参与资格，再走程序化通道 |
| 程序化保量 | Programmatic Guaranteed | 价格和量事先谈定，用程序化系统执行投放 |

OpenRTB 2.6 把事先约定条件的购买叫做交易约定（Deal）：媒体与席位（Seat）按特定条款购买展示。Seat 是真正拥有预算（budget）、并通过出价系统去拿展示的一方，可以是广告主，也可以是代理商（agency）。

所以：程序化广告包含 RTB，但不只等于 RTB。先把公开实时竞价走通；Deal 和 PMP 知道「事先谈条件、仍用机器执行」即可。

## RTB 是什么

OpenRTB 2.6 对 RTB 的定义是：在用户还在等待时，对单次展示进行实时出价。

一次 RTB 通常只有几十到几百毫秒。系统要在用户看到广告位之前，完成询价、出价、比较和返回结果。

IAB 2024 年的行业要求文档写明：OpenRTB（也常直接叫 RTB）是 SSP、DSP 和 Header Bidding 系统之间管理广告请求与拍卖（auction）出价的最常用协议（protocol）。注意两层意思：

- **RTB**：这种当场拍卖展示机会的交易方式。
- **OpenRTB**：买卖双方传递竞价消息时用的标准格式。它本身不是某一家 DSP 或 SSP。

参与拍卖、争夺展示机会的一方，OpenRTB 叫做出价方（Bidder）。日常语境里，DSP 就是买方这边最常见的 Bidder。

## 一次 RTB 按时间怎么走

OpenRTB 第 2 节描述的基本顺序是：广告请求（ad request）从媒体的网站或 App 产生；供应方把竞价请求（bid request）发给各个 Bidder；返回的出价按当时的拍卖规则评估；选出赢家（winner）；赢家收到胜出通知（win notice）。

用小明的例子，可以记成下面这条链：

```text
小明打开新闻 App
        │
        ▼
出现一次展示机会
        │
        ▼
媒体侧发出广告请求
        │
        ▼
SSP / Exchange 整理机会，向多家 DSP 发出 Bid Request
        │
        ▼
各家 DSP 返回 Bid Response：出价，或不出价（no-bid）
        │
        ▼
Auction：按规则比较有效出价，选出这一跳的结果
        │
        ▼
胜出结果回到媒体侧，决定是否展示这支广告
        │
        ▼
广告实际渲染（rendering）成功后，才形成 Impression
```

下面按四步展开。

### 1. Bid Request：卖方在问「这次机会你买不买」

竞价请求由 Exchange 或其他供应源（supply source）发给 Bidder。OpenRTB 规定，一条 Bid Request 至少要有：

- 这次请求或拍卖的唯一 ID；
- 至少一个展示对象（Imp），说明这次要卖的是哪一次展示。

每个 Imp 需要说明这次展示接受哪种形态，例如横幅（banner）、视频（video）、音频（audio）或原生广告（native ad）。一次出价只会对应其中一种形态。

Note： 原生广告（native ad） 是一种看起来像周围内容的广告，而不是一块单独的横幅或插屏。

请求里通常还会带上帮助买方判断的上下文（context）：

- 网站（Site）或 App；
- 设备（Device）；
- 用户（User）；
- 媒体与内容信息。

还有两个和「来得及、卖得掉」直接相关的字段：

- **tmax**：Exchange 允许出价返回的最长时间，单位是毫秒，包含网络延迟（latency）。超过这个时间的返回，按超时处理。
- **bidfloor**：这次展示的最低出价，按千次展示成本（CPM）计。低于底价的出价通常进不了有效比较。

OpenRTB 还用拍卖类型字段 `at` 告诉买方这次怎么定价：`1` 是一价，`2` 是二价加价。读真实请求时，以这条请求里的 `at` 为准。6

可以把 Bid Request 理解成一张机会说明书：现在有一次展示；它出现在什么环境；格式是什么；最低要出多少；你有多少毫秒回答。

### 2. Bid Response：买方回答「我出多少、出哪支广告」

DSP 收到请求后，会在时限内做几件判断：

- 请求是否完整、是否还来得及；
- 这次机会是否符合某个正在投放的广告活动（campaign）；
- 预算、频次上限（frequency cap）、投放节奏（pacing）是否还允许买；
- 这次展示值多少钱；
- 用哪一支素材（creative）。

判断通过，就返回 Bid Response，里面带上出价（bid）和价格。判断不通过，或决定不买，就不出价。OpenRTB 写明，空的竞价响应是表示 no-bid 的一种方式；对合法请求且没有内容返回时，常用 HTTP 204。

出价里的价格，多数是扣过买方费用后的净价（net price）。如果走的是事先谈好的 Deal，响应里通常还会带上 Deal ID。

素材可以写在出价里，也可以等胜出后再取。无论哪种，这时都还只是「愿意买」，广告还没有出现在小明的屏幕上。

### 3. Auction：卖方按规则比较出价

拍卖是卖方拿到一批出价之后，决定接受哪些、放弃哪些的过程。IAB 2026 年的拍卖术语说明特别提醒：比较很少只看价格。各方还会检查：

- 出价是否在超时前到达、格式是否合法；
- 价格是否达到底价；
- 席位、广告主、品类是否在允许名单里；
- Deal 条件是否满足；
- 素材是否符合媒体的屏蔽规则（block rule）。

通过这些检查的出价，才进入价格比较。选出的赢家，是这一跳拍卖的结果。媒体自己的广告服务器（ad server）后面还可能再比较直客广告或其他渠道的出价，所以 Exchange 里赢了，不等于广告最后一定展示。

### 4. Impression：广告真正展示给用户

赢家会收到 win notice。OpenRTB 的最佳实践写明：win notice 的基本含义是「你赢了这次拍卖」。它本身不等于广告已经送到设备上，也不等于这次展示已经可计费（billable）。

广告真正渲染之后，才进入展示认定。用户已经离开页面、播放失败，或者媒体改选了别的广告时，拍卖赢家也可能最终没有形成 Impression。

因此要把下面几件事分开：

| 事件 | 英文 | 含义 |
|------|------|------|
| 出价 | Bid | DSP 愿意为这次机会出的价格 |
| 胜出 | Win | 这次拍卖选中了该出价 |
| 渲染 | Ad Render | 素材被交付或画到屏幕上 |
| 展示 | Impression | 按约定的测量或计费规则认定的一次曝光 |
| 点击 | Click | 用户点击了广告 |
| 转化 | Conversion | 用户完成购买、注册或其他目标行为 |

后面如果还有计费通知（billing notice），它表示花费应当入账。OpenRTB 把 win notice 和 billing notice 分开：前者告诉买方出价算法「这次赢了」，后者告诉买方「这笔钱该记上」。失败通知（loss notification）则告诉没赢的买方原因。

## 一价拍卖怎么定价

一价拍卖的规则很直接：赢的人按自己的出价付钱。

OpenRTB 用清算价宏 `${AUCTION_PRICE}` 把成交价传回买方。规范里的例子是：

| 出价 | 一价拍卖下的 `${AUCTION_PRICE}` |
|------|--------------------------------|
| 1.00 美元，并且胜出 | 1.00 美元 |
| 0.90 美元，没有胜出 | 空 |

对照一下二价加价（second-price plus）：规范举例里，出价 1.00 美元的赢家，清算价可以是第二高价再加 0.01，例如 0.91 美元。一价没有这层「按别人的价格成交」。

对 DSP 来说，一价意味着出价更接近真实愿意支付的价格：出高了，赢了也要按高价付；出低了，可能直接输掉。第 1 周先记住成交规则即可，出价算法留到后面。

当前公开市场里，一价是常见做法。OpenRTB 仍保留 `at` 字段，因为不同 Exchange 可以采用不同拍卖类型。

## Bid Rate 和 Win Rate 在量什么

这两个比率都从请求日志里算出来，但分母不同。

**出价率**：收到的竞价请求里，有多少比例真正出了价。

```text
Bid Rate = 出价次数 / 收到的 Bid Request 次数
```

Bid Rate 低，可能是定向太窄、预算花完、请求质量差，或 DSP 主动放弃了大量机会。它描述的是「看过之后买不买」，还不是「买了之后赢不赢」。

**胜出率**：已经出价的次数里，有多少比例赢了拍卖。

```text
Win Rate = 胜出次数 / 出价次数
```

Win Rate 低，可能是出价不够高、素材或品类被拒、超时，或上游还有最终选择。它描述的是「出了价之后赢没赢」。

两者都还不是展示率。Win 之后还要渲染成功，才可能记成 Impression。算指标时先写清分母：请求、出价、胜出、展示，四层不能混用。

## 先记住的判断

1. 程序化广告是用系统自动买卖展示机会；RTB 是其中对单次展示做实时拍卖的方式。
2. OpenRTB 是传递 Bid Request 和 Bid Response 的标准，不是某一家交易平台。
3. Bid Request 描述机会；Bid Response 给出价格或 no-bid；Auction 选出这一跳的结果；Impression 要等广告真正展示。
4. 一价拍卖下，赢家按自己的出价付款。
5. Bid Rate 看请求里有多少出了价；Win Rate 看出价里有多少赢了。

## 参考材料

1. [OpenRTB 标准页](https://iabtechlab.com/standards/openrtb/)：RTB 的定义，以及程序化即时拍卖的说明。
2. [OpenRTB 2.6](https://iabtechlab.com/wp-content/uploads/2022/05/OpenRTB-2.6.pdf)：第 1.5 节术语，第 2 节基本交互，第 3.2.1 节 BidRequest（含 `at`、`tmax`），以及 Imp 的 `bidfloor`。本周优先读 BidRequest、BidResponse、Imp。
3. [OpenRTB 2.6 规范文本](https://github.com/InteractiveAdvertisingBureau/openrtb2.x/blob/main/2.6.md)：与上一份 PDF 对应的可读版本。
4. [Digital Advertising Industry Requirements 1.0](https://iabtechlab.com/wp-content/uploads/2024/10/Digital-Advertising-Industry-Ad-System-Requirements-Version-1.0.pdf)：Glossary 中的 OpenRTB / RTB 定义。
5. [Programmatic Auction Definitions](https://iabtechlab.com/wp-content/uploads/2026/01/Programmatic-Auction-Definitions-For-PSC-WG-Review.pdf)：2026 年 1 月公开征求意见稿。可对照 Auction、Bid Response、Final Auctioneer 等词；字段级实现仍以 OpenRTB 规范为准。

> 学习建议：先用小明打开 App 的例子把四步讲顺，再打开 OpenRTB 2.6，只看 BidRequest、Imp、BidResponse 三个对象。
