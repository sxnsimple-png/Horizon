---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 40 items, 10 important content pieces were selected

---

**Technology News**
1. [CIRG&\#x27;s Initial Assessment of Anthropic&\#x27;s Structured-Lattice Quantum Attack Finding](#item-tech-news-1) ⭐️ 8.0/10
2. [Lemire: Polished Writing No Longer Signals Competence](#item-tech-news-2) ⭐️ 7.0/10
3. [Vinnie Falco: C++ Must Modernize Its Tooling and Ecosystem](#item-tech-news-3) ⭐️ 7.0/10
4. [Cloudflare Cryptographers Say ML-KEM and ML-DSA Remain Safe](#item-tech-news-4) ⭐️ 7.0/10
5. [NVIDIA to Require Non-U.S. Neoclouds to Verify GPU Location via Fleet Intelligence](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Proposes Adjustable Capability Caps for Superintelligence](#item-tech-news-6) ⭐️ 7.0/10
7. [MediaTek, Marvell and Broadcom Pursue Custom HBM Base-Die Memory Design](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Using AI Well Requires Persistent Disagreement](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [UK compute lessor Nscale signs estimated $3bn in AI compute leases with Tencent and ByteDance](#item-finance-news-1) ⭐️ 7.0/10
2. [China Extends Visa-Free Entry for 49 Countries Through End of 2028](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [CIRG&\#x27;s Initial Assessment of Anthropic&\#x27;s Structured-Lattice Quantum Attack Finding](https://cirg.org/statements/1/) ⭐️ 8.0/10

CIRG \(cirg.org\) published an initial assessment of Anthropic&\#x27;s research showing that the fastest quantum attacks on structured module lattices — the mathematical foundation of the NIST-standardized post-quantum algorithms ML-KEM and ML-DSA — scale quasi-polynomially with lattice dimension rather than the previously assumed exponential rate. The result overturns a core asymptotic security assumption for structured lattice cryptography, but no practical security is broken: the attack&\#x27;s complexity exceeds 2^1000 operations, far beyond NIST&\#x27;s security targets \(roughly 2^128 for AES-128-equivalent strength\), and no cryptographically relevant quantum computer exists. Anthropic&\#x27;s report also found no improvement in classical attacks on mainstream lattice cryptosystems and no improvement in quantum attacks on unstructured lattices, whose theoretical foundations its other findings actually strengthened.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**「Background」** ML-KEM and ML-DSA are the structured-lattice schemes NIST standardized for post-quantum key encapsulation and digital signatures, and their security rests on the assumed hardness of problems such as Module-LWE and Ring-LWE even against quantum attackers. The security analysis behind these standards had assumed the best quantum attacks on structured module lattices scale exponentially as problem size grows, an assumption that Anthropic&\#x27;s newly published research — a 283-page monograph titled &quot;Galactic quasi-polynomial quantum algorithms for integral and module lattices&quot; — overturns with a reportedly AI-discovered algorithm that scales quasi-polynomially on certain instances. The statement assessed here is CIRG&\#x27;s initial evaluation of those findings, and press coverage of the underlying work notes that the algorithm&\#x27;s computational cost is far too high to run, leaving current ML-KEM and ML-DSA deployments secure for now.

**「Practical impact on PQC deployments」** Organizations migrating to post-quantum cryptography should continue their existing ML-KEM and ML-DSA rollouts unchanged: CIRG, a group of 21 academic and industry cryptographers, explicitly recommends continuing the PQC transition, and no NIST security target is broken because the attack&\#x27;s complexity exceeds 2^1000 and no cryptographically relevant quantum computers exist. No algorithm replacements or roadmap changes are warranted today — Anthropic reports no improvement in classical attacks on mainstream lattice systems and unaffected unstructured-lattice alternatives exist — so the concrete action for standards bodies and deployers is monitoring follow-up cryptanalysis rather than altering deployments.

**「Community discussion」** Hacker News commenters largely agreed the result is a theoretical weakening rather than a practical break: thomascountz noted that no NIST security targets are affected because 2^1000 operations vastly exceeds the roughly 2^128 cost of brute-forcing AES-128, while BoppreH emphasized that no cryptographically relevant quantum computers exist today and unaffected post-quantum alternatives remain available. Alien1Being quoted Anthropic&\#x27;s report stating that classical attacks on mainstream lattice systems and quantum attacks on unstructured lattices saw no improvement, with the unstructured-lattice foundations strengthened.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but ...</a></li>
<li><a href="https://quantumcomputingreport.com/anthropic-publishes-ai-discovered-quasi-polynomial-quantum-algorithm-for-structured-lattices/">Anthropic Publishes AI-Discovered Quasi-Polynomial Quantum ...</a></li>
<li><a href="https://casrai.org/news/anthropic-post-quantum-lattice-cryptography-research-nist-standards-2026">Anthropic Lattice Cryptography &amp; NIST PQC Safety — CASRAI</a></li>
<li><a href="https://cirg.org/statements/1/">Initial Assessment of Anthropic ’s Findings on Lattice ... — CIRG</a></li>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50707834">Initial Assessment of Anthropic &#x27;s Findings on Lattice Cryptography ...</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum-cryptography`, `#lattice-based-crypto`, `#quantum-computing`, `#security-research`

---

<a id="item-tech-news-2"></a>
### [Lemire: Polished Writing No Longer Signals Competence](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 7.0/10

In a November 30, 2026 blog post, computer science researcher Daniel Lemire argues that LLMs have made polished writing cheap, so a paper — and analogous artifacts such as design documents — no longer signals the competence or effort that well-written prose once did. This is an opinion argument rather than a measured result, but practitioner reports in the accompanying 217-comment Hacker News discussion corroborate the shift: a reviewer on two top CS conference program committees says typos and grammar mistakes have nearly vanished from submissions while many have become essentially incomprehensible, and an industry engineer says design documents that once marked senior-level engineers can now be generated with minimal effort and fall apart under scrutiny. Lemire&\#x27;s stated answer to what academics should do instead is to work on solving actual problems.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**「Background」** The post rests on the notion of a well-written paper as a costly signal: producing a solid scientific manuscript used to require massive effort, with even highly productive professors historically turning out about five per year, and researchers publishing 30–50 annually typically credited for funding or lab leadership rather than the writing itself. Lemire writes as an editor of a well-established journal, grounding his argument in the number of manuscripts he now receives weekly.

**「Impact」** For reviewers and hiring managers, polished writing can no longer serve as a proxy for effort or seniority. A program-committee member on two top CS conferences reports that, across roughly 30 submissions read this year, typos and grammar mistakes have nearly vanished while many papers have become incomprehensible, and an industry manager reports that LLM-generated design documents &quot;quickly fall apart under scrutiny,&quot; ending their usefulness as a senior-engineer signal. The adjustment both describe is the same: evaluate authors by probing whether they can explain and defend the content, rather than judging the artifact&\#x27;s surface quality, which is more labor-intensive per paper or document. The change is visible beyond self-reported anecdotes: a study of peer-review texts found they became longer, more fluent, and more linguistically standardized after LLMs emerged, particularly among lower-confidence reviewers.

**「Community discussion」** A reviewer with about 10 years of experience, serving on two top CS conference program committees, reported that across roughly 30 submissions this year typos and grammar mistakes have nearly vanished while a large number of submissions became essentially incomprehensible; an industry engineer reported the same erosion for design documents, which no longer distinguish senior engineers because anyone can generate them without understanding what the agent wrote. Other commenters pushed back or extended the point: a PhD candidate argued paper quality has always been relative, so the proper response is producing higher-quality papers as thresholds shift, while others noted that writing is itself a way of learning and that academics should aim to further understanding of the world rather than only solve &quot;actual problems.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/">Writing a paper is no longer a signal – Daniel Lemire&#x27;s blog</a></li>
<li><a href="https://lemire.me/blog/author/lemire/">Daniel Lemire – Daniel Lemire&#x27;s blog</a></li>
<li><a href="https://arxiv.org/pdf/2604.19578">Impact of large language models on peer review opinions from...</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#academic publishing`, `#peer review`, `#AI and knowledge work`

---

<a id="item-tech-news-3"></a>
### [Vinnie Falco: C++ Must Modernize Its Tooling and Ecosystem](https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast) ⭐️ 7.0/10

Vinnie Falco&\#x27;s essay &quot;C++ Needs to Catch Up, and Fast,&quot; submitted to Hacker News on December 1, 2026, argues that C++ must urgently modernize its tooling and library ecosystem to stay competitive with Rust and with AI-assisted development. The essay&\#x27;s case centers on dependency friction so punishing that library authors advertise &quot;header-only, zero dependencies\!&quot; as a selling point, alongside weak package management and library distribution for the language. This is an author&\#x27;s argument rather than a shipped capability or standardization decision; no release, version, or measured result is involved. It nonetheless drew a substantive practitioner debate about dependency management and C++&\#x27;s long-term trajectory.

hackernews · simonask · Dec 1, 08:18 · [Discussion](https://news.ycombinator.com/item?id=50712143)

**「Context」** The essay is by Vinnie Falco, a longtime C++ library author who participates in WG21, the ISO committee that evolves the C++ standard, and maintains Boost.Beast. Its subtitle, &quot;Memory Safety Won&\#x27;t Build the Missing Stack,&quot; signals its position in the debate over C++&\#x27;s future — a debate that has recently been dominated by memory-safety pressure from languages like Rust, rather than by the dependency, packaging, and library-distribution gaps the article addresses.

**「Concrete costs for C++ teams」** For C++ teams, the discussion documents the friction in practitioner terms: one finance developer reports that a transitive Abseil dependency performing its own C++ version detection segfaults over an std::string\_view incompatibility, turning a 20-minute task into several hours of CMake work, and that linking a binary-only vendor library adds roughly two more days. These are individual accounts rather than benchmarks, but they suggest a concrete action for teams with deep dependency chains: budget integration time and weigh package managers such as vcpkg, which commenters describe as still needing more improvement and adoption. The essay itself ships no code or API change, but its author — Vinnie Falco, author of Boost.Beast and president of The C++ Alliance — makes the modernization call an internal critique from within the ecosystem&\#x27;s own leadership rather than an outside one.

**「Hacker News Discussion」** Practitioner reports corroborated the friction: teh described five years in finance where a transitive Abseil dependency segfaults over C++ version detection, turning 20-minute jobs into days of CMake work, and filipdobro said vcpkg &quot;seemed like a good fix&quot; but needs far more improvement and adoption. The sharpest disagreements were over the remedy and the prognosis: nly argued that APIs and behaviors rather than libraries should be standardized, noting C shares the same problems and calling C++&\#x27;s universal async I/O effort &quot;noble&quot; even if it has &quot;gone off the rails&quot; with the Sender-Receiver model, while zarzavat&\#x27;s opinion that AI-assisted development makes C++&\#x27;s &quot;eventual irrelevance a certainty&quot; is contested speculation rather than an established fact.

<details><summary>References</summary>
<ul>
<li><a href="https://www.vinniefalco.com/p/c-needs-to-catch-up-and-fast">C++ Needs to Catch Up, and Fast - by Vinnie - vinniefalco.com</a></li>
<li><a href="http://vinniefalco.github.io/">Vinnie Falco&#x27;s Home Page</a></li>
<li><a href="https://zeli.app/story/50712143">The C++ Alliance president built his new · Hacker News | Zeli</a></li>

</ul>
</details>

**Tags**: `#C++`, `#programming languages`, `#dependency management`, `#software ecosystem`, `#community discussion`

---

<a id="item-tech-news-4"></a>
### [Cloudflare Cryptographers Say ML-KEM and ML-DSA Remain Safe](https://blog.cloudflare.com/pq-is-still-safe/) ⭐️ 7.0/10

Cloudflare cryptographers argue in a blog post surfaced December 1, 2026, that recent cryptanalytic results — including Anthropic&\#x27;s — do not indicate a practical break of ML-KEM or ML-DSA, the NIST-standardized post-quantum algorithms, with the post reportedly stating that these results &quot;don&\#x27;t indicate a fundamental flaw&quot; in either scheme. Per the accompanying discussion, the authors include Bas Westerbaan and JP Aumasson, both established academic cryptographers, making the piece an expert assessment that migration to the current post-quantum standards remains sound. This is Cloudflare&\#x27;s analysis rather than an independently verified result, and the full blog text was not available here, so the specific cryptanalytic techniques at issue and their effect on concrete security levels cannot be confirmed from the supplied material.

hackernews · soheilpro · Dec 1, 01:34 · [Discussion](https://news.ycombinator.com/item?id=50709585)

**「Background」** ML-KEM and ML-DSA are the NIST-standardized post-quantum algorithms, and their security rests on lattice problems that mathematicians and cryptographers have studied for decades: an efficient solver for Module-LWE or Module-SIS would undermine ML-DSA, while ML-KEM depends only on Module-LWE. On November 30, Anthropic published several mathematical papers describing new strategies—including quantum-based solver approaches—for these underlying lattice problems, which prompted concern about whether the newly adopted standards remain safe to migrate to.

**「Impact」** For teams already deploying post-quantum cryptography, Cloudflare&\#x27;s assessment means migration plans built on ML-KEM \(standardized as FIPS 203 in 2024\) and ML-DSA need not be halted or re-architected on the basis of the recent cryptanalytic results, and no parameter change or compatibility break is currently warranted. This matters because ML-KEM has already reached wide deployment—one 2026 overview reports roughly 70% adoption in TLS 1.3 key exchanges—so a rollback would be costly, while cryptographer Matthew Green warns that AI-driven cryptanalysis is arriving precisely during this migration window, arguing teams should not treat the current security margin as permanent.

**「Community discussion」** Hacker News commenters largely challenged the reassurance rather than accepting it: roywiggins argued that the existence of a quasipolynomial solver at all could itself count as a fundamental flaw even if never practical, and ameliaquining said the post dodges whether ML-KEM is still the right migration target if future techniques build on these results and improve the constant factors. As context for weighing the claims, tptacek noted that authors Bas Westerbaan and JP Aumasson are well-known academic cryptographers, while arisAlexis pointed to the post&\#x27;s &quot;for now&quot; hedging as a warning sign — the latter two being opinions rather than established facts.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/pq-is-still-safe/">Post-quantum cryptography is still safe | Cloudflare Blog</a></li>
<li><a href="https://note.f5.pm/go-458284.html">Post-quantum cryptography is still safe</a></li>
<li><a href="https://gazewire.com/technology-innovation/cybersecurity/lattice-based-cryptography-remains-secure-despite-new-theoretical-research">Lattice-Based Cryptography Remains Secure Despite New ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/ML-KEM">ML - KEM - Wikipedia</a></li>
<li><a href="https://shattered.io/ml-kem-vs-x25519-tls-1-3-2026/">ML - KEM vs X25519 TLS 1.3: 70% Adoption, +1.5ms [2026]</a></li>
<li><a href="https://provenbrief.com/story/top-cryptographer-warns-ai-s-cryptanalysis-skills-are-arriving-at-the-worst-poss">AI Cryptanalysis Hits Post - Quantum Migration at Worst Time</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cryptography`, `#ML-KEM`, `#security`, `#quantum computing`

---

<a id="item-tech-news-5"></a>
### [NVIDIA to Require Non-U.S. Neoclouds to Verify GPU Location via Fleet Intelligence](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs) ⭐️ 7.0/10

NVIDIA has announced expanded national security and export controls compliance programs, under which non-U.S. neocloud providers will be required to use its Fleet Intelligence tool to verify GPU identity and location in support of audits by the U.S. Commerce Department&\#x27;s Bureau of Industry and Security \(BIS\). The company states that Fleet Intelligence already covers more than 100,000 data center GPUs and that it will continue conducting post-shipment on-site checks at customer facilities. NVIDIA also says it is implementing the Commerce Department&\#x27;s new remote access requirements globally, and has created Chief Compliance Officer and VP of Global Intelligence and National Security roles, with the Chief Security Officer now reporting directly to the CEO. All figures and coverage claims come from NVIDIA&\#x27;s own announcement and have not been independently verified.

telegram · zaihuapd · Dec 1, 01:30

**「Background」** Neoclouds are specialist firms that rent out AI computing power rather than selling general-purpose cloud services, and they have become a major channel for deploying NVIDIA&\#x27;s data-center GPUs outside the U.S. Advanced AI chips fall under U.S. export controls that restrict where they may be sold and used, and NVIDIA framed the expansion as a way to curb smuggling and diversion of its chips; the announcement came amid congressional scrutiny of the company, with CEO Jensen Huang heading to Washington for questioning, according to press coverage of the move.

**「Impact」** Non-US neocloud providers that rent out NVIDIA data center GPUs now face verification as an operating condition: they must prove each GPU&\#x27;s identity and physical location through Fleet Intelligence and accept post-delivery on-site checks tied to Commerce Department audits, or risk their supply relationship. External coverage of the announcement adds that the remote-access rule NVIDIA is implementing extends licensing restrictions to overseas data centers serving companies in Macau or Country Group D:5, so providers with customers in those destinations face the tightest constraints and should review their customer base and audit readiness accordingly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>
<li><a href="https://www.freemalaysiatoday.com/category/business/2026/11/30/nvidia-tightens-export-controls-ahead-of-huang-s-congress-grilling">Nvidia tightens export controls ahead of Huang’s Congress grilling</a></li>
<li><a href="https://www.unite.ai/nvidia-expands-gpu-location-checks-and-export-control-oversight/">NVIDIA Expands GPU Location Checks and Export-Control ...</a></li>
<li><a href="https://www.techpowerup.com/355350/nvidia-makes-gpu-location-checks-mandatory-for-non-us-ai-cloud-providers?type=News">NVIDIA Makes GPU Location Checks Mandatory for Non-US AI ...</a></li>

</ul>
</details>

**Tags**: `#export controls`, `#NVIDIA`, `#AI chips`, `#data center GPUs`, `#tech policy`

---

<a id="item-tech-news-6"></a>
### [OpenAI Proposes Adjustable Capability Caps for Superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 7.0/10

On November 30, OpenAI proposed that AI developers jointly set safety standards limiting how far superintelligence may exceed human intelligence, with caps that can be adjusted upward as safety techniques mature and human capabilities improve. Under the proposal, developers would have to demonstrate sufficient safety measures before crossing each capability threshold. OpenAI suggests combining model perplexity with other evaluations to define those thresholds, and argues that because stronger models are harder to monitor, the condition for crossing the first threshold should focus on whether a model can be effectively monitored. This is a policy position, not a shipped capability or agreed standard; the source describes no commitments from other developers and no enforcement mechanism.

telegram · zaihuapd · Dec 1, 02:54

**「Background」** Superintelligence denotes AI that would exceed human performance across virtually all domains, and the prospect of crossing that line is what the proposed limits are meant to govern. Frontier developers already test models for dangerous capabilities before deployment — OpenAI itself does so for frontier models under its Preparedness Framework — so the essay extends familiar release-time checks into adjustable ceilings on development itself. The post, titled &\#x27;People must remain in control of the future&\#x27; and co-signed by Sam Altman, Greg Brockman, and OpenAI, frames human empowerment as both the reason to keep building AI and the reason to cap superintelligence, and states the company would rather skip superintelligence than build systems that remove human control.

**「Impact」** If frontier laboratories adopt the proposal, capability limits would function as a shared development gate: developers would need to demonstrate sufficient safety measures and effective monitoring before releasing models that cross each jointly defined threshold, with model perplexity serving as OpenAI&\#x27;s leading candidate metric for marking those thresholds. OpenAI says it has already paused its most capable models for safety work at a real competitive cost, illustrating the release-schedule tradeoff such ceilings would impose on labs that sign on. The proposal is currently a voluntary call for joint industry standards rather than a binding rule, so no developer is obligated to follow it yet.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future - OpenAI</a></li>
<li><a href="https://explainx.ai/blog/openai-superintelligence-capability-limits-human-control-november-2026">OpenAI: Human Control Over Superintelligence (Nov 30 ...</a></li>
<li><a href="https://aicoder.com/news/news-20261130-openai-people-must-remain-in-control-superintelligence-evolving-limits-capability-thresholds-perplexity-september-training-pause-altman-brockman">OpenAI Publishes &quot;People Must Remain in Control of the Future ...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/openai-superintelligence-human-control-guardrails">OpenAI says it would stop pursuing superintelligence if ...</a></li>
<li><a href="https://www.unite.ai/openai-proposes-shared-limits-on-superintelligence-development/">OpenAI Proposes Shared Limits on Superintelligence ...</a></li>

</ul>
</details>

**Tags**: `#ai-safety`, `#superintelligence`, `#openai`, `#ai-governance`, `#policy`

---

<a id="item-tech-news-7"></a>
### [MediaTek, Marvell and Broadcom Pursue Custom HBM Base-Die Memory Design](https://www.digitimes.com/news/a20261201PD203/mediatek-marvell-broadcom-asic-design.html) ⭐️ 7.0/10

According to unnamed IC design industry sources cited by DIGITIMES, MediaTek, Marvell, and Broadcom are quietly accumulating memory technology as customers have begun requesting an &quot;ASIC memory architecture,&quot; with each firm pursuing custom HBM base-die design — the control chip at the bottom of an HBM memory stack — for their custom-chip business. The report frames this as an attempt to take memory design control away from Samsung and SK Hynix, the dominant HBM suppliers. This is an industry claim rather than a shipped capability: the source is a paywalled teaser that gives no technical detail on the base-die approaches, no customer names, and no timeline, so the scale and timing of the effort remain unverified.

telegram · zaihuapd · Dec 1, 03:37

**「Background」** High-bandwidth memory \(HBM\) is the stacked DRAM that feeds AI accelerators, and each stack sits on a base die — the control chip at the bottom of the stack — whose design has rested with memory makers such as Samsung, SK hynix, and Micron. Marvell announced a custom HBM compute architecture in December 2024, developed jointly with Micron, Samsung, and SK hynix and positioned at the time as collaboration, claiming its serialized die-to-die interfaces between XPU compute dies and HBM base dies could cut interface power consumption by up to 70% versus standard HBM. A November 2026 Marvell blog post adds that placing a custom base die under each DRAM stack can free up to 25% of XPU die area for compute.

**「Impact」** For hyperscalers and other buyers of custom AI accelerators — Broadcom already co-designed Google&\#x27;s TPU and is the design partner behind Meta&\#x27;s MTIA line — a workable custom HBM base die would let them co-design the memory stack&\#x27;s control logic with their compute silicon instead of accepting whatever standard HBM Samsung and SK Hynix ship. The manufacturing route already exists outside the memory makers: TSMC is set to build HBM4 base dies on its 12FFC+ and 5nm nodes, enabling 12-Hi and 16-Hi stacks of 48 GB and 64 GB. The DIGITIMES claim itself rests on unnamed IC industry sources, and SK Hynix is reportedly already moving toward custom HBM with client-specific base dies, so control over memory design may shift through collaboration rather than being taken outright from the memory makers.

<details><summary>References</summary>
<ul>
<li><a href="https://www.marvell.com/company/newsroom/marvell-announces-breakthrough-custom-hbm-compute-architecture.html">Marvell Announces Breakthrough Custom HBM Compute ...</a></li>
<li><a href="https://www.marvell.com/blogs/custom-hbm-system-base-die-power-thermals-ai-accelerators.html">Custom HBM as a System: Co-designing the Base Die, Die-to-Die ...</a></li>
<li><a href="https://www.trendforce.com/news/2024/12/12/news-marvell-develops-custom-hbm-with-micron-samsung-and-sk-hynix/">[News] Marvell Develops Custom HBM with Micron, Samsung, and ...</a></li>
<li><a href="https://www.tomshardware.com/pc-components/gpus/tsmc-to-build-base-dies-for-hbm4-memory-on-its-12nm-and-5nm-nodes">TSMC to build base dies for HBM 4 memory on its... | Tom&#x27;s Hardware</a></li>
<li><a href="https://spoonai.me/posts/2026-07-29-samsung-broadcom-200b-strategic-partnership-jul2026-en">Samsung Just Tied $200B to Broadcom — And It&#x27;s Not Only HBM ...</a></li>

</ul>
</details>

**Tags**: `#semiconductors`, `#HBM`, `#custom ASIC`, `#AI hardware`, `#memory supply chain`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Using AI Well Requires Persistent Disagreement](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 1, 00:00

**「Background」** LLMs project an authoritative air and can flood a user with plausible, smart-looking suggestions faster than any person can evaluate them. In this essay, Sean Goedecke argues the resulting failure mode — surrendering your judgment to the model — is a problem of will, not intelligence.

**「Solution」** His central claim is that effective use requires constant disagreement, sustained by what he calls ego: unreasonable confidence in your own judgment even when facing something more knowledgeable. Concretely, he rejects thousand-line diffs the model calls &\#x27;essential&\#x27; until something simpler comes back, cherry-picks numbered suggestions while dismissing the rest, and avoids the iterative &\#x27;improve this diff&\#x27; loop that he says degrades into unmergeable code full of fallbacks and re-checking. Yet he still delegates aggressively, since LLMs are a force multiplier only when given agency — the core skill is saying &\#x27;go figure out what I need&\#x27; and never quite saying &\#x27;good, go do all that.&\#x27; He runs every blog draft through LLMs, which catch typos, math errors, and once persuaded him to scrap a whole argument, but he ignores roughly 90% of their writing suggestions because models persistently push to restructure posts around footnote ideas. His rule of thumb — never accept more than half of an agent&\#x27;s suggestions, since more signals &\#x27;slipping will&\#x27; — rests on accountability: the human, not the model, has skin in the game; all evidence is personal anecdote, and the threshold is arbitrary rather than derived.

**「Takeaway」** The article&\#x27;s thesis is that will, not intelligence, determines whether AI serves you — like Aragorn resisting the palantir — so the practitioner&\#x27;s skill is bold delegation paired with the ego to keep rejecting most of what comes back.

**Tags**: `#human-ai-interaction`, `#llm-assisted-coding`, `#trust-and-verification`, `#opinion-essay`, `#developer-workflow`

---

## Financial News

<a id="item-finance-news-1"></a>
### [UK compute lessor Nscale signs estimated $3bn in AI compute leases with Tencent and ByteDance](https://www.ft.com/content/29cbb76b-4482-4515-913b-3f0fb090f20f) ⭐️ 7.0/10

UK compute rental firm Nscale has signed undisclosed AI compute leases with Tencent and ByteDance that the Financial Times estimates are worth about $3 billion, covering at least 30MW of capacity, including 6,000 Nvidia GB300 GPUs for Tencent&\#x27;s Indonesia site due in early 2027. The deals now fall under new US export-control rules effective November 19 that require a license to rent chip compute to Chinese customers, putting them under review.

telegram · zaihuapd · Dec 1, 09:18

**「Background」** Nscale, founded in 2024 and valued at $14.6 billion after a March 2026 funding round, is a UK-based startup that builds data centers and rents out their AI computing power. The new US rule, effective Nov 19, 2026, requires Commerce Department licenses for supplying advanced AI chips or compute to data centers anywhere in the world if Chinese companies could access them, aiming to stop Chinese firms from obtaining US-controlled compute remotely.

**「Why it matters」** Nscale&\#x27;s estimated $3 billion in lease revenue and Tencent&\#x27;s and ByteDance&\#x27;s access to advanced Nvidia chips now hinge on pending US license decisions, which for the first time subject legal offshore compute rentals—long used by Chinese AI firms to train models abroad—to export controls, putting similar cloud-leasing deals under the same scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/03/09/nscale-ai-data-center-nvidia-raise.html">AI data center startup Nscale as it hits $14.6 billion valuation</a></li>
<li><a href="https://techcrunch.com/2026/11/16/us-tightens-ai-chip-export-controls-to-deter-chinese-companies-from-accessing-compute-remotely/">US tightens AI chip export controls to deter Chinese ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-19/nscale-s-bytedance-deal-faces-scrutiny-under-us-chip-curbs">Nscale’s ByteDance Agreement Faces US Scrutiny Over AI Chip ...</a></li>
<li><a href="https://www.cnbc.com/2026/08/19/china-ai-nvidia-chips-us-export-controls.html">China AI firms tap Nvidia power overseas as U.S ... - CNBC</a></li>
<li><a href="https://www.techtimes.com/articles/323532/20260807/bis-targets-legal-cloud-compute-china-ai-firms-bypass-export-controls.htm">BIS Targets Legal Cloud Compute as China AI Firms Bypass ...</a></li>

</ul>
</details>

**Tags**: `#AI compute leasing`, `#US export controls`, `#Nvidia GPUs`, `#Tencent`, `#ByteDance`

---

<a id="item-finance-news-2"></a>
### [China Extends Visa-Free Entry for 49 Countries Through End of 2028](https://cs.mfa.gov.cn/zyxx/202612/t20261201_12070696.html) ⭐️ 7.0/10

China&\#x27;s Foreign Ministry announced on December 1 that its unilateral visa-free entry policy for 49 countries, including France, Germany, Japan, South Korea, Russia, Canada, and the UK, will be extended until 24:00 on December 31, 2028. A ministry spokesperson said the move aims to further open up the country and make travel between China and abroad easier.

telegram · zaihuapd · Dec 1, 11:10

**「Background」** China&\#x27;s unilateral visa-free scheme lets citizens of listed countries enter without a visa, without Beijing requiring the same in return; by November 2024 it covered 38 countries and allowed stays of up to 30 days. A notice in November 2025 had already extended the policy to December 31, 2026, the deadline that the new announcement now pushes back to the end of 2028.

**「Impact」** Travelers from the 49 listed countries, including France, Germany, Japan, and South Korea, can continue entering China without a visa for short stays through December 31, 2028, giving continuity to inbound tourism, aviation, hotels, and business travel—sectors already growing, with visa-free entries recently making up 77.5% of China&\#x27;s foreign arrivals.

<details><summary>References</summary>
<ul>
<li><a href="https://english.www.gov.cn/english.www.gov.cn/news/202412/01/content_WS674c5d23c6d0868f4e8ed938.html">Highlights, results of China&#x27;s visa policy changes</a></li>
<li><a href="https://bs.china-embassy.gov.cn/eng//lsyw/qz/202511/t20251107_11748694.htm">Notice on the Extension of the Unilateral Visa-Free Policy</a></li>
<li><a href="https://www.globaltimes.cn/page/202607/1365792.shtml">China &#x27;s railways handle 12.3 million foreign ... - Global Times</a></li>
<li><a href="https://global.chinadaily.com.cn/a/202611/06/WS6aece0f2e4b03ebf8519a9ff.html">&#x27;Chinamaxxing&#x27; spurs tourism boom - Chinadaily.com.cn</a></li>

</ul>
</details>

**Tags**: `#China visa policy`, `#inbound tourism`, `#travel industry`, `#foreign policy`, `#China opening-up`

---