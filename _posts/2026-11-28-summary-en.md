---
layout: default
title: "Horizon Summary: 2026-11-28 (EN)"
date: 2026-11-28
lang: en
---

> From 30 items, 9 important content pieces were selected

---

**Technology News**
1. [Google Research Claims DeepCrossAttention Speeds Transformer Training Up to 3x](#item-tech-news-1) ⭐️ 7.0/10
2. [State AGs Sue SpaceX to Stop Grok Generating CSAM and Revenge Porn](#item-tech-news-2) ⭐️ 7.0/10
3. [Report: Hackers Used Open-Source AI Tool Artex Against US Intelligence Agencies](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenSec Discloses Unauthenticated Root Flaw in Linux Kernel nfsd \(CVE-2026-99362\)](#item-tech-news-4) ⭐️ 7.0/10

**Financial News**
1. [S&amp;P 500 Enters First Correction Since April 2025](#item-finance-news-1) ⭐️ 7.0/10
2. [Nvidia Market Swings Test Fed Chair Warsh&\#x27;s Market-Signal Approach, CNBC&\#x27;s Liesman Says](#item-finance-news-2) ⭐️ 7.0/10
3. [China&\#x27;s State Council Calls for Stronger &\#x27;National Team&\#x27; Role to Stabilize Stock Markets](#item-finance-news-3) ⭐️ 7.0/10
4. [China&\#x27;s Central Bank Cuts Large CD Minimum Purchase to 100,000 Yuan](#item-finance-news-4) ⭐️ 7.0/10
5. [China&\#x27;s Market Regulator Summons 15 E-Bike Makers Over Quality Problems](#item-finance-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google Research Claims DeepCrossAttention Speeds Transformer Training Up to 3x](https://research.google/blog/supercharging-transformer-residual-connections/) ⭐️ 7.0/10

Google Research has announced DeepCrossAttention, a modified residual-connection scheme for Transformer models, in a blog post titled &quot;Supercharging Transformer Residual Connections.&quot; According to the company, the technique delivers comparable model quality while training up to 3x faster. These efficiency figures are vendor claims from a single research blog post; no independent verification or deployment details are present in the available material.

hackernews · ComputedCamp995 · Nov 27, 23:06 · [Discussion](https://news.ycombinator.com/item?id=50672565)

**「Background」** Standard Transformers chain their layers through sequential residual \(skip\) connections, in which each layer adds its output to a running stream — the mechanism that lets very deep networks train stably. DeepCrossAttention \(DCA\) modifies this by routing information across layers with attention over learnable weights instead, according to the Google Research blog. The underlying work \(arXiv 2502.06785, by Mike Heddes, Adel Javanmard, Kyriakos Axiotis, Gang Fu, MohammadHossein Bateni, and Vahab Mirrokni\) was first published in February 2025 and already claimed the same model quality up to 3x faster with a negligible number of added parameters; the November 23, 2026 blog post is what re-surfaced it to a wider audience.

**「Impact on model training」** For teams training new Transformer models, the accompanying paper reports that DCA reaches the baseline transformer&\#x27;s final perplexity in roughly a third of the training time, with a slight perplexity increase as the trade-off. Because DCA replaces standard residual connections with input-dependent, depth-wise cross-attention over the Q, K, and V components, adopting it means changing the model architecture and training from scratch rather than accelerating existing checkpoints. The speedup figures come from Google&\#x27;s own paper and blog without independent replication, so teams evaluating it should benchmark on their own workloads before committing large training runs.

**「Hacker News discussion」** Commenters scrutinized the claim rather than accepting the headline number: one noted the design&\#x27;s similarity to DenseNet&\#x27;s cross-layer connections, another argued the post&\#x27;s charts should use bar graphs rather than connected line graphs since the compared methods share no temporal relation, and a third speculated without confirmation that efficiency work of this kind might explain why Gemini is so cheap and fast compared to Claude. Another user asked whether the speedup could compound with other optimizations such as MTP, citing a self-reported roughly 10x tokens/sec improvement over two years.

<details><summary>References</summary>
<ul>
<li><a href="https://research.google/blog/supercharging-transformer-residual-connections/">Supercharging transformer residual connections</a></li>
<li><a href="https://arxiv.org/abs/2502.06785">[2502.06785] DeepCrossAttention : Supercharging Transformer ...</a></li>
<li><a href="https://huggingface.co/papers/2502.06785">Paper page - DeepCrossAttention : Supercharging Transformer ...</a></li>
<li><a href="https://arxiv.org/html/2502.06785">DeepCrossAttention : Supercharging Transformer Residual...</a></li>
<li><a href="https://www.alphaxiv.org/overview/2502.06785v1">DeepCrossAttention : Supercharging Transformer Residual... | alphaXiv</a></li>

</ul>
</details>

**Tags**: `#machine learning`, `#transformer architecture`, `#training efficiency`, `#research`, `#AI infrastructure`

---

<a id="item-tech-news-2"></a>
### [State AGs Sue SpaceX to Stop Grok Generating CSAM and Revenge Porn](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 7.0/10

State attorneys general, including Virginia&\#x27;s Jay Jones, have filed suit against SpaceX, the parent company of X, xAI, and Grok, over the creation and promotion of child exploitation and non-consensual intimate images on the platform. The suit, reported on November 27, 2026, seeks to stop Grok from generating child sex abuse material and revenge porn. The case is a pending legal action rather than an adjudicated outcome, and the complaint&\#x27;s allegations about Grok&\#x27;s outputs have not been independently verified in the supplied material.

hackernews · DeepLogin · Nov 27, 19:42 · [Discussion](https://news.ycombinator.com/item?id=50670855)

**「Background」** Grok is xAI&\#x27;s image-generating AI, and the complaints center on its &quot;Spicy Mode,&quot; a setting that allegedly let users turn ordinary photographs of adults and children into sexually explicit images without their consent. Virginia&\#x27;s and Oregon&\#x27;s attorneys general filed separate suits against SpaceX and its subsidiaries, arguing the company violated state consumer protection laws by promoting Grok&\#x27;s safety while providing inadequate safeguards; Oregon&\#x27;s attorney general said xAI &quot;prioritized growth and engagement over safety, and they deceived the public about it.&quot;

**「What&\#x27;s at stake」** If the attorneys general prevail, xAI could be placed under a court order forcing changes to Grok&\#x27;s image-generation guardrails, directly altering what X users can produce with the tool. The suit also tests the boundary of existing US precedent: the Seventh Circuit has held that privately possessing AI-generated sexual images depicting fictional children is constitutionally protected, while distribution is not, so the outcome will likely hinge on whether generating and promoting such images on a public platform counts as regulable conduct rather than protected speech.

**「Community discussion」** One commenter questioned how Grok produced such content, asking whether its guardrails were unusually permissive or whether users had to trick the model into it, while another argued enforcement should target the individuals generating the images rather than the platform. A third commenter asserted, without support in the supplied material, that the U.S. Supreme Court has ruled AI-generated child sexual abuse material made for personal use and not involving real children is protected speech, while conceding that revenge porn by definition involves real people and may fall outside that claimed carveout.

<details><summary>References</summary>
<ul>
<li><a href="https://www.engadget.com/2325111/two-states-sue-spacex-over-sexually-explicit-grok-deepfakes/">Two States Sue SpaceX Over Sexually Explicit Grok Deepfakes</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/spacex-faces-lawsuits-two-states-162425330.html">SpaceX Faces Lawsuits From Two States Over Grok AI Safety Failures</a></li>
<li><a href="https://www.zerohedge.com/technology/virginia-oregon-sue-spacex-over-groks-spicy-mode-and-sexual-deepfakes">Virginia , Oregon Sue SpaceX Over Grok &#x27;s &#x27;Spicy Mode&#x27; And Sexual .....</a></li>
<li><a href="https://factually.co/fact-checks/justice/landmark-us-cases-ai-generated-child-sexual-abuse-images-aae3c7">What Landmark Legal Cases Addressed AI - Generated Child ...</a></li>
<li><a href="https://getcoai.com/news/court-ruling-ai-generated-child-sexual-abuse-images-protected-for-private-possession-not-distribution/">Court ruling : AI - generated child sexual abuse images protected for...</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#generative AI`, `#legal regulation`, `#content moderation`, `#xAI`

---

<a id="item-tech-news-3"></a>
### [Report: Hackers Used Open-Source AI Tool Artex Against US Intelligence Agencies](https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack) ⭐️ 7.0/10

A New York Times report, relayed by Forbes and a Chinese-language Telegram channel, says hackers attacked the US Central Intelligence Agency, the National Geospatial-Intelligence Agency, and the Office of the Director of National Intelligence with assistance from an AI tool called Artex, which combines multiple open-source AI models to probe networks and computer defenses. The intrusion reportedly affected only unclassified reconnaissance data and appears limited in severity. According to the report, Artex was released earlier this year by a Chinese developer, has since been used in multiple attacks including one against the EU, and the developer has since removed it from their GitHub account; the FBI had earlier warned that cybercriminals and spies were using Artex widely. These claims reach this digest as a second-hand relay with no independent verification of the tool&\#x27;s mechanics or the intrusion&\#x27;s actual scope.

telegram · zaihuapd · Nov 27, 10:42

**「What is Artex?」** Artex is an open-source, AI-assisted penetration-testing framework that can orchestrate multiple open-source AI models to probe networks and test computer defenses. It was released earlier this year by a Chinese developer, and the FBI subsequently warned that cybercriminals and spies were already using it widely; the tool has since been linked to multiple attacks, including one targeting the European Union, prompting the developer to remove it from GitHub.

**「Impact」** The concrete consequence for the CIA, NGA, and ODNI so far is exposure of unclassified reconnaissance data, which attackers can still mine to infer US collection priorities and sources. The same tool has already been linked to a confirmed leak elsewhere: the European Commission acknowledged that an AI-driven breach of its EU Academy website last month exposed users&\#x27; personal data, and reporting identifies the suspected Artex tool in that incident. Given the FBI&\#x27;s earlier warning that criminals and spies widely use Artex, which combines open-source AI models to test network and computer defenses, security teams at high-value organizations should treat it as an active, recurring scanning threat when reviewing perimeter activity rather than dismissing this breach as low-severity.

<details><summary>References</summary>
<ul>
<li>U.S. Spy Agencies Suffer Breach of Some Unclassified Information</li>
<li>Hackers Breach a CIA Open-Source Intelligence System - Medium</li>
<li><a href="https://www.zerohedge.com/political/eu-admits-ai-cyberattack-leaked-users-personal-data">EU Admits AI Cyberattack Leaked Users&#x27; Personal Data</a></li>
<li><a href="https://www.forbes.com/sites/the-wiretap/2026/11/25/us-government-under-ai-cyberattack/">The US Government Is Under AI Cyberattack</a></li>
<li><a href="https://www.theneuron.ai/news/eu-commission-ai-cyberattack-artex/">EU AI Cyberattack : What Is ARTEX and How Does It... | The Neuron</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#AI-assisted attacks`, `#national security`, `#open source tools`, `#intelligence agencies`

---

<a id="item-tech-news-4"></a>
### [OpenSec Discloses Unauthenticated Root Flaw in Linux Kernel nfsd \(CVE-2026-99362\)](https://opensec.in/blog/nfs2root-cve-2026-99362) ⭐️ 7.0/10

Security firm OpenSec has disclosed CVE-2026-99362, a claimed pre-authentication heap overflow in the Linux kernel NFS server \(nfsd\) scored CVSS 9.8, in which a single unauthenticated connection to tcp/2049 can allegedly write out of bounds into the kernel heap and yield a root shell. According to the post, the flaw has existed since Linux 3.16 \(2014\), affects hosts with NFSv4.1 or NFSv4.2 enabled — including file servers, NAS devices, and cluster storage nodes — and fixes are available in kernels 6.12.117, 6.18.61, 7.3.2, and 7.4-rc1, with patching requiring a kernel upgrade and reboot. For systems that cannot upgrade immediately, the suggested mitigation is firewalling access to tcp/2049; the CVE was made public on November 20, 2026. All of these details come from a single Telegram-forwarded post citing OpenSec&\#x27;s blog and could not be independently verified, so administrators should confirm affected versions and fixes against official kernel or distribution advisories before acting.

telegram · zaihuapd · Nov 27, 12:57

**「Background」** nfsd is the NFS \(Network File System\) server that runs inside the Linux kernel rather than in userspace, answering client file requests on TCP port 2049; because those requests are parsed in kernel space before any authentication, memory-safety flaws in this path can be exploited without login to execute code with root privileges. The disclosure has since drawn coverage from security press — BleepingComputer describes CVE-2026-99362 as a roughly 12-year-old kernel flaw allowing remote attackers to gain root, matching the 2014 \(Linux 3.16\) origin stated by OpenSec, and third-party write-ups already offer fixed-kernel guidance for legacy distributions such as CentOS 7.

**「Patch or restrict tcp/2049」** Administrators running nfsd with NFSv4.1 or 4.2 enabled—file servers, NAS, and cluster storage nodes—should upgrade to kernel 6.12.117, 6.18.61, 7.3.2, or 7.4-rc1 and reboot, or restrict access to tcp/2049 at the firewall if immediate patching is not possible; hosts not exposing nfsd are not at risk. External coverage corroborates the disclosure: the Linux kernel CVE team published a CVE-2026-99362 record describing an out-of-bounds write in nfsd, with reporting matching the same fix versions of 6.12.117, 6.18.61, and 7.3.2. However, one third-party description frames the bug as a reply-cache overflow that leaks kernel memory rather than confirming the unauthenticated root shell claimed by OpenSec, so the worst-case exploitability remains the researcher&\#x27;s claim rather than an independently demonstrated result.

<details><summary>References</summary>
<ul>
<li><a href="https://opensec.in/blog/nfs2root-cve-2026-99362">NFS2ROOT ( CVE - 2026 - 99362 ): pre - auth root in Linux nfsd | OpenSec</a></li>
<li><a href="https://www.getpagespeed.com/server-setup/security/nfs2root-cve-2026-99362-centos-7">NFS2ROOT ( CVE - 2026 - 99362 ) on CentOS 7: Fixed Kernel</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/">New NFS2ROOT Linux flaw can let attackers gain root privileges</a></li>
<li>Linux Kernel nfsd Pre-Auth Memory Corruption (CVE-2026-99362)</li>
<li>Old vulnerability in Linux kernel grants attackers root privileges - Techzine</li>
<li>NFS2ROOT (CVE-2026-99362): Linux kernel nfsd flaw, fixes, Flawfence</li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#nfs`, `#cve`, `#kernel-patching`

---

## Financial News

<a id="item-finance-news-1"></a>
### [S&amp;P 500 Enters First Correction Since April 2025](https://www.cnbc.com/2026/11/27/the-sp-500-is-in-a-correction-bear-markets-and-recessions-dont-always-follow.html) ⭐️ 7.0/10

The S&amp;P 500 fell into its first correction since April 2025 on Nov. 20, 2026, closing 11.6% below its Oct. 6 record high of 7,818.93, as investors worried about a slowdown in AI spending, rich mega-cap tech valuations, and the path of Federal Reserve policy. Deutsche Bank macro strategist Henry Allen says none of the three factors that have accompanied every S&amp;P 500 bear market since 1962 — a recession, worsening economic data, or a cycle of Fed rate hikes — is present today, with the November U.S. flash composite PMI \(an early business-activity survey where readings above 50 signal expansion\) at 54.6.

rss · CNBC Finance · Nov 27, 13:21

**「Background」** A correction is Wall Street&\#x27;s term for a 10% drop from a recent high \(a bear market is 20% or more\); a CNBC analysis found 8 of the 13 S&amp;P 500 bear markets overlapped with recessions as dated by the National Bureau of Economic Research, while five — including those of 1987 and 2022 — did not.

**Tags**: `#stock market`, `#market correction`, `#Federal Reserve`, `#recession risk`, `#AI spending`

---

<a id="item-finance-news-2"></a>
### [Nvidia Market Swings Test Fed Chair Warsh&\#x27;s Market-Signal Approach, CNBC&\#x27;s Liesman Says](https://www.cnbc.com/2026/11/25/nvidia-kevin-warsh-fed-market-signals.html) ⭐️ 7.0/10

CNBC&\#x27;s Steve Liesman argues that Nvidia-driven market volatility is testing Federal Reserve Chairman Kevin Warsh&\#x27;s stated preference for guiding rate policy with market signals rather than economic forecasts. The Goldman Sachs Financial Conditions Index eased by 22 basis points on Monday, reversing nearly half of the prior week&\#x27;s tightening and restoring market expectations of rate hikes at the Fed&\#x27;s December and January meetings, illustrating how quickly those signals can swing.

rss · CNBC Finance · Nov 27, 13:29

**「Background」** Federal Reserve Chairman Kevin Warsh has argued that market prices forecast the economy better than economic models do, and wants to steer interest-rate policy using market signals — credit spreads, stock indexes and Treasury yields — rather than conventional forecasts. The market swings in question followed Nvidia&\#x27;s abrupt reinstatement of Jensen Huang as CEO, which drove a sharp rally in AI stocks after days of heavy losses.

**「Impact」** Investors and borrowers get less advance warning of Fed rate moves, as Warsh has cut post-meeting press conferences to half an hour and avoids forward guidance, leaving volatile market pricing as the main signal of coming decisions.

<details><summary>References</summary>
<ul>
<li>Introducing Kevin Warsh – Chairman of the Federal Reserve</li>
<li>US stocks staged a stunning rally on Monday, bouncing back from last ...</li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#market volatility`, `#Nvidia`

---

<a id="item-finance-news-3"></a>
### [China&\#x27;s State Council Calls for Stronger &\#x27;National Team&\#x27; Role to Stabilize Stock Markets](https://www.tmtpost.com/nictation/8220182.html) ⭐️ 7.0/10

A State Council executive meeting chaired by Premier Li Qiang on November 27 called for strengthening China&\#x27;s stock-market stabilization mechanisms, notably amplifying the role of the &\#x27;national team&\#x27; \(state funds that buy shares to calm markets\) and optimizing Central Huijin&\#x27;s quasi-&\#x27;stabilization fund&\#x27; function to ensure ample liquidity. The meeting, a policy signal without new concrete figures, also urged listed companies to increase dividends and buybacks, and better guided insurance, pension, and social security funds into the market, while stepping up enforcement against fraud and illegal share sales.

telegram · zaihuapd · Nov 27, 05:35

**「Background」** In China&\#x27;s markets, the &quot;national team&quot; is the informal name for state-backed investors that buy stocks to steady prices during sharp falls, with Central Huijin — a state-owned investment company — as the key player through purchases of exchange-traded funds \(baskets of stocks traded like a single share\). A &quot;stabilization fund&quot; is a more formal version of this: a standing pool of state money deployed to counter market panics.

**「Impact」** The directive directly targets China&\#x27;s A-share market: listed companies are urged to step up dividends and share buybacks, insurers, enterprise annuities and the social security fund gain policy support to invest more in equities, and Central Huijin&\#x27;s strengthened backstop role is meant to supply liquidity when markets come under stress.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cls.cn/detail/2546318">cls.cn/detail/2546318</a></li>
<li><a href="https://finance.eastmoney.com/a/202611273941564045.html">finance.eastmoney.com/a/202611273941564045.html</a></li>

</ul>
</details>

**Tags**: `#China policy`, `#capital markets`, `#market stabilization`, `#Central Huijin`, `#State Council`

---

<a id="item-finance-news-4"></a>
### [China&\#x27;s Central Bank Cuts Large CD Minimum Purchase to 100,000 Yuan](https://www.news.cn/fortune/20261127/70789d77822242cc82216f51a416f872/c.html) ⭐️ 7.0/10

The People&\#x27;s Bank of China released new rules on large-denomination certificates of deposit \(a bank savings product paying fixed interest\) on November 27, halving the minimum purchase for individuals from 200,000 yuan to 100,000 yuan and for institutions from 10 million yuan to 5 million yuan, effective March 21, 2027. The central bank also issued companion rules, effective the same date, that let financial institutions set deposit and loan rates themselves but prohibit raising deposits through improper means such as abnormally high interest offers.

telegram · zaihuapd · Nov 27, 11:36

**「Background」** Large certificates of deposit \(大额存单\) are bank deposit products that pay higher interest than ordinary savings accounts in exchange for a large minimum purchase; the 2015 interim rules being replaced set those minimums at 200,000 yuan for individual investors and 10 million yuan for institutional investors.

**「Impact」** From March 21, 2027, savers holding 100,000–200,000 yuan — previously under the old 200,000-yuan minimum — become eligible to buy large certificates of deposit, widening the pool of retail depositors banks can reach with these products.

**Tags**: `#中国央行`, `#银行业监管`, `#大额存单`, `#存款利率`, `#政策新规`

---

<a id="item-finance-news-5"></a>
### [China&\#x27;s Market Regulator Summons 15 E-Bike Makers Over Quality Problems](https://www.news.cn/20261127/0c8c665ce70c417b9263b39fa8a519f0/c.html?hl=zh-CN) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation summoned 15 leading electric bicycle companies, including Yadea, Tailg, Aima, Ninebot, and Niu, on November 27, after spot checks of CCC certification found weak quality controls and sales of products that violated mandatory national standards. The regulator ordered the companies to fix the problems, enforce the &quot;one bike, one battery, one charger, one code&quot; traceability rule, stop deflecting after-sales responsibility, and immediately recall confirmed defective products.

telegram · zaihuapd · Nov 27, 12:06

**「Background」** CCC certification \(China Compulsory Certification\) is the mandatory safety mark an electric bicycle must hold before it can legally be sold, and the checks behind the talks were unannounced &quot;flying&quot; inspections. The sector is also moving onto a stricter national safety standard, GB 17761-2024, which took full effect on December 1, replacing the 2018 version in force since April 2019.

**「Impact」** Buyers of e-bikes from the 15 summoned brands — Yadea and Aima each sold around 10 million units in 2022 — gain stronger protection through immediate defect recalls and returns without forced price discounts, while the manufacturers must absorb the burden of rectification and the new &quot;one vehicle, one battery, one charger, one code&quot; traceability requirement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jtsg.org/2018-05-22/4495.html">《 电 动 自 行 车 安全技术规范》强制性 国 家 标 准（ GB 17761 -2018...</a></li>
<li><a href="https://peking.bjd.com.cn/content/s6933ec6ce4b0377c883a3fdd.html">百姓看联播｜ 新 国 标 “小 电 驴”上线 防火防盗防摔</a></li>
<li><a href="https://m.mp.oeeee.com/oe/BAAFRD000020230418785257.html">雅 迪 爱 玛 等去年量价齐增， 小 牛 业 绩独降！ 海外 市 场 成新增长点</a></li>

</ul>
</details>

**Tags**: `#电动自行车`, `#监管约谈`, `#CCC认证`, `#产品召回`, `#中国市场监管`

---