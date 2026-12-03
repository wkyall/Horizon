---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 39 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Raschka 分析：开放权重模型落后闭源多远](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax M4 技术报告：2.74 万亿参数、100 万上下文](#item-tech-news-2) ⭐️ 8.0/10
3. [Tailscale v1.106 为 WireGuard 组网引入后量子密钥交换](#item-tech-news-3) ⭐️ 8.0/10
4. [Cloudflare 公布 2027 年全面后量子路线图](#item-tech-news-4) ⭐️ 8.0/10
5. [八家科技公司联合支持加速后量子密码迁移](#item-tech-news-5) ⭐️ 8.0/10
6. [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](#item-tech-news-6) ⭐️ 8.0/10
7. [Prelude 9B 以 Apache 2.0 全开放发布](#item-tech-news-7) ⭐️ 7.0/10
8. [NixOS 26.11 发布公告](#item-tech-news-8) ⭐️ 7.0/10
9. [国内首起 AI 涉黄获刑案二审改判罪名，刑期维持](#item-tech-news-9) ⭐️ 7.0/10
10. [工信部拟禁止人形机器人诱导情感依赖](#item-tech-news-10) ⭐️ 7.0/10
11. [深度求索发布 AI 风险管理政策摘要，设权重开源三档标准](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 关联机构向特朗普媒体贷款 4.5 亿美元](#item-finance-news-1) ⭐️ 8.0/10
2. [CFTC 拟收紧预测市场营销与激励计划监管](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Raschka 分析：开放权重模型落后闭源多远](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 于 12 月 3 日发表博文《How Far Behind Are Open-Weight Models?》，以基准对比的方式评估开放权重模型与闭源前沿模型之间的能力差距；这是一篇分析文章，并非新模型的发布。文章的重点在于模型评测：开放权重模型相对闭源模型落后多少，以及这种比较本身是否可靠。由于原文正文未包含在素材中，文中给出的具体落后月数、参评模型和测试项目都无法在此核实。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景」** 开放权重模型指权重可下载、可自行部署和微调的模型，与只能通过托管接口使用的闭源模型相对。讨论两者差距时，常以基准测试分数衡量能力，但基准分数并不直接等同于特定实际任务中的可用性。

**「对选型团队的实际影响」** 对实际选型的团队来说，模型间的差距大小往往不如单位任务成本和许可条件关键：有评论者报告，通过美国服务商使用 DeepSeek Flash 1017 并命中缓存时，约每美元可获得 1 亿 token，非重度使用月支出约 7 美元，只在需要高负载任务时才改用 Kimi 或 GLM。外部对比也显示，2026 年 GLM 5.3、Kimi K3 与 DeepSeek V4 Pro 各有取舍：GLM 5.3 在能力、价格与速度间求平衡，Kimi K3 基准分数更高但价格更贵，DeepSeek V4 Pro 的 API 运行成本最低。因此团队更应以自身任务负载和许可证条款做小规模实测，而不是仅凭公开榜单名次决定采用哪个模型。

**「社区讨论」** 评论者对“落后多久”的估算与“竞赛”框架本身都有分歧：有人根据图表推算，认为最强开放权重模型已接近某个闭源版本，差距约为 6–7 个月，而不是文中的数值，并称闭源实验室自 9 月以来性能曲线明显加速，而开放权重模型尚未出现同样的拐点；也有人批评基准分数竞赛忽略了旧模型配合适当护栏已足以解决许多实际任务。另有评论者提供了成本经验：在支持缓存命中的美国服务商上使用 DeepSeek Flash 1017，约合每美元 1 亿 token、每月约 7 美元，并有人主张闭源实验室同样在吸收开放模型的创新，例如 DeepSeek R1 论文中的 GRPO。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fullstack.com/blog/best-open-weight-llm-for-enterprise-in-2026-glm-5-3-vs-kimi-k3-vs-deepseek-v4-pro">Best open-weight LLM 2026: GLM 5.3 vs Kimi K3 vs DeepSeek</a></li>
<li><a href="https://www.optimnow.io/post/open-weight-model-pricing-deepseek-qwen-kimi-glm">DeepSeek, Qwen, Kimi &amp; GLM Pricing (2026): Open-Weight Model ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open source AI`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [MiniMax M4 技术报告：2.74 万亿参数、100 万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称这是一款原生多模态 MoE 模型，总参数 2.74 万亿、每 token 激活 660 亿，支持 100 万 token 上下文；模型权重尚未公布。官方称其在长周期编程和智能体任务上处于开源模型前列，并在华为升腾 950DT 上实现单芯片解码吞吐 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。官方还称 M4 在 950DT 上的服务效率显著优于 GB300 上的对比模型，但这些性能与效率数据均为厂商主张，尚待独立验证。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）模型在推理时只激活总参数中的一部分，因此“总参数”衡量的是模型容量，而“每 token 激活参数”更直接决定单次前向计算量；这也解释了为何 M4 可以标称 2.74 万亿总参数，却每次只激活 660 亿参数。原生多模态则表示模型从训练阶段起就联合处理多种输入模态，而不是在纯文本模型之外再拼接视觉或音频模块。

**「对部署选型的影响」** 对计划自建推理服务的企业来说，官方给出的升腾 950DT 单芯片解码 1589 tps、每用户 100 tps 数据，意味着在 HBM 容量约为 GB300 一半的国产芯片上实现高吞吐服务是一条可行路径；但这些均为厂商自测结果，且模型权重尚未公布，实际选型前需在自有负载上复现，并考虑其依赖 950DT 与 T-Head 玄武 M890 SuperNode 的特定软硬件栈。

**「社区讨论」** 评论区对性能宣传存在分歧：有用户称 M2、M3 曾明显针对基准过拟合、实际使用不及预期，建议对 M4 保持谨慎；也有人认为技术报告细节丰富，并引述官方博客称 M4 在华为 950DT 上的吞吐效率高于 GB300。前者属于个人使用经验，后者仍是厂商说法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#Mixture-of-Experts`, `#AI hardware`, `#model release`

---

<a id="item-tech-news-3"></a>
### [Tailscale v1.106 为 WireGuard 组网引入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 在其基于 WireGuard 的组网中加入后量子密钥交换，使升级到该版本的用户在协商临时会话密钥时具备抗量子计算解密的能力。该改动只覆盖密钥交换环节，WireGuard Noise 握手中的身份认证仍依赖曲线密码，因此并不是完整的后量子安全。现有材料未说明采用的具体算法、默认是否启用，以及混合版本节点之间的协商行为。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** WireGuard 的握手基于 Noise 协议框架，使用 Curve25519（X25519）完成密钥协商与身份认证。所谓“先收集、后解密”（HNDL）攻击，是指攻击者今天记录加密流量、待量子计算机成熟后再行解密，这促使厂商优先把后量子算法放进密钥交换环节。相比之下，认证环节的后量子替代方案尚未成熟，这也是此类改动的共同限制。

**「影响」** 对运维者而言，这次升级不应被当作完整的后量子迁移：它保护的是会话密钥协商，身份认证仍依赖曲线密码，评估量子风险时需要把认证层单独计入。

**「社区讨论」** 评论者 tptacek 认为，这一改动让临时密钥交换具备抗量子能力，但并未覆盖 WireGuard Noise 握手的全部安全属性，其理论上的中间人风险不在 HNDL 攻击范围之内。另一位评论者 thadt 则指出，认证环节仍要靠曲线密码，即便 Signal 的 PQXDH 也用 X25519 做认证，因此这块的替换仍处于探索阶段。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#networking security`

---

<a id="item-tech-news-4"></a>
### [Cloudflare 公布 2027 年全面后量子路线图](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子化，将其互联网基础设施的加密迁移到抗量子方案。该目标目前是公司公布的路线图承诺，而非已经完成或经独立验证的迁移。对通过 Cloudflare 提供 TLS 服务的站点和开发者而言，这意味着未来需要跟进其具体技术细则和兼容性要求。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学指为抵御未来量子计算机攻击而设计的公钥密码体系，当前迁移通常意味着在 TLS 等协议中引入新算法，同时保留与经典算法的兼容过渡。Cloudflare 并非从零开始：其 HN 讨论中的说法称，Cloudflare Tunnel 早已采用后量子加密，并已将后量子保护延伸到源站；同日的 CNBC 报道则显示，Anthropic、微软等公司也在敦促行业加快后量子迁移。

**「对现有部署的影响」** Cloudflare 表示，访客到其边缘网络的连接现已使用后量子加密，因此使用 Cloudflare 的站点无需先升级源站，就能为这部分连接提供后量子保护。未使用 Cloudflare 的团队不会自动获得同等保护，仍需自行确认负载均衡器和 Web 服务器是否支持混合或后量子密钥交换，并据此安排迁移。

**「社区讨论」** 评论中的主要争论是：后量子算法是为抵御量子攻击设计的，未必能回应“AI 已具备超强密码分析能力”这一担忧；另有评论援引对标准化过程可能引入弱化密码的批评，提醒保持怀疑。还有意见强调，不应因 Cloudflare 的迁移而放松自身安全建设，非 Cloudflare 用户也应维护去中心化与安全的兼容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post - quantum encryption push</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#TLS`, `#internet infrastructure`, `#security migration`

---

<a id="item-tech-news-5"></a>
### [八家科技公司联合支持加速后量子密码迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 发表联合声明，强烈支持美国政府敦促各组织尽快采用 NIST 后量子密码（PQC）标准算法并加速迁移的指导意见，并表示将协助各组织和政府在互联网上实施这一转变；这是一项行业政策背书，而非新的算法或产品发布。声明援引的背景是美国国家安全局 12 月 1 日发布的网络安全公告，该公告建议国家安全系统运营方立即加速 PQC 迁移，先清点密码资产、将 TLS 升级到 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上把 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡，ML-DSA 和 ML-KEM 才是迁移目标。Cloudflare CEO Matthew Prince 称相关方已听取简报并称“这是件大事”，但因细节尚不能公开，只强调将加密系统迁移到后量子标准十分紧迫。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 后量子密码学旨在用能够抵御未来量子计算机攻击的算法替换现有公钥加密体系；NIST 标准中的 ML-KEM 用于密钥封装，ML-DSA 用于数字签名。此次企业联合声明之前，美国国家安全局已于 12 月 1 日发布公告，建议国家安全系统运营方清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置，同时把 RSA 和椭圆曲线方案视为过渡，最终迁移到 ML-DSA 和 ML-KEM。

**「影响」** 对使用 TLS 等公钥加密的组织而言，迁移工作将转向密码资产盘点、协议版本升级和算法替换：需要启用 TLS 1.3，并按公告指向规划从 RSA、ECC 向 ML-DSA、ML-KEM 过渡；按 Valsorda 的解读，现有 P-256、Ed25519 部署可能不再符合这一合规路径。

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#TLS`, `#industry coalition`

---

<a id="item-tech-news-6"></a>
### [Anthropic 经 AWS AI Factories 支持 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 8.0/10

据该消息，Anthropic 于 12 月 2 日宣布，获准地区的企业已可通过 AWS AI Factories 在自有数据中心运行 Claude。模型推理全程在本地完成，输入和输出不离开数据中心。AWS 负责搭建和运营专用基础设施，企业提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是 AWS 在客户自有数据中心内搭建并运营专用 AI 基础设施的模式：企业提供机房、电力和冷却，AWS 负责部署与运维，用户通过 Amazon Bedrock 调用模型（tool-1-1、tool-1-3）。此前企业无法在自有数据中心内运行 Claude，这一能力于 AWS re:Invent 大会上首次公布（tool-1-3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#Claude`, `#on-prem AI`, `#data sovereignty`

---

<a id="item-tech-news-7"></a>
### [Prelude 9B 以 Apache 2.0 全开放发布](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 是以 Apache 2.0 许可发布的欧洲大语言模型，发布内容包含基础模型、退火前与退火后的检查点（指令微调版尚待发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评测结果。它面向希望复现、审计或基于完整训练流程继续开发的研究者和开发者，而不仅是获取推理权重。公告未提供独立复现或第三方基准对比，实际能力仍需外部验证。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 将 Prelude 描述为其实验性的 9B 多语言稠密基础模型，并称这是该项目的首个开放模型发布。这里的“完全开放”不仅是权重可下载：发布物还包括训练数据、训练配置与代码、W&amp;B 训练日志，以及预退火、后退火和中间检查点，均按 Apache 2.0 授权。

**「影响」** 对应用开发者而言，当前版本更适合作为可复现的研究基座：指令微调版尚未发布，若要直接用于对话产品，需要自行微调或等待后续检查点。

**「社区讨论」** 有评论者肯定其训练代码、数据准备代码和训练过程可公开观察，认为这才是真正的开源模型；也有人质疑此类欧洲资助项目的实际影响力，并担心争取欧洲资金可能是主要动机。另有评论提到 32B 模型是下一步，并给出公开训练进度页面供跟踪。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#European AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-8"></a>
### [NixOS 26.11 发布公告](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 已发布公告，面向 Linux 与可复现系统用户；但本条材料未包含发布说明，因此无法从源内容确认具体特性、软件包变更或升级条件。社区讨论主要围绕 NixOS 的内置回滚机制及其在 AI 工具频繁改动系统时的实用性展开，并有评论提到大量软件包新增、更新和移除，该数字来自评论而非公告。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 以 Nix 包管理器和声明式系统配置为核心：用户描述期望的系统状态，构建与切换会形成可回退的系统代际，因此内置回滚是其使用方式的一部分。此次 26.11 的具体变更范围尚无法从提供的材料中核实，相关升级条件和软件包变动仍需以官方发布说明为准。

**「影响」** 对 NixOS 用户而言，内置回滚可在自动化工具或 AI 代理改坏系统后提供恢复路径；实际升级前仍应以官方发布说明核对软件包变更与兼容性。

**「社区讨论」** 评论者称赞 NixOS 的内置回滚降低了让 AI 工具改动系统的风险，并称已将服务器迁移到 NixOS；也有用户对评论提到的 8000 个新增、25000 个更新和 3000 个移除软件包的质量与稳定性表示疑虑。

**标签**: `#NixOS`, `#Linux`, `#open source`, `#package management`, `#release`

---

<a id="item-tech-news-9"></a>
### [国内首起 AI 涉黄获刑案二审改判罪名，刑期维持](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判：两名被告人的罪名由一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，刑期维持不变，分别为四年和一年半。案件涉及 AI 伴侣聊天应用 Alien Chat（简称 AC），因大量用户与 AI 智能体进行涉黄对话，主要开发和运营者被追究刑事责任。据新京报报道，一审已于 2025 年 9 月以“制作”淫秽物品牟利罪作出同样刑期判决；上述“国内首起”的定性和案件范围均来自该报道，尚非独立核实的结果。

telegram · zaihuapd · 12月3日 10:33

**「案件背景」** 该案一审于 2025 年 9 月宣判，一审法院认定 Alien Chat 的主要开发、运营者构成“制作淫秽物品牟利罪”，分别判处四年和一年半有期徒刑。Alien Chat 是一款 AI 伴侣聊天应用，案件缘于大量用户与 AI 智能体进行色情聊天，主要开发和运营者因此被追究刑事责任。

**「影响」** 该二审判决把 AI 应用生成、向用户输出涉黄内容纳入“制作、传播淫秽物品牟利”的刑法评价，且不因罪名表述调整而改变刑期，这意味着 AI 伴侣类应用的开发与运营者需对用户诱导产生的对话内容承担内容审核责任，并据此设计过滤与留存机制；就同类产品而言，运营者责任而非单纯用户行为成为直接的法律风险点。

**标签**: `#AI regulation`, `#developer liability`, `#content moderation`, `#AI companion apps`, `#China tech policy`

---

<a id="item-tech-news-10"></a>
### [工信部拟禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部正就制定人形机器人强制性伦理国家标准公开征求意见，草案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。方案覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。按草案，机器人开机期间须持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式；生物识别数据须加密存储，机器人报废时须不可逆地清除全部数据。该标准仍处于征求意见阶段，尚未成为生效规则。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 人形机器人正从展示性样机走向带情感陪伴功能的交互产品，拟议标准因此把身份披露、身体接触同意和情感模式退出等交互边界纳入伦理要求。强制性国标不同于自愿性行业倡议，其要求须在标准生效后作为合规条件落实；目前该文件仍只是公开征求意见稿，尚未成为最终规则。

**「影响」** 若该强制性国标按草案落地，在中国销售陪伴型人形机器人的厂商需在交互设计中加入持续身份提示、接触前确认和情感模式一键退出，并建立生物识别数据加密存储及报废不可逆清除的合规流程；目前这些要求仍是草案，企业尚无需按生效标准执行。

**标签**: `#humanoid robots`, `#AI regulation`, `#robot ethics`, `#China tech policy`, `#data privacy`

---

<a id="item-tech-news-11"></a>
### [深度求索发布 AI 风险管理政策摘要，设权重开源三档标准](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

深度求索发布了一份 AI 系统性风险管理政策摘要，将对模型权重开源与网页、API 服务分别评估，并在四个风险领域按 L1 至 L3 分档。所有拟开源模型都必须在关闭服务层防护后接受评测；L1 模型可公开权重，L2 及以上模型公开权重须经伦理委员会批准。达到或超过相关领域前沿水平的 L3 模型还须通过红线分析，确认剩余风险与红线之间留有充分安全裕度并记录依据。该文件目前只是政策摘要，未披露各风险领域的具体标准或评测方法。

telegram · zaihuapd · 12月3日 14:18

**「背景」** 开放权重发布与网页、API 服务的关键差别在于权重一旦公开便难以撤回，因此风险管理框架通常按模型能力相对前沿水平的位置分档，再决定是否允许公开权重。深度求索这份政策摘要中的 L1 档即定义为能力低于开放权重参考集中最强模型的水平，此类模型可上线提供服务并公开权重；摘要同时说明评估针对权重开源与在线服务分别进行。

**「影响」** 对计划公开权重或复用 DeepSeek 开放权重的开发者而言，L2 及以上模型将多一道伦理委员会审批门槛；但摘要未说明审批时限、材料要求或 L1 至 L3 的具体判定阈值，实际影响仍取决于未公开的完整政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf">DeepSeek AI</a></li>

</ul>
</details>

**标签**: `#AI safety governance`, `#open-weight models`, `#risk management`, `#DeepSeek`, `#model policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 关联机构向特朗普媒体贷款 4.5 亿美元](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

根据证券文件，特朗普媒体科技集团从 Coinbase 和 Blockchain.com 的关联机构合计借款 4.5 亿美元，以比特币作抵押，用于偿还投资者在 11 月 30 日要求回购的 8.835 亿美元债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 特朗普媒体 2025 年通过约 24 亿美元融资建立比特币储备，其中 10 亿美元可转换成股票的债务，其持有人可在 11 月 30 日要求回购；两家贷款方均为 2026 年中期选举的主要加密货币政治捐款者，Coinbase 还在借款前不到一个月获得设立全国性信托银行的最终有条件批准。

**「影响」** 特朗普媒体将因此承担此前没有的定期利息支出，其中 Blockchain.com 贷款年利率为 8.15%，且一旦违约，抵押的比特币可能被贷款方处置。

**标签**: `#Trump Media`, `#crypto lending`, `#Coinbase`, `#Blockchain.com`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [CFTC 拟收紧预测市场营销与激励计划监管](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）提出新规，拟收紧预测市场的营销做法，并要求交易所的激励计划在实施前获得 CFTC 审批，而非仅由交易所自行认证。提案还拟让平台对第三方代其投放的广告负责，并禁止含重大虚假内容的营销；该提案目前进入公众意见征询期，尚未最终生效。

rss · CNBC Finance · 12月3日 19:08

**「背景」** CFTC 主席迈克尔·塞利格称，随着“迷你”等低面值合约带来更多散户参与，监管需在保护投资者与避免过度合规成本之间取得平衡；此前《华尔街日报》调查称，Polymarket 的营销让内容创作者看起来盈利，但实际未投入资金。

**「影响」** 若最终通过，Kalshi、Polymarket 等平台将须对第三方代其投放的广告负责，并在推出激励或奖励计划前接受监管审查，可能增加其营销合规负担。

**标签**: `#prediction markets`, `#CFTC`, `#retail investor protection`, `#marketing and incentive rules`

---