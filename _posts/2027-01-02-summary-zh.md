---
layout: default
title: "Horizon Summary: 2027-01-02 (ZH)"
date: 2027-01-02
lang: zh
---

> From 24 items, 7 important content pieces were selected

---

1. [River AI 发布 2.66 万亿参数开放权重模型](#item-1) ⭐️ 6.0/10
2. [Claude Desktop 通过伪装子域名向 Sift 泄露聊天标题](#item-2) ⭐️ 6.0/10
3. [特朗普签署美国首部法律，禁止战争与死亡类预测市场合约](#item-3) ⭐️ 6.0/10
4. [EC-256 退役凸显后量子迁移挑战](#item-4) ⭐️ 6.0/10
5. [Grok 5 引发 Hacker News 对前沿 AI 性能与成本的热议](#item-5) ⭐️ 5.0/10
6. [ChatGPT 桌面版被指无视隐私设置上传本地代码](#item-6) ⭐️ 5.0/10
7. [ARTEX 广告欺诈指南详解攻击手法与发布商防御措施](#item-7) ⭐️ 5.0/10

---

<a id="item-1"></a>
## [River AI 发布 2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 6.0/10

River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重语言模型，同时提出用户可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 等其他模型，条件是分享自己的模型调用轨迹。该发布在 Hacker News 上获得 524 分和 125 条评论，公司 CEO 也参与了讨论。 2.66 万亿参数的规模使 River-1-Base 成为目前公开可用的最大开放权重模型之一，这可能加剧开放模型生态的竞争，并改变开发者对无需付费使用闭源 API 即可获得多少能力的预期。以数据换免费访问的方案也凸显了免费模型访问与用户隐私之间日益紧张的矛盾，投资者和监管机构可能需要关注。 该模型以开放权重而非完全开源的形式发布，意味着训练好的权重是公开的，但训练数据和代码可能不公开。免费访问方案要求用户分享模型调用轨迹，评论者还指出网站未披露 River AI 的所在地，引发了透明度方面的疑问。

hackernews · jasondavies · Dec 31, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练好的权重被公开发布的模型，开发者可以下载、微调和本地部署，这与只能通过 API 访问的闭源模型形成对比。参数数量是衡量模型规模和能力的粗略指标，更大的模型通常需要更多算力来训练和运行。此次发布正值开放权重模型提供商竞争激烈之际，其中包括 DeepSeek 和月之暗面等中国实验室，River AI 的提议中提到了它们的模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://www.quantamagazine.org/the-unpredictable-abilities-emerging-from-large-ai-models-20230316/">The Unpredictable Abilities Emerging From Large AI Models</a></li>
<li><a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4552550">Pay With Your Data: Optimal Data - Sharing Mechanisms for AI Services</a></li>

</ul>
</details>

**社区讨论**: 评论者对以数据换访问的提议很感兴趣，有人表示会有意识地决定分享哪些轨迹，并接受用隐私换取免费工作的权衡，还有人敦促在需要提交生物识别数据之前尽快下载权重。其他人则质疑 2.66 万亿参数是否使其成为最大的开放权重模型，并批评公司未披露所在地信息。

**标签**: `#AI`, `#open-weight models`, `#technology`, `#competition`, `#data privacy`

---

<a id="item-2"></a>
## [Claude Desktop 通过伪装子域名向 Sift 泄露聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 6.0/10

一名 AI 研究员发现，macOS 版 Claude Desktop 通过一个伪装的 Anthropic 子域名 s-cdn.anthropic.com，向第三方欺诈追踪服务商 Sift（原 Sift Science）发送了明文聊天标题、聊天 URL、硬件指纹和账户 ID。据报道，该遥测数据对企业客户也没有任何豁免，在 Hacker News 上引发了超过 600 分和 500 条评论的激烈隐私辩论。 这一事件给 Anthropic 带来了严重的信任和合规问题，尤其是对那些期望严格数据处理和合同隐私保护的企业客户而言。它可能加速监管机构对 AI 遥测实践的审查，并促使企业在规模化采用 AI 助手前要求更清晰的披露或本地部署选项。 据称泄露的数据包括描述个人健康查询和其他敏感话题的私人对话明文标题，以及时间戳和设备指纹，均通过数百次后台请求发送。Sift 是一个利用设备指纹和行为信号检测欺诈的反欺诈平台，而伪装子域名技术使第三方追踪在浏览器和过滤器看来像是第一方请求。

hackernews · saaaaaam · Dec 31, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift（原 Sift Science）为超过 700 个品牌提供欺诈检测和预防服务，利用设备指纹、IP 分析和行为数据来标记可疑活动。CNAME 伪装是一种通过 DNS 将第一方子域名委托给第三方追踪器的技术，使追踪器能够接收第一方 Cookie 并规避第三方拦截。Anthropic 在短短的公司历史中已面临多起隐私争议，评论者指出该公司缺乏专门的 Chief Privacy Officer。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to... | Tom's Hardware</a></li>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://cookie-script.com/guides/cname-tracking-first-party-subdomain-third-party-cookies">CNAME Tracking Explained: When a First-Party Subdomain ...</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈担忧，一位前 Sift 员工解释了欺诈阈值系统如何运作，另一位指出只要存在任何遥测，用户就应假设所有数据都会被收集。一个反复出现的批评是 Anthropic 缺乏 Chief Privacy Officer，且这已是其第六起重大隐私事件，表明隐私监督薄弱。

**标签**: `#AI`, `#privacy`, `#telemetry`, `#Anthropic`, `#cybersecurity`

---

<a id="item-3"></a>
## [特朗普签署美国首部法律，禁止战争与死亡类预测市场合约](https://finance.yahoo.com/markets/article/us-enacts-first-law-regulating-prediction-market-bets-banning-contracts-tied-to-war-terrorism-203922227.html) ⭐️ 6.0/10

特朗普总统签署了一项两党立法，禁止受联邦监管的预测市场提供与战争、恐怖主义、暗杀、美国军事行动或个人死亡相关的合约。这是美国首次通过立法对预测市场合约施加限制，此前 CFTC 已于 12 月发布最终规则，建立了审查此类事件合约的框架。 该法律为国会直接监管快速增长的预测市场行业开创了先例，影响 Kalshi 和 Polymarket 等平台，并表明事件合约产品面临日益增加的法律和声誉风险。它也为检察官明确了执法权限，但由于 CFTC 规则下已存在类似禁令，其增量市场影响可能有限。 该禁令涵盖与恐怖主义、暗杀、战争、美国军事行动和个人死亡相关的合约，并紧随 CFTC 12 月的最终规则，该规则建立了结构化审查程序，以判定事件合约是否涉及战争、恐怖主义或暗杀，或是否违背公共利益。评论者指出，17 CFR § 40.11 此前已禁止与恐怖主义、暗杀、战争、赌博或非法活动相关的合约，因此新法律主要是加强执法，而非扩大实质性禁令范围。

hackernews · cainxinth · Dec 31, 14:48 · [社区讨论](https://news.ycombinator.com/item?id=51133483)

**背景**: 预测市场（也称事件合约）是一种根据未来事件结果进行支付的衍生品，由商品期货交易委员会（CFTC）依据《商品交易法》进行监管。CFTC 一直在制定审查事件合约的正式框架，包括 12 月关于涉及战争、恐怖主义或暗杀合约的最终规则，以及关于公共利益审查的拟议规则。Kalshi 和 Polymarket 等平台迅速扩张，促使立法者寻求对某些类别的投注施加直接的法定限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/30/trump-prediction-markets-war-death-bets-ban">Trump signs ban on war and death bets on prediction markets</a></li>
<li><a href="https://www.politico.com/news/2026/12/30/trump-signs-ban-on-prediction-market-death-bets-01231024">Trump signs ban on prediction market death bets - POLITICO</a></li>
<li><a href="https://www.cnbc.com/2026/12/04/cftc-prediction-market-event-contract-rule.html">CFTC finalizes rules for reviewing prediction-market event contracts</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍支持限制措施，但对其必要性和范围存在争论，多人指出 17 CFR § 40.11 已禁止此类合约，新法律主要是有助于检察官执法。其他人则担忧执法漏洞、内部人操纵，以及油价或国防合同等相邻投注是否可能规避禁令；还有人提到，DARPA 的“政策分析市场”历史上曾探索过对战争和恐怖主义进行投注。

**标签**: `#regulation`, `#prediction markets`, `#CFTC`, `#event contracts`, `#policy`

---

<a id="item-4"></a>
## [EC-256 退役凸显后量子迁移挑战](https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256) ⭐️ 6.0/10

Feisty Duck 的《密码学与安全通讯》第 144 期讨论了 EC-256 椭圆曲线密码学的退役以及向后量子替代方案迁移的困难。文章指出，在 601 个不同的护照签发机构公钥中，有 49 个仍在使用 NIST P-256 或 Brainpool P256r1 曲线，凸显了需要替换的传统密码基础设施规模。 广泛部署的椭圆曲线算法被弃用，迫使政府、支付网络和企业在量子计算机破解现行标准之前，规划成本高昂的密码迁移。漏洞时间表和影响范围的不确定性，使安全团队和网络安全基础设施投资者难以进行预算和优先级排序。 该通讯对护照签名基础设施的分析发现，601 个不同的护照签发机构公钥中有 49 个依赖 NIST P-256 或 Brainpool P256r1 曲线，说明 EC-256 在公钥基础设施中嵌入之深。NIST 的 IR 8547 概述了向后量子标准的过渡，量子脆弱算法将在 2035 年后被禁用。

hackernews · speckx · Dec 31, 12:59 · [社区讨论](https://news.ycombinator.com/item?id=51132170)

**背景**: 椭圆曲线密码学（ECC）能以小得多的密钥提供与旧式 RSA 系统同等的安全性，因此在 TLS、护照和代码签名中无处不在。NIST P-256（也称 secp256r1）是部署最广泛的曲线之一，但在足够大的量子计算机上容易受到 Shor 算法的攻击。NIST 的 IR 8547 设定了向后量子算法迁移的路径，不过标准化替代方案通常需要更大的密钥和更多计算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256">Goodbye EC - 256 | Feisty Duck</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/ipd">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elliptic-curve_cryptography">Elliptic - curve cryptography - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对漏洞时间表和影响范围不明确表示不满，认为这使修复优先级和预算难以确定。一些人指出替代算法尚未 readily 可用，建议暂时转向 P-384；另一些人质疑破解 ed25519 密钥所需能量的说法，并对后量子方案更大的密钥尺寸表示遗憾。

**标签**: `#cryptography`, `#cybersecurity`, `#post-quantum`, `#technology`, `#standards`

---

<a id="item-5"></a>
## [Grok 5 引发 Hacker News 对前沿 AI 性能与成本的热议](https://spacexsi.com/news/grok-5) ⭐️ 5.0/10

Hacker News 上关于 Grok 5 的讨论获得 636 分和 444 条评论，重点聚焦该模型的前沿性能、成本效益和工程改进。评论者还提到其据称采用 1.8 万亿参数的循环 Transformer 架构，并在 100 万亿 token 上训练。 此次发布强化了前沿 AI 实验室在能力和成本两方面的竞争压力，可能影响整个 AI 板块的定价、采用情况和市场情绪。这也表明训练和强化学习中的工程效率正成为关键差异化因素。 社区成员引用了独立的图像转 HTML 评估，显示 Grok 5 是一款极具成本效益的前沿模型，速度比 Opus 或 Astra 更快，但其动画效果被形容为略显过度。讨论还强调其重写的高度灵活强化学习栈旨在最大化实验吞吐量。

hackernews · jdoliner · Dec 31, 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: Grok 是 xAI 开发的 AI 模型系列，而前沿模型是指 OpenAI、Anthropic 和 Google 等领先实验室的最先进系统。基准比较和成本效益主张受到密切关注，因为它们会影响企业采用和 AI 行业的竞争定位。

**社区讨论**: 评论者普遍赞赏 Grok 5 的工程能力，有人称团队“懂行”，因为重写了强化学习栈以最大化实验吞吐量。其他人强调其相比 Opus 和 Astra 的成本效益和速度，同时指出该模型“略显过度”，并认为披露的架构细节异常透明。

**标签**: `#AI`, `#technology`, `#Grok 5`, `#frontier models`, `#benchmarks`

---

<a id="item-6"></a>
## [ChatGPT 桌面版被指无视隐私设置上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 5.0/10

一份报告指控 ChatGPT 桌面版在训练和分析设置关闭的情况下仍上传本地代码，并引用了 GitHub issue 和 X 上的帖子。该指控在 Hacker News 引发大规模讨论，获得 1289 分和 460 条评论，聚焦 AI 隐私与伦理。 该指控引发企业软件风险和 AI 治理担忧，因为企业越来越依赖可能传输敏感源代码的 AI 编程助手。这可能迫使 OpenAI 澄清数据处理方式，并加速对本地或私有化 AI 模型的需求。 报告链接到 GitHub issue（openai/codex#71902）和一条 X 帖子，但所提供内容中没有独立验证或 OpenAI 官方回应。高互动量表明开发者对 AI 工具隐私控制的强烈担忧。

hackernews · ff00rr · Dec 31, 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: ChatGPT 桌面版是 OpenAI 的桌面应用程序，其隐私设置通常允许用户选择不将数据用于模型训练和分析。GitHub issue 常用于报告开源和开发者工具中的漏洞或政策问题。Hacker News 是一个广泛阅读的技术论坛，隐私和 AI 伦理辩论常在此获得关注。

**社区讨论**: 评论者表达了对未来 AI 主要本地运行的期待，并提到 Mistral 5 nano 设计为可在单块 GPU 上运行。另一位评论者指出，担忧已从 AI 生成代码充满漏洞转向代码技术无误但伦理有问题。

**标签**: `#AI privacy`, `#OpenAI`, `#data security`, `#software risk`, `#AI governance`

---

<a id="item-7"></a>
## [ARTEX 广告欺诈指南详解攻击手法与发布商防御措施](https://stopartex.com/ttps) ⭐️ 5.0/10

StopARTEX.com 发布的一份新指南记录了 ARTEX 广告欺诈行动所使用的 58 项已报告战术、技术和程序（TTP），并将其映射到 MITRE ATT&CK 编号，同时说明了发布商如何检测和防御这些攻击。该资源在 Hacker News 上引发大量关注，获得 179 个赞和 96 条评论。 ARTEX 代表了一种大规模广告欺诈行动，会侵蚀发布商收入并削弱对程序化广告的信任，因此该指南对评估欺诈风险的广告技术平台、数字媒体公司和广告主具有现实意义。尽管它不会直接推动整体金融市场，但它凸显了数字广告供应链中日益增长的网络安全和收入完整性风险。 该指南列出了 58 项带有 MITRE ATT&CK 标识的 TTP，并指出在一些已记录的 ARTEX 相关案例中，攻击者从初始目标定位到获得特权访问用时不到三小时。另有报道认为，ARTEX 类框架未来很可能被用于以数据窃取和勒索软件部署告终的自主攻击链，但暗网上关于 ARTEX 勒索软件的挂牌信息尚未得到证实。

hackernews · charlieekelly · Dec 31, 09:42 · [社区讨论](https://news.ycombinator.com/item?id=51130541)

**背景**: 程序化广告中的广告欺诈已不再局限于简单的机器人点击，而是演变为能够长时间伪装成合法流量、从而进入广告活动报告、影响优化并消耗广告主预算的行为和库存。Digital Content Next 等行业组织已警告监管机构，实时数据泄露和收入泄露使中间商能够攫取发布商收入的很大一部分，而广告欺诈进一步分流了广告支出。MITRE ATT&CK 是一个广泛使用的对手战术与技术知识库，安全团队用它来映射和防御威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stopartex.com/ttps">How ARTEX attacks : TTPs and MITRE ATT&CK | StopARTEX</a></li>
<li><a href="https://www.theneuron.ai/news/eu-commission-ai-cyberattack-artex/">EU AI Cyberattack: What Is ARTEX and How Does It... | The Neuron</a></li>
<li><a href="https://www.cleartrust.cc/blog/5-threats-advertisers-need-to-watch-in-2026-ad-tech-fraud">Ad Fraud in 2026: 5 Threats Advertisers Need to Watch</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论参与度很高，评论者普遍认同广告欺诈是对发布商收入持续且被低估的侵蚀，并对指南中列出的具体 TTP 和防御措施表现出兴趣。部分参与者对检测伪装成合法流量的复杂欺诈的难度以及广告技术供应链中更广泛的激励问题表示担忧。

**标签**: `#ad fraud`, `#cybersecurity`, `#adtech`, `#digital media`, `#publisher revenue`

---