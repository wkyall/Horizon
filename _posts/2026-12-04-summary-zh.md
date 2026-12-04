---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> 从 48 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [开放权重模型落后闭源多少？Raschka 分析引发基准争论](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome 计划 2027 年停止信任 ECDSA P-256 CA](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B 开源：原生多模态、百万上下文](#item-tech-news-3) ⭐️ 8.0/10
4. [Tailscale v1.106 为 WireGuard 连接加入后量子密钥交换](#item-tech-news-4) ⭐️ 8.0/10
5. [生成式 AI 的智识债务风险](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare 宣布 2027 年实现全面后量子](#item-tech-news-6) ⭐️ 7.0/10
7. [MiniMax M4 技术报告：2.74 万亿参数与百万上下文](#item-tech-news-7) ⭐️ 7.0/10
8. [AI 智能体独建物理引擎：89 步管线缩至 15 步](#item-tech-news-8) ⭐️ 7.0/10
9. [欧洲 Prelude 9B 以 Apache 2.0 开放完整训练产物](#item-tech-news-9) ⭐️ 7.0/10
10. [以太坊研究提出量子紧急硬分叉保资方案](#item-tech-news-10) ⭐️ 7.0/10
11. [Trainium3 单位成本性能优于 GB300，亚马逊拟对外售芯](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持 Qwen4-35B-A3B 的架构优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI 数学突破并非依赖暴力搜索](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元比特币抵押贷款](#item-finance-news-1) ⭐️ 8.0/10
2. [特朗普签署法案放宽美国电力设施监管](#item-finance-news-2) ⭐️ 8.0/10
3. [福特因排气系统缺陷全球召回近 80 万辆汽车](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开放权重模型落后闭源多少？Raschka 分析引发基准争论](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 于 12 月 3 日发表博文，分析开放权重模型相对闭源前沿模型落后多少，并尝试给出量化的差距估计。文章以公开基准分数作为主要比较依据，但原文的方法论与数据未随条目提供，因此其具体结论无法在此独立核实。讨论的焦点也因此从“差距有多大”转向“用基准衡量差距是否可信”。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景：如何衡量开放权重模型的滞后」** 开放权重模型指权重可下载、可自行部署或微调的模型，与之相对的是只能通过 API 访问的闭源（专有）模型。据 Sebastian Raschka 的文章描述，该分析比较了 2024 至 2026 年间的开放权重与专有 LLM，以“天数”为单位衡量开放权重模型追平此前前沿分数所需的时间（tool-1-1）。由于本次未提供文章正文和具体方法细节，文中的滞后天数或月数应视为作者基于基准分数所做的估算，而非独立测得的结论。

**「实际影响」** 对正在选型的团队而言，这场争论的实际含义是：若只把排行榜分数当作依据，可能高估或低估模型在具体任务上的表现，评论者指出不同模型针对基准做优化的程度并不一样（“benchmax”）。有开发者报告，在使用开放权重模型并命中缓存时，每美元大约可处理 1 亿 token，每月支出约 7 美元，并称已超过六个月没有为前沿模型付费；这属于个人使用经验，不是可推广的定价结论。

**「社区讨论」** 评论区的主要分歧在于用什么衡量差距：一方认为基准分数已失真、模型普遍针对基准优化，另一方则以实际使用成本说明开放权重模型在许多任务上已经“够用”。有评论者提出，闭源实验室同样在吸收开放模型的创新，例如 DeepSeek R1 论文提出的 GRPO 大幅降低了显存需求，因此信息与算力上的不对称并未阻止开放模型紧跟；另有评论者依据图表判断实际差距约为 6 至 7 个月，并称西方实验室自 9 月以来性能增长呈“超指数”态势，而这一点尚未在中国模型上体现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarking`, `#open-source AI`, `#model competition`, `#AI analysis`

---

<a id="item-tech-news-2"></a>
### [Chrome 计划 2027 年停止信任 ECDSA P-256 CA](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google 安全团队 12 月 3 日宣布，Chrome 计划从 2027 年 3 月 15 日起停止信任使用 ECDSA P-256（secp256r1）密钥的 CA；证书链依赖这类 CA 的网站需更换证书，否则用户会看到全屏警告页。同日 Mozilla 表示，因美国国安局建议立即迁移后量子密码，Firefox 将调整密钥共享配置，在无法使用混合后量子方案时优先采用 P-384 而非 P-256。

hackernews · arwt · 12月4日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**「背景」** 网站证书由证书颁发机构（CA）的密钥签名，浏览器内置的信任库决定接受哪些 CA 及其密钥类型；因此，一旦 Chrome 不再信任某一类 CA 密钥，证书链挂在该类 CA 下的站点就必须换发证书，才能维持默认受信任状态。这一调整与同期推进的后量子迁移相呼应：据 CNBC 报道，在美国国安局发出网络安全警告后，Anthropic、微软等公司于 2026 年 12 月 3 日呼吁立即转向抗量子加密，Mozilla 同日也表示将调整 Firefox 的密钥共享配置。

**「对站点运营者的直接影响」** 网站运营者需要在 2027 年 3 月 15 日前逐一清点整条证书链，包括中间 CA，找出仍以 ECDSA P-256 密钥签发的 CA，并向其他 CA 换发证书，否则 Chrome 会对访问者显示全屏警告页。这项变更是 CA 证书信任层面的调整，与 TLS 密钥交换组的选择相互独立：像 X25519MLKEM768 这样的混合后量子方案已在主流 TLS 栈中以相同方式启用，可以单独测试和部署。

**「社区讨论」** 在 Hacker News 的讨论中，有评论者把这项变更与一则未经证实的“P-256 已被攻破”说法联系起来，并追问风险是否也适用于 secp256k1；也有人提问浏览器为何倾向 X25519MLKEM768，而不用 SecP384r1MLKEM1024。这些内容属于社区推测和提问，并非文章确认的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post - quantum encryption push</a></li>
<li><a href="https://www.lattices.io/dev/hybrid-tls">X25519MLKEM768: Enable Hybrid Post-Quantum TLS | Lattices.io</a></li>
<li><a href="https://goodtls.com/post-quantum-tls">Post-Quantum TLS: Hybrid Key Exchange - GoodTLS</a></li>

</ul>
</details>

**标签**: `#HTTPS`, `#Chrome`, `#post-quantum cryptography`, `#ECDSA P-256`, `#CA trust`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B 开源：原生多模态、百万上下文](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

12 月 4 日，千问团队在魔搭社区和 Hugging Face 开源 Qwen4-35B-A3B 的模型权重，采用 Apache 2.0 许可，开发者可免费下载、部署和商用。该模型是原生多模态混合专家模型，支持百万词元上下文，每次推理激活 30 亿个参数；千问团队称量化版本可在单张显卡上运行。上述单卡运行能力是团队说法，尚需按具体量化和硬件验证。

hackernews · Philpax · 12月4日 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**「背景」** Qwen4-35B-A3B 的名称沿用了混合专家（MoE）模型常见的标注方式：35B 指模型总参数量，A3B 指每次推理仅激活约 30 亿参数。这种设计把模型的显存占用与单次推理的计算量分开，也正是千问团队能宣称量化版本可运行在单张显卡上的前提。

**「影响」** 对希望本地部署的开发者，Apache 2.0 许可允许商用，且社区用户提到 Unsloth 已提供 GGUF 量化权重与量化分析，便于按显存选择版本；但“单卡可运行”仍取决于量化格式、显卡和实际吞吐，不能直接等同于所有本地环境都能顺畅使用。

**「社区讨论」** 有用户报告在 RTX 6000 MaxQ 96GB 上以 NVFP4 和 DFlash2 达到约 438 token/s、支持 1M 上下文，但认为其在复杂任务上的提示遵循仍不如 Qwen-3.8-Flash-Next；另一名用户的图像转 HTML 测试则称它是首个能还原页面“S”曲线的本地模型，不过工具调用表现一般。Artificial Analysis 的 AA Intelligence Index v5.0.2 得分为 25，被社区拿来与 Mistral Large 4 的 26、Qwen3.8-Flash-Next 的 28 对比，并讨论其是否可能像 Qwen3.8-27B 那样形成微调生态。

**标签**: `#Qwen`, `#open-weight LLMs`, `#local inference`, `#model benchmarks`, `#image-to-code`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 为 WireGuard 连接加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 为其基于 WireGuard 的连接引入后量子密钥交换，面向使用 Tailscale 建立网络隧道的用户。该改动提供抗量子的临时密钥交换，但不等同于覆盖 WireGuard Noise 握手的所有安全属性；这一区分是理解其防护范围的关键。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** “先收集、后解密”（HNDL）指攻击者现在录制加密流量，等未来量子计算机成熟后再尝试解密；后量子密钥交换正是为缓解这类长期保密风险。Tailscale 的隧道建立在 WireGuard 之上，而 v1.106 新增的是混合密钥交换：当隧道两端都运行 v1.106 或更高版本时，握手会自动加入一个后量子密码步骤。

**「影响」** 对于用 Tailscale 隧道封装尚未后量子化的应用和基础设施的场景，这次升级可在隧道内提供针对“先收集、后解密”（HNDL）的缓解；隧道之外的网络段和静态数据仍需另行保护。

**「社区讨论」** tptacek 认为该交换理论上仍可能遭中间人攻击，但中间人攻击不在 HNDL 威胁模型内，因此不影响其针对“先收集、后解密”的定位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#security`

---

<a id="item-tech-news-5"></a>
### [生成式 AI 的智识债务风险](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

Noema 杂志刊文《Intellectual Debt After Generative AI》，讨论开发者过度依赖生成式 AI 时可能累积“智识债务”、削弱技术判断力，并在 Hacker News 引发讨论。文章聚焦的是概念性风险分析，而非新工具、版本或实测结果。讨论把问题具体化为：编码可以委托，但技术决策、代码理解和长期维护责任不能一并外包。

hackernews · theanonymousone · 12月4日 07:24 · [社区讨论](https://news.ycombinator.com/item?id=50757517)

**「背景」** 这一讨论围绕 Noema 刊载的詹姆斯·奥沙利文（James O&\#x27;Sullivan）文章展开。他将“智力债”界定为：人们所依赖的 AI 结论，与自身能够独立论证的内容之间的差距；即使 AI 给出的答案正确，这种差距也会存在并累积。

**「影响」** 对采用 AI 辅助编码的团队而言，实际影响是代码评审需要增加“作者能否解释并维护这段代码”的检查；否则可运行但无人理解的改动会把风险留到后续维护阶段。

**「社区讨论」** 在 Hacker News 讨论中，Overdrivr 主张可以委托编码，但不能委托技术决策；pif 则报告自己拒绝了一个 AI 生成的 PR，因为作者必须能解释并在团队内长期维护代码。kaon\_2 提供了相反经验，称其团队借助代理加速 CI/CD、监控和调试，并追问是否已进入“技术红利”阶段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vk.ru/wall-240944168_9991">О’Салливан объясняет, как верные ответы ИИ скрывают пробелы...</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#intellectual debt`, `#AI-assisted coding`, `#software engineering`, `#developer practices`

---

<a id="item-tech-news-6"></a>
### [Cloudflare 宣布 2027 年实现全面后量子](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare 宣布计划在 2027 年实现“全面后量子”（fully post-quantum），即让其互联网基础设施完成向后量子密码的迁移。这是公司公布的时间表，尚不是已经交付的完整能力；现有材料没有给出具体协议、算法、产品范围或迁移步骤。对使用 Cloudflare 的网站和开发者来说，这一公告把后量子迁移提上了明确期限，但实际影响仍取决于后续技术细节。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码指的是专门针对量子计算机（尤其是运行 Shor 算法的量子计算机）设计的一类算法，因为 RSA 与椭圆曲线密码在这类攻击下会被攻破。Cloudflare 此前已分阶段推进：其官方说明中称 Cloudflare Tunnel 早已实现后量子，并且也已向源站方向提供后量子保护，而 2027 年的目标是把范围扩展到全部产品与内部基础设施，并要求关键供应商同样使用后量子加密。

**「影响」** 由于公告没有附带可执行的迁移指南或兼容性矩阵，开发者目前无法据此安排具体的客户端、源站连接或证书配置升级；需要等待 Cloudflare 公布协议与产品范围，才能判断 2027 年期限会带来哪些实际兼容性要求。

**「社区讨论」** 有评论者肯定 Cloudflare 的迁移努力，但多人质疑其威胁模型和密码学选择：有人追问后量子算法针对的是量子计算而非 AI 密码分析，也有人称 Anthropic 的研究显示部分后量子算法比此前认为的更弱。另有评论提醒，不使用 Cloudflare 的项目不应因这一承诺而放松自身的安全与去中心化工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet infrastructure`, `#security migration`, `#cryptography policy`

---

<a id="item-tech-news-7"></a>
### [MiniMax M4 技术报告：2.74 万亿参数与百万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax 于 12 月 3 日发布 M4 技术报告，称这是原生多模态 MoE 模型：总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token；权重尚未公布，因此目前还不能直接下载部署。官方称其在长周期编程和智能体任务上居开源模型前列，并称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于运行在 GB300 上的更小开源模型。上述性能均为厂商说法，所给材料未提供独立复测数据。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** 混合专家（MoE）架构把模型拆成多组“专家”网络，每个 token 只路由到其中少数几个，因此总参数量可以远大于单次推理真正激活的参数量；M4 报出的 2.74 万亿总参数与每 token 660 亿激活参数就是这一设计的两个不同口径。这也意味着在比较不同 MoE 模型时，“总参数”和“激活参数”不能混用，前者反映权重规模，后者更接近单次前向计算与显存占用的量级。

**「部署影响」** 对计划自建部署的团队，最直接的影响是可用性和可验证性：M4 权重尚未公布，官方所称单张升腾 950DT 上每用户 100 tps、单芯片解码 1589 tps 目前无法复现，因此还不能据此做容量或成本规划。其公开的 serving 数据也集中在华为升腾 950DT 上，使用其他加速器栈的组织需要等待权重和推理代码，才能判断移植与兼容成本。

**「社区讨论」** 评论对国产芯片上的服务效率反应热烈，引用官方博客称 M4 在 950DT 上以 100 TPS 输出时吞吐为 GB300 上 Kimi K3.1 的 3 倍，并指出 950DT 的 HBM 容量和算力分别只有 GB300 的 50% 和 13%；也有用户提醒 M2/M3 曾疑似过度拟合基准、实际编程表现不及 Kimi K2.7/K3，建议对 M4 谨慎验证。另有用户通过 OpenRouter 测试各推理档位，称从低到最高的鹈鹕测试结果都还可以，但这只是非系统性的个人体验。

**标签**: `#open-weight models`, `#multimodal LLM`, `#mixture-of-experts`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-8"></a>
### [AI 智能体独建物理引擎：89 步管线缩至 15 步](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

一位有 23 年硬件经验的机械与产品设计工程师离开大厂后，用 AI 编程智能体独自构建了一个第一性原理工程物理引擎，并公开了 1,000+ 次会话、约 30 万行代码和接近产品规模 75% 的测试套件等数据。他的架构把 LLM 用于建立符号残差方程 R\(x\)=0，而把数学求解和目标搜索交给独立的确定性求解器。最显著的变化发生在项目早期：更新一代前沿模型能一次性完成多步管线任务，使原先耗时 5 个月、89 步的无状态管线在第二周就大部分过时，随后被重构为 15 步并删除约 10 万行代码。这是一份未经独立验证的个人经验报告，不是可复现的基准测试或产品发布。

hackernews · James\_Stryker\_D · 12月4日 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**「背景」** 作者有 23 年机械与产品设计经验，在 4 月离开大厂，这是他第一次真正从零做软件项目。他让 LLM 只负责把工程问题写成符号残差方程 R\(x\)=0，而把所有数学求解和目标搜索交给独立的确定性求解器。项目最初依赖一套 89 步的无状态流水线，这套耗时 5 个月搭起的脚手架后来在新模型出现后被大幅精简。

**「影响」** 对采用长周期智能体开发的团队，这份报告给出的具体教训是：模型能力升级可能让大量已有脚手架迅速失效，因此需要把管线设计成可拆分、可删除的模块，并预留重写成本；作者从 89 步缩到 15 步、删除约 10 万行代码就是这种成本的直接体现。该结论来自单一开发者的自述，尚未经过独立验证。

**「社区讨论」** 评论区的核心分歧在“心智负担”：多位实践者认同智能体开发把工作变成持续的高强度取舍，有人称自己两个月用这种方式写了 30 万行代码但过程更费脑；也有人反驳说，旧脚手架为后续模型提供了上下文，不能算白做，并认为大量简单的业务胶水开发岗位更可能受冲击。

**标签**: `#AI coding agents`, `#LLM engineering`, `#software architecture`, `#physics engine`, `#developer experience`

---

<a id="item-tech-news-9"></a>
### [欧洲 Prelude 9B 以 Apache 2.0 开放完整训练产物](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已以 Apache 2.0 许可发布，是面向欧洲的完全开放 LLM。此次发布包含基础模型、预退火与退火后检查点（instruct 版本尚未发布）、中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志以及评测结果。社区评论提到 32B 版本是下一步计划，其训练进度可通过公开页面跟踪；所给材料未包含独立的性能对比数据。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 项目的 Prelude 9B 是一款实验性多语言稠密基座模型，在意大利 CINECA 的 Leonardo 超算上训练。项目方在 Hugging Face 上公开了该模型的各阶段检查点与训练资源，并设有覆盖所有 OpenEuroLLM 训练任务的进度追踪页面。

**「对开发者的实际影响」** 对开发者而言，Apache 2.0 许可与训练数据、配置、代码、中间检查点及 W&amp;B 日志一同公开，意味着可以从已有检查点复现训练或直接微调，而不必从零开始；但发布内容中 instruct 版本仍标注为“pending”（待发布），需要开箱即用对话模型的团队只能等待，或自行基于 post-anneal 检查点做对齐训练。

**「社区讨论」** 多位评论者欢迎其 Apache 2.0 全开放发布；armcat 特别强调训练与数据准备代码公开、训练过程可公开观察，并指出 Leonardo 和 LUMI 由 EuroHPC JU 支持。smayokart 则质疑这类项目的实际影响，担心动机偏向获取欧洲资金，同时希望其能推动“技术主权”；TobiasJacob 认为信号意义可能大于当前结果，并期待后续视觉模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9B open European model | Hacker News</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#model release`, `#European AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-10"></a>
### [以太坊研究提出量子紧急硬分叉保资方案](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

以太坊研究论坛的一篇帖子提出一种硬分叉策略，目标是在量子计算威胁突然可被实际利用时，尽量保住大多数用户的资金。该方案仍是研究性提议，并非已上线或已验证的能力；现有材料没有给出分叉高度、时间表或具体兼容性条件。帖子引发的讨论集中在回滚以太坊状态是否可行，以及依赖以太坊账本的其他项目会承受什么连带影响。

hackernews · olaird25 · 12月3日 20:15 · [社区讨论](https://news.ycombinator.com/item?id=50751763)

**「背景」** 以太坊账户在发起交易时会暴露公钥；若量子计算机能够从公钥推导出私钥，这些账户中的资产就可能被转移。这正是该提案讨论在“量子紧急状态”下通过硬分叉让用户迁移密钥、从而保住大部分资金的前提。

**「影响」** 若按这一思路回滚以太坊状态，依赖以太坊账本或派生链的项目会同时面对已确认交易和余额被改写的问题，需要额外的对账与治理安排；这一后果目前只是对提议的推演，并非已发生事件。

**「社区讨论」** 评论中，Animats 认为以太坊早期曾为 DAO 事件回滚，但如今相关资金可能已转出链外，且依赖以太坊的其他币也会被回滚并可能起诉；AnotherGoodName 则追问，交易后公钥已经公开，一旦量子攻击可行，攻击者是否就能推导私钥并拿走资金。另有评论者问为何加密资产比传统银行业更受量子风险冲击，但所给评论未形成一致结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pqabelian.io/blog/a-response-to-how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency-by-vitalk-buterin">A response to How to hard - fork to save most users ’ funds in ...</a></li>

</ul>
</details>

**标签**: `#Ethereum`, `#quantum security`, `#cryptography`, `#blockchain governance`, `#hard fork`

---

<a id="item-tech-news-11"></a>
### [Trainium3 单位成本性能优于 GB300，亚马逊拟对外售芯](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis 称，亚马逊 Trainium3 已进入 InferenceX，并在单位美元性能上优于 GB300；该机构的微基准测试也支持 Annapurna 为机器学习负载从底层设计 Trainium 微架构的判断。Re:Invent 2026 上，亚马逊发布了基于 SRAM、面向低延迟解码的 Trainium3SR，扩展了 Trainium 产品线。亚马逊 CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 将于明年（2027 年）对外销售，但目前仍是计划而非已完成的商业供货。支撑这一安排的是 2025 年 12 月的重组：Annapurna 被划入 Peter DeSantis 领导的独立组织，直接向 Jassy 汇报，并拥有 AWS 之外的独立损益。

rss · Semianalysis · 12月4日 04:01

**「背景」** Trainium 是亚马逊自研的 AI 加速器系列，由内部芯片团队 Annapurna 设计；SemiAnalysis 此前曾把 Trainium3 形容为“亚马逊基础版 TPU”，并认为亚马逊正沿着在训练与推理上做出有竞争力自研芯片的路径前进。此次对比所依据的 InferenceX 是 SemiAnalysis 建立的推理基准平台，用吞吐量和每美元 token 数比较整机架系统；在该平台的既往测试中，英伟达 GB300 在 FP4 下保持绝对性能领先，而挑战者（如谷歌 TPUv7）的竞争力主要体现在每美元 token 成本上，这正是理解 Trainium3“每美元性能优于 GB300”这一说法所处的位置。

**「影响」** 若外部销售按计划推进，需要低成本推理算力的企业将可在 AWS 租赁之外采购 Trainium3，但定价、供货规模和软件支持尚未公布，短期采购仍取决于 AWS 的租赁条款与可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://inferencex.semianalysis.com/blog/tpu-strikes-the-king">The Iron(wood) Throne: Google&#x27;s TPU Stakes Its Claim... | InferenceX</a></li>

</ul>
</details>

**标签**: `#Amazon Trainium`, `#custom AI silicon`, `#AI hardware`, `#ML inference`, `#semiconductor industry`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 Qwen4-35B-A3B 的架构优化](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · 12月4日 00:00

**「背景」** Qwen4-35B-A3B 是 35B 总参数、3B 激活参数的多模态 MoE，原生 1M token 上下文；vLLM 首日支持，难点是让 1M 上下文装进单卡并压住极短解码步的系统开销。

**「方案」** 作者称，40 层模型每块由 3 层 Gated DeltaNet 和 1 层 QSA 组成，后接 256 路由专家（top-8）的 MoE；Gated DeltaNet 用固定状态压缩上下文，只有 10 个 QSA 层保留 NVFP4 KV，使 1M 上下文仅约 8 GiB，而 BF16 全注意力需约 80 GiB。20B N-gram 表放在 pinned host memory 并侧流预取；MTP 后两个草稿步在 GPU 原地更新元数据，合为一个 CUDA graph；采样掩码拆到更多 SM，PDL 重叠依赖内核。单张 B300 的 FP8 权重单请求达 514 token/s，P50 TPOT 1.91 ms。开启 VLLM\_BATCH\_INVARIANT=1 后，10 步 DAPO 的 rollout 与 Megatron-LM/mLite 训练为 0/682,536 个 bit 失配（关闭时 97.8% token 漂移），但单 GB200 的 RL rollout 吞吐降至标准的 92.7%。

**「启示」** 作者的核心结论是：小激活 MoE 的服务性能取决于显存放置、精确采样和内核编排，而不只是模型数学。零失配 RL 可与 NVFP4 KV、MTP-3 和 CUDA graph 共存，但 rollout 吞吐会降至 92.7%（部分负载更低），且这些基准均为厂商自报，尚待独立验证。

**标签**: `#vLLM`, `#LLM inference`, `#MoE`, `#NVFP4 KV cache`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI 数学突破并非依赖暴力搜索](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月4日 00:00

**「背景」** 有一种流行看法认为，AI 的“创造力”本质上是暴力枚举：生成海量候选证明，再用 Lean 这类非 AI 验证器筛出正确的一个。作者指出，若真如此，Claude 能证明黎曼猜想与 GPU 碰巧算出比特币哈希就没有本质区别。

**「方案」** 作者认为，现有证据虽多来自实验室自述、并不完整，却更支持另一条路径：模型先用自然语言发现证明，之后才做 Lean 形式化。OpenAI 的八月成果是先找到证明、借助人工整理成文稿、再形式化；十月则称 ETH 反例于 10 月 16 日以自然语言发现、17 日形式化，局部光滑性猜想也在发现次日形式化。Kevin Buzzard 转述称，OpenAI 五月 Unit Distance 猜想的反证未用 Lean 形式化，形式化由另一团队一周后完成；其同事 Akhil Mathew 先用 Sol 找到反例，再借 Fable 生成 Lean 形式化。Anthropic 关于黎曼猜想下界的工作也被描述为先用非正式方式得出、写成人类语言后再形式化，其公开子代理记录没有 Lean 代码，却充满自然语言推理。作者也承认 AlphaProof 走形式化搜索、Harmonic 的 Aristotle 混合两种方式，但它们不是标题级成果的主导路线；他还退一步说，LLM 尝试多种类人推理在通俗意义上像“暴力”，且尚未提出全新数学思想，但这不同于穷举候选证明，而“暴力搜索”叙事之所以流行，是因为它能维持“AI 不可能有创造性洞见”的既有信念。

**「启示」** 因此，作者的核心结论是：标题级 AI 数学成果体现的是类人的自然语言证明发现，Lean 主要承担事后验证，而非靠暴力搜索碰运气。

**标签**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof verification`, `#brute-force search`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 向特朗普媒体提供 4.5 亿美元比特币抵押贷款](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据证券文件，Coinbase 旗下子公司和 Blockchain.com 关联公司合计向特朗普媒体科技集团贷款 4.5 亿美元（分别为 2.5 亿和 2 亿美元），以比特币作抵押，帮助其在 11 月 30 日到期日前偿还近 9 亿美元债务。Coinbase 这笔贷款发放于其获得美国国民信托银行最终有条件批准约三周后。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 2025 年 5 月，Trump Media 通过发行约 10 亿美元可转换为公司股票、无定期利息的债务等方式筹资约 24 亿美元用于购买比特币；这批债务虽 2028 年才到期，但投资者可在 2026 年 11 月 30 日要求提前赎回，而当时比特币价格较其 9 月底持仓估值低近 30%，因此全部 8.835 亿美元债务持有人均选择拿回资金。Coinbase 则于 11 月 6 日获得美国货币监理署（OCC，负责监管全国性银行的机构）最终有条件批准设立全国性信托银行。

**「影响」** 对特朗普媒体投资者而言，新贷款意味着要承担此前没有的定期利息，且部分比特币持仓在违约时可能被处置：Blockchain.com 贷款年利率为 8.15%，Coinbase 利率随美联储基准利率浮动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freekonomist.com/en/news/coinbase-national-trust-company-final-occ-charter-2026-11-09/">Coinbase wins full US federal trust bank charter from the OCC</a></li>

</ul>
</details>

**标签**: `#Trump Media`, `#crypto lending`, `#political donations`, `#crypto regulation`, `#Coinbase`

---

<a id="item-finance-news-2"></a>
### [特朗普签署法案放宽美国电力设施监管](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

美国总统特朗普签署《两党减负与就业法案》，放宽发电站、输电网和管道建设的环保审查与许可流程，并规定数据中心运营商承担全部输电费用。特朗普称此举将让美国赶上中国。

telegram · zaihuapd · 12月4日 01:20

**「背景」** 白宫称，美国发电站、输电线路和管道等项目目前可能因行政审查和诉讼而停滞数年；该法案试图改革联邦环境审查和许可流程，以加快基础设施项目推进。

**「影响」** 按法案设计，数据中心运营商须承担其输电费用，包括现有电网份额和新增接入成本，从而把相关电网开支从其他电力用户转向高耗能数据中心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trumps-historic-permitting-reform-legislation-will-lower-costs-unleash-american-energy-and-get-america-building-again/">President Trump’s Historic Permitting Reform Legislation Will ...</a></li>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R49506/R49506.4.pdf">Bipartisan American Affordability and Jobs Act (BAAJA) of ...</a></li>
<li><a href="https://www.techtarget.com/news/data-center-operators-might-pay-55-billion-under-senate-bill/873521/">Data center operators might pay $55 billion under Senate bill</a></li>
<li><a href="https://gridstrategiesllc.com/grid-funding-from-data-centers-in-baaja/">Grid Funding from Data Centers in the Bipartisan American ...</a></li>

</ul>
</details>

**标签**: `#energy policy`, `#permitting reform`, `#US politics`, `#data centers`, `#environmental regulation`

---

<a id="item-finance-news-3"></a>
### [福特因排气系统缺陷全球召回近 80 万辆汽车](https://weibo.com/1642634100/RugL85SYQ) ⭐️ 7.0/10

福特因排气系统缺陷在全球召回近 80 万辆汽车，其中美国约 70.4 万辆，涉及部分 2020 至 2022 款锐际和 2021 至 2024 款烈马运动版；催化器可能开裂，导致发动机怠速时含一氧化碳的废气进入车厢。美国国家公路交通安全管理局称，福特已获悉两起可能与该缺陷有关的死亡案例。

telegram · zaihuapd · 12月3日 15:35

**「背景」** 催化器是排气系统中用于转化废气有害成分的部件；其进气锥开裂后，车辆怠速时含一氧化碳的废气可能进入车厢，这正是此次召回要处理的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nhtsa.gov/press-releases/ford-recall-carbon-monoxide-risk">Recall: Ford Escape, Bronco Sport | Carbon Monoxide Risk | NHTSA</a></li>
<li><a href="https://www.cnbc.com/2026/12/02/ford-recalls-704000-us-suvs-for-carbon-monoxide-leaks.html">Ford recalls 800,000 U.S. SUVs for carbon monoxide leaks - CNBC</a></li>

</ul>
</details>

**标签**: `#福特`, `#汽车召回`, `#汽车安全`, `#NHTSA`, `#消费者安全`

---