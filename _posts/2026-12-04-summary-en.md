---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 48 items, 16 important content pieces were selected

---

**Technology News**
1. [Raschka analysis examines open-weight vs closed model performance gap](#item-tech-news-1) ⭐️ 8.0/10
2. [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](#item-tech-news-2) ⭐️ 8.0/10
3. [Qwen4-35B-A3B open-weight multimodal model released under Apache 2.0](#item-tech-news-3) ⭐️ 8.0/10
4. [Tailscale v1.106 adds post-quantum key exchange to WireGuard](#item-tech-news-4) ⭐️ 8.0/10
5. [Noema Essay Examines &\#x27;Intellectual Debt&\#x27; from Generative AI Reliance](#item-tech-news-5) ⭐️ 7.0/10
6. [Cloudflare targets fully post-quantum deployment by 2027](#item-tech-news-6) ⭐️ 7.0/10
7. [MiniMax-M4: 2.74T-parameter multimodal MoE claims Huawei-chip serving gains](#item-tech-news-7) ⭐️ 7.0/10
8. [Engineer reports 100k-LOC deletion in AI-assisted physics engine](#item-tech-news-8) ⭐️ 7.0/10
9. [Prelude 9B releases fully open European LLM under Apache 2.0](#item-tech-news-9) ⭐️ 7.0/10
10. [Ethereum proposal weighs hard fork to save most funds in quantum emergency](#item-tech-news-10) ⭐️ 7.0/10
11. [SemiAnalysis reports Trainium3 tops GB300 in performance per dollar](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [vLLM Adds Day-0 Support for Qwen4-35B-A3B](#item-tech-blog-1) ⭐️ 8.0/10
2. [AI Mathematics: Proof Discovery Before Lean, Not Brute Force](#item-tech-blog-2) ⭐️ 6.0/10

**Financial News**
1. [Coinbase and Blockchain.com lend Trump Media $450 million](#item-finance-news-1) ⭐️ 8.0/10
2. [Trump signs law easing permitting for power plants and grids](#item-finance-news-2) ⭐️ 8.0/10
3. [福特因排气系统缺陷全球召回近80万辆汽车](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Raschka analysis examines open-weight vs closed model performance gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published an analysis examining how far open-weight language models trail closed models. The supplied item does not include the article&\#x27;s methodology, benchmark set, or a specific lag estimate, so its quantitative conclusions cannot be assessed from the available material.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「Context」** Comparisons of open-weight and proprietary LLMs commonly use benchmark scores as a proxy for capability, then ask how long open models take to reach a level a closed frontier model had already demonstrated. Raschka&\#x27;s analysis applies that framing to 2024–2026 and measures the gap in days, which makes benchmark selection and release timing central to any estimate of how many months open-weight models lag behind.

**「Community discussion」** Commenters pushed back on benchmark-led comparisons: one argued that year-old models are adequate for many tasks with the right guardrails, while another called benchmarks “pretty much useless” because models optimize for them. Others highlighted structural asymmetries—closed labs benefiting from open-model innovations—and one commenter, reading the chart, estimated a 6–7 month gap, while another reported using DeepSeek Flash 1017 with cache hits at 100 million tokens per dollar.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#LLM benchmarking`, `#open-source AI`, `#model competition`, `#AI analysis`

---

<a id="item-tech-news-2"></a>
### [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team says Chrome intends to stop trusting certification authority keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027, so sites whose certificate chains anchor to such CAs will need replacement certificates or Chrome will show users a full-screen warning. The Chrome change is an announced plan, not an immediate behavior change. On the same day, Mozilla said Firefox will adjust its key-share configuration after the NSA recommended immediate post-quantum migration, preferring P-384 over P-256 when a hybrid post-quantum option is unavailable.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** Browsers decide which HTTPS certificates to trust by checking whether a site&\#x27;s certificate chains to a CA key in their trust store. ECDSA P-256 \(secp256r1\) is an elliptic-curve signature algorithm used for such CA keys, and Google says Chrome will stop trusting CA keys that use it on March 15, 2027; sites will then need to chain to a CA using another key type to remain trusted by default. The change is unfolding alongside a broader post-quantum migration push that followed an NSA cybersecurity warning, though Google&\#x27;s notice does not present that warning as the reason for this specific CA trust decision.

**「Reissue deadline for affected sites」** Site operators whose certificate chains terminate in a CA key using ECDSA P-256 must obtain replacement certificates before March 15, 2027, since Chrome will show a full-screen interstitial warning on those connections after that date. The practical work is inventorying which issuing or intermediate CA keys in a given chain use P-256, rather than only checking the leaf certificate&\#x27;s own algorithm.

**「Community discussion」** Commenters read the Chrome move as evidence that ECDSA P-256 may be materially weakened, with one citing an edited Bruce Schneier post saying he had heard P-256 was “broken” while noting he did not know the details; the supplied source does not establish that claim. Others asked why browsers are converging on the hybrid X25519MLKEM768 rather than a P-384/MLKEM-1024 hybrid, and whether the concern applies specifically to secp256r1 rather than secp256k1.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html">Anthropic, Microsoft and others urge post - quantum encryption push</a></li>

</ul>
</details>

**Tags**: `#HTTPS`, `#Chrome`, `#post-quantum cryptography`, `#ECDSA P-256`, `#CA trust`

---

<a id="item-tech-news-3"></a>
### [Qwen4-35B-A3B open-weight multimodal model released under Apache 2.0](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen released the Qwen4-35B-A3B weights on Hugging Face and ModelScope on December 4 under Apache 2.0, allowing free download, deployment, and commercial use. The model is natively multimodal, uses a mixture-of-experts architecture, supports a 1M-token context, and activates 3B parameters per inference; the team says a quantized version can run on a single GPU. A commenter reports an Artificial Analysis Intelligence Index v5.0.2 score of 25, below Mistral Large 4 at 26 and Qwen3.8-Flash-Next at 28.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Qwen4-35B-A3B uses a mixture-of-experts design: the “35B” is the total parameter count, while “A3B” indicates about 3 billion parameters activated per inference. That sparsity is what makes the team’s claim of running a quantized version on a single GPU plausible, while the model also supports native multimodal input and a 1-million-token context window.

**「Impact」** Developers can commercially self-host the model under Apache 2.0, and Unsloth has posted GGUF quantizations with analysis charts to help users choose a version. Early local tests show the trade-off: one commenter reported running four lanes at 1M context on a 96GB RTX 6000 MaxQ using NVFP4 and DFlash2 at 438 t/s and called coding “quite good,” while another found tool use weak in an image-to-HTML task.

**「Community discussion」** Commenters disagreed mainly on quality, not local feasibility. One image-to-HTML tester said this was the first local model to capture the page’s “S” curve, though tool usage was not great, while another rated coding “quite good” but said prompt adherence on complex tasks was not close to Qwen3.8-Flash-Next; a third saw potential for a finetuning ecosystem around this size.

**Tags**: `#Qwen`, `#open-weight LLMs`, `#local inference`, `#model benchmarks`, `#image-to-code`

---

<a id="item-tech-news-4"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based networking connections, giving users a quantum-resistant ephemeral key exchange. Community analysis of the release notes that this does not make every security property of WireGuard&\#x27;s Noise handshake quantum-resistant. The change targets the &quot;harvest now, decrypt later&quot; threat rather than an active man-in-the-middle attacker.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Why the handshake needed changing」** Tailscale tunnels traffic over WireGuard, whose standard handshake adds no post-quantum step, so traffic recorded today could later be decrypted by a sufficiently capable quantum computer—the &quot;harvest now, decrypt later&quot; threat. v1.106 changes that by making the handshake a hybrid exchange that activates automatically when both endpoints run v1.106 or later.

**「Impact」** Tailscale users who tunnel non-PQC-ready applications across non-PQC-ready infrastructure gain protection only for the tunneled segment; traffic outside the tunnel and data at rest still require separate safeguards.

**「Community discussion」** Commenters focused on scope: one described the change as a quantum-resistant ephemeral key exchange rather than full quantum resistance for WireGuard&\#x27;s Noise handshake, noting that man-in-the-middle attacks are outside harvest-now-decrypt-later attacks. Another argued that Tailscale&\#x27;s value extends beyond Tailscale itself, because it can shield a non-PQC-ready app across non-PQC-ready infrastructure while traffic is inside the tunnel.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://www.technobezz.com/news/tailscale-adds-post-quantum-key-exchange">Tailscale v1.106 Adds Post-Quantum Key Exchange Between ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#networking`, `#security`

---

<a id="item-tech-news-5"></a>
### [Noema Essay Examines &\#x27;Intellectual Debt&\#x27; from Generative AI Reliance](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 7.0/10

A Noema essay argues that over-reliance on generative AI can accumulate &quot;intellectual debt&quot; by weakening the technical judgment developers need to understand and maintain systems. The piece is conceptual analysis rather than a report of a specific product change or measured outcome. In the accompanying Hacker News discussion, commenters debated where to draw the line between delegating code production and delegating technical decision-making.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「What “intellectual debt” means here」** The essay’s author, James O’Sullivan, uses “intellectual debt” to describe the gap between the conclusions people rely on and what they can justify themselves — a condition he argues can arise even when an AI system’s answer is correct. The framing extends the older software-engineering notion of technical debt, where shortcuts in implementation accrue maintenance costs, to the reasoning and judgment of the people using generative tools.

**「Impact」** For development teams, the discussion points to a concrete review standard: an AI-assisted change needs an author who can explain and maintain it, especially when the code may become foundational. One commenter said they rejected an AI-written pull request for failing that test.

**「Community Discussion」** Several commenters drew a distinction between delegating coding and delegating technical decision-making, with one arguing that implementation can be delegated but the thinking behind a feature should not be. A counterpoint came from a commenter who said AI agents had produced &quot;technical dividends&quot; by speeding CI/CD, monitoring, debugging, and business-flow automation rather than accumulating debt.

<details><summary>References</summary>
<ul>
<li><a href="https://vk.ru/wall-240944168_9991">О’Салливан объясняет, как верные ответы ИИ скрывают пробелы...</a></li>

</ul>
</details>

**Tags**: `#generative AI`, `#intellectual debt`, `#AI-assisted coding`, `#software engineering`, `#developer practices`

---

<a id="item-tech-news-6"></a>
### [Cloudflare targets fully post-quantum deployment by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare announced a plan to be fully post-quantum by 2027, making a public migration commitment as a major internet infrastructure provider. The supplied material is announcement-level: it does not identify the post-quantum algorithms, covered products, customer migration steps, or evidence of a completed deployment. The plan prompted commenters to debate the threat model and cryptographic choices, including whether post-quantum systems address the risks being invoked.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to algorithms intended to remain secure against attacks from quantum computers, which threaten widely used RSA and elliptic-curve cryptography. Cloudflare has already deployed post-quantum protections in parts of its network: a commenter in the project&\#x27;s Hacker News thread said Cloudflare Tunnel has long been post-quantum and that Cloudflare also secures connections to origins \[tool-2-2\].

**「Impact」** Cloudflare customers and downstream users have a public 2027 target to factor into cryptographic-inventory and vendor-risk planning, but the announcement as supplied gives no product-level schedule or compatibility matrix, so teams cannot yet treat it as a migration deadline for specific services.

**「Community discussion」** Commenters questioned both the threat model and the remedy: one asked why post-quantum algorithms would help if the concern is AI-driven cryptanalysis rather than Shor&\#x27;s algorithm, and another cited findings that some post-quantum algorithms are weaker than previously thought. A separate thread warned against complacency outside Cloudflare and cited a post attributed to Cloudflare&\#x27;s CEO telling users to assume RSA and elliptic-curve cryptography are compromised.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet infrastructure`, `#security migration`, `#cryptography policy`

---

<a id="item-tech-news-7"></a>
### [MiniMax-M4: 2.74T-parameter multimodal MoE claims Huawei-chip serving gains](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax released a technical report for M4, a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1-million-token context window; the weights have not yet been published. MiniMax claims leading open-model performance on long-horizon coding and agent tasks, and says a single Huawei Ascend 950DT chip reaches 1,589 tokens/sec decode throughput and 100 tokens/sec per user, beating smaller open models running on Nvidia GB300. Those serving-efficiency claims are vendor-reported and were not independently verified in the supplied material.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** Mixture-of-Experts models activate only a fraction of their parameters for each token; MiniMax says M4 has 2.74 trillion total parameters but activates 66 billion per token, a design intended to keep per-token compute far below the total parameter count. The model is billed as open-weight, though the supplied report says its weights had not yet been released.

**「Weights unreleased, hardware gated」** Because MiniMax has not yet published M4&\#x27;s weights, developers cannot self-host or independently benchmark the 2.74-trillion-parameter model, so near-term testing has to go through a hosted API. Reproducing the claimed 1,589 tps single-chip decode figure would also require access to Huawei Ascend 950DT hardware, a 144GB HBM part that a third-party spec tracker still lists as sampling, meaning most teams cannot verify the domestic-chip efficiency result on their own silicon.

**「Community discussion」** Commenters debated whether M4&\#x27;s benchmark claims will hold up: one reported that M2 and M3 were heavily overfit to benchmarks and did not match expected coding ability in real-world use, urging caution for M4. Another said an OpenRouter test of M4 across reasoning levels produced good results on a pelican prompt, while noting that OpenRouter defaults to Max when no reasoning level is specified.

<details><summary>References</summary>
<ul>
<li><a href="https://customsiliconlist.com/huawei-ascend-950dt/">Huawei Ascend 950DT: Specs, Design Partner, Node, HBM and Status</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#multimodal LLM`, `#mixture-of-experts`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-8"></a>
### [Engineer reports 100k-LOC deletion in AI-assisted physics engine](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A mechanical/product-design engineer with 23 years in hardware, who left Big Tech in April, reports building a first-principles physics engine solo with coding agents and an independent deterministic solver. In a first-person account, the engineer says 1,000+ agent sessions produced roughly 300k lines of code and a test suite about 75% the size of the product; LLMs formulate symbolic residual equations R\(x\) = 0, while the deterministic solver handles the math and goal-seeking. The central change was that newer frontier models made most of a five-month, 89-step stateless pipeline obsolete, allowing a refactor to 15 steps and deletion of about 100k lines of code while extending the engine to new domains. These are unverified author claims, not independently measured results.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**「How the engine splits work」** The project uses a split architecture: LLM coding agents formulate symbolic residual equations, written as R\(x\) = 0, while a separate deterministic solver handles the numerical math and goal-seeking. This boundary lets the author use agents for problem setup without relying on them to perform or verify the solver&\#x27;s calculations. The account comes from a mechanical and product-design engineer with 23 years in hardware who describes this as their first real software build.

**「Impact」** For developers attempting similar agentic builds, the concrete operational risk is rework: the author&\#x27;s 89-step pipeline and roughly 100k lines of scaffolding became largely obsolete after newer models arrived, even though the engine reportedly improved. That argues for keeping generated architecture and tests easy to replace and for actively tracking architectural drift across long agent sessions; the account offers no independent benchmark or failure-rate data.

**「Community discussion」** Commenters focused on the mental load of agentic development: one described it as replacing routine tasks with an &quot;absolute onslaught of tough calls and trade-offs,&quot; while another said they have adapted and find the work more rewarding. Another challenged the idea that the obsolete pipeline was wasted, arguing it may have provided the context the agents needed, and a separate commenter contended that simpler glue-code software jobs are most at risk.

**Tags**: `#AI coding agents`, `#LLM engineering`, `#software architecture`, `#physics engine`, `#developer experience`

---

<a id="item-tech-news-9"></a>
### [Prelude 9B releases fully open European LLM under Apache 2.0](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B has been released as a fully open European LLM under Apache 2.0, with its release note listing the base model, pre- and post-anneal checkpoints, intermediate checkpoints, training data, configuration, code, W&amp;B logs, and evaluation results; an instruct variant is still pending. A 32B follow-up is planned, with a public progress page available to monitor its training. At 9B parameters the release is not a frontier-model breakthrough, and its practical impact remains uncertain.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「About Prelude」** Prelude is OpenEuroLLM&\#x27;s experimental 9B multilingual dense base model, published with intermediate checkpoints and training resources rather than only a final model. Its Hugging Face repository says the base model was trained on Leonardo at CINECA and directs readers to a progress tracker for live status across OpenEuroLLM&\#x27;s training runs.

**「What users can do with the release」** Because the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, configuration, code, and logs are all released under Apache 2.0, teams can reproduce runs or fine-tune from intermediate stages rather than only from final base weights. The instruct variant is still pending, so anyone needing a chat-ready model must currently start from the base checkpoint and do their own tuning.

**「Community Discussion」** Commenters welcomed the Apache-2.0 release and full public observability into training, with one noting that Leonardo and LUMI are backed by EuroHPC JU. Others questioned whether such initiatives will have limited practical impact or be motivated by access to European funding, while saying they hope to be proven wrong and would like to see vision models follow.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9B open European model | Hacker News</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#European AI`, `#training transparency`, `#Apache 2.0`

---

<a id="item-tech-news-10"></a>
### [Ethereum proposal weighs hard fork to save most funds in quantum emergency](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

A 2024 ethresear.ch proposal outlines a hard-fork strategy for an Ethereum quantum emergency, intended to preserve most users’ funds rather than guarantee recovery of all of them. It is a hypothetical recovery plan, not an implemented protocol change, and the surrounding discussion centers on whether a rollback after large-scale theft could still work.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**「Background」** The proposal addresses a specific Ethereum failure mode: a quantum attacker able to derive private keys from public keys could drain addresses whose keys have already been exposed. The ethresear.ch post frames the remedy as an EIP-style hard fork, and a response notes that users would need to download new wallet software to participate in the recovery.

**「Impact」** If such a fork were executed, it would not be limited to Ether: tokens and dependent chains sharing Ethereum’s transaction history would inherit the reverted state, creating coordination and legal exposure, as commenters noted.

**「Community discussion」** Commenters questioned whether a retroactive rollback is still viable, with one arguing that Ethereum’s early DAO reversal is not a precedent because stolen funds could move beyond the chain and dependent cryptocurrencies would also be reverted and might sue. Another asked why crypto would be hit harder than banking, while a third stressed that spending a coin exposes its public key, making private-key derivation the central risk.

<details><summary>References</summary>
<ul>
<li><a href="https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901">How to hard - fork to save most users &#x27; funds in a quantum ...</a></li>
<li><a href="https://www.pqabelian.io/blog/a-response-to-how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency-by-vitalk-buterin">A response to How to hard - fork to save most users ’ funds in ...</a></li>

</ul>
</details>

**Tags**: `#Ethereum`, `#quantum security`, `#cryptography`, `#blockchain governance`, `#hard fork`

---

<a id="item-tech-news-11"></a>
### [SemiAnalysis reports Trainium3 tops GB300 in performance per dollar](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 7.0/10

SemiAnalysis reports that Amazon&\#x27;s Trainium3 is now on InferenceX and is showing higher performance per dollar than GB300, based on the outlet&\#x27;s own micro-benchmarks, which it says validate Annapurna&\#x27;s ML-focused chip design. The article also says Amazon used Re:Invent 2026 to detail a new Trainium3SR SRAM-based low-latency decode chip, Trainium4 and Graviton5. Amazon CEO Andy Jassy said on the Q3 2026 earnings call that external Trainium3 sales will begin next year, following the December 2025 reorganization that made Annapurna a separate organization under Peter DeSantis reporting to Jassy rather than the AWS CEO. Those external sales have not started, and the supplied excerpt does not include absolute benchmark figures or pricing.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Annapurna Labs is Amazon&\#x27;s in-house silicon group, responsible for the Trainium AI accelerators and Graviton CPUs. In December 2025, Amazon placed Annapurna under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than to the AWS CEO, giving the chip group a distinct P&amp;L outside AWS. SemiAnalysis had previously described Trainium2 as being on a path toward competitive custom silicon for both training and inference, and later characterized Trainium3 as &quot;the Amazon Basics TPU.&quot;

**「Impact」** If Amazon follows through on merchant sales next year, organizations that do not want to rent Trainium through AWS would gain a direct purchase option, but they would need pricing, availability, software support and fuller benchmark details that this excerpt does not provide before comparing it with GB300.

**Tags**: `#Amazon Trainium`, `#custom AI silicon`, `#AI hardware`, `#ML inference`, `#semiconductor industry`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [vLLM Adds Day-0 Support for Qwen4-35B-A3B](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

rss · vLLM Blog · Dec 4, 00:00

**「Background」** Qwen4-35B-A3B is a 35B-total, 3B-active mixture-of-experts model with 20B of N-gram embeddings, a 2B multi-token prediction \(MTP\) module, and native 1M-token context. vLLM&\#x27;s day-0 support had to fit that context on one GPU while keeping a short decode step from being dominated by overhead.

**「Solution」** vLLM&\#x27;s answer is architecture-aware serving. Its 40 layers form 10 blocks of three Gated DeltaNet layers and one Qwen Sparse Attention \(QSA\) layer, each followed by a 256-expert MoE; because Gated DeltaNet keeps a fixed-size state, only the 10 QSA layers need a KV cache, and an NVFP4 cache brings a 1M-token context to 8 GiB versus 80 GiB with BF16 full attention, while the 20.5 GB N-gram table sits in pinned host memory, gathered over a side stream. To cut overhead, vLLM replays MTP draft steps 2–3 as one CUDA graph via in-place GPU metadata updates, spreads top-k/top-p masking across SMs, and uses programmatic dependent launch \(PDL\) to overlap dependent kernels. On one B300 with FP8 weights, the team reports 514 output tokens/s for one request \(1.91 ms TPOT, 46 ms TTFT\). For RL, VLLM\_BATCH\_INVARIANT=1 on GB200 gave 0/682,536 bit mismatches across 10 DAPO steps, versus 97.8% divergent tokens without it, at 92.7% of rollout throughput \(6,322 tokens/s\), with uncached 8K-in/1K-out at 79.4%.

**「Takeaway」** The vLLM team&\#x27;s broader point is that for small-active-parameter models, serving gains come as much from removing host, launch, and sampling overhead as from the model&\#x27;s math, and that bitwise-reproducible RL is attainable on day 0—at a measurable throughput cost.

**Tags**: `#vLLM`, `#LLM inference`, `#MoE`, `#NVFP4 KV cache`, `#batch invariance`

---

<a id="item-tech-blog-2"></a>
### [AI Mathematics: Proof Discovery Before Lean, Not Brute Force](https://seangoedecke.com/ai-mathematics-does-not-rely-on-brute-force/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 4, 00:00

**「Background」** A common explanation for headline AI mathematics results is brute force: generate millions of candidate proofs and use Lean, a proof assistant, to check them until one passes. Sean Goedecke asks whether that framing is accurate.

**「Solution」** He argues no, though he concedes that most evidence comes from labs and secondhand accounts. In OpenAI&\#x27;s August proofs drop, proofs were found, prepared into manuscripts with human help, and only then formalized in Lean; in October, OpenAI says the ETH disproof was discovered in natural language on October 16 and formalized the next day, with the local smoothing conjecture formalized the day after discovery. Kevin Buzzard reports that OpenAI told him its May Unit Distance disproof was not Lean-formalized, and that a separate group formalized it a week later; he also relays Akhil Mathew obtaining a counterexample from Sol before using Fable for Lean. Anthropic&\#x27;s Riemann Hypothesis lower-bound work was informal before Lean, and a released subagent transcript contains natural-language reasoning but no Lean code. DeepMind&\#x27;s AlphaProof and Harmonic&\#x27;s Aristotle do use formal search or a mix, Goedecke notes, but he says they are not behind the headline results. He allows that LLMs may try many human-like lines of reasoning and have not yet produced brand-new mathematical ideas, but says this is not the brute-force solver picture; the appeal of that picture, he suggests, is that it protects the belief that AI cannot have creative insight.

**「Takeaway」** Goedecke&\#x27;s conclusion is that AI mathematics is better understood as human-like natural-language proof discovery followed by Lean verification, not lucky search over vast proof spaces; the brute-force story persists mainly because it makes surprising AI mathematical creativity easier to dismiss.

**Tags**: `#AI mathematics`, `#Lean formalization`, `#LLM reasoning`, `#proof verification`, `#brute-force search`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Coinbase and Blockchain.com lend Trump Media $450 million](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

Coinbase and Blockchain.com lent Trump Media a combined $450 million — $250 million and $200 million respectively — helping it meet a nearly $900 million debt repayment deadline, according to a securities filing.

rss · CNBC Finance · Dec 3, 16:13

**「Background」** Trump Media took on the debt in 2025 as part of a $2.4 billion fundraising to build a bitcoin treasury, with investors able to demand repayment on Nov. 30; the new loans came less than a month after Coinbase won final conditional approval for a federal bank charter to safeguard crypto.

**「Impact」** Trump Media now faces regular interest payments, including an 8.15% annual rate on Blockchain.com’s loan, and puts some of its pledged bitcoin at risk if it cannot repay.

<details><summary>References</summary>
<ul>
<li><a href="https://plainbtc.com/articles/coinbase-occ-national-trust-charter-nov-2026">Coinbase wins full federal trust charter from the OCC | PlainBTC</a></li>

</ul>
</details>

**Tags**: `#Trump Media`, `#crypto lending`, `#political donations`, `#crypto regulation`, `#Coinbase`

---

<a id="item-finance-news-2"></a>
### [Trump signs law easing permitting for power plants and grids](https://www.whitehouse.gov/fact-sheets/2026/12/fact-sheet-president-trump-signs-bipartisan-american-affordability-and-jobs-act-into-law/) ⭐️ 8.0/10

President Trump signed the bipartisan American Affordability and Jobs Act, which shortens environmental review and permitting for power plants, transmission grids and pipelines and requires data center operators to bear all transmission costs. Trump said the US would catch up with China, while environmental groups called the law the biggest rollback of environmental protection in 60 years.

telegram · zaihuapd · Dec 4, 01:20

**「Background」** The law, the Bipartisan American Affordability and Jobs Act, changes a federal permitting system that the White House says can leave projects stalled for years in environmental reviews and lawsuits.

**「Impact」** Data-center operators will have to cover the full transmission costs for their facilities, a direct cost increase for power-intensive projects and a shift in how grid upgrades are funded.

<details><summary>References</summary>
<ul>
<li><a href="https://www.whitehouse.gov/releases/2026/12/president-trumps-historic-permitting-reform-legislation-will-lower-costs-unleash-american-energy-and-get-america-building-again/">President Trump’s Historic Permitting Reform Legislation Will ...</a></li>
<li><a href="https://www.techtarget.com/news/data-center-operators-might-pay-55-billion-under-senate-bill/873521/">Data center operators might pay $55 billion under Senate bill</a></li>
<li><a href="https://gridstrategiesllc.com/grid-funding-from-data-centers-in-baaja/">Grid Funding from Data Centers in the Bipartisan American ...</a></li>

</ul>
</details>

**Tags**: `#energy policy`, `#permitting reform`, `#US politics`, `#data centers`, `#environmental regulation`

---

<a id="item-finance-news-3"></a>
### [福特因排气系统缺陷全球召回近80万辆汽车](https://weibo.com/1642634100/RugL85SYQ) ⭐️ 7.0/10

福特因排气系统缺陷在全球召回近80万辆汽车，其中美国约70.4万辆，涉及部分搭载1.5升发动机的2020至2022款锐际和2021至2024款烈马运动版。美国国家公路交通安全管理局称，催化器可能开裂，使含一氧化碳的废气在发动机怠速时进入车厢，福特已获悉两起可能相关的死亡案例。

telegram · zaihuapd · Dec 3, 15:35

**「背景」** 催化转化器是排气部件，负责将一氧化碳等有害气体转化为危害较小的气体；召回通知指出，此次召回涉及该转化器的进气锥开裂，废气在发动机怠速时泄漏。

**「影响」** 此次召回直接涉及上述车型的车主，他们在发动机怠速时可能面临车厢内一氧化碳浓度升高的风险。

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/02/ford-recalls-704000-us-suvs-for-carbon-monoxide-leaks.html">Ford recalls 800,000 U.S. SUVs for carbon monoxide leaks - CNBC</a></li>

</ul>
</details>

**Tags**: `#福特`, `#汽车召回`, `#汽车安全`, `#NHTSA`, `#消费者安全`

---