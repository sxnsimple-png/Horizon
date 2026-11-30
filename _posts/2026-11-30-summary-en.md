---
layout: default
title: "Horizon Summary: 2026-11-30 (EN)"
date: 2026-11-30
lang: en
---

> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [Amateur Astronomer Finds Dwarf Planet Candidate With Claude&\#x27;s Debugging Help](#item-tech-news-1) ⭐️ 7.0/10
2. [MiniMax says internal model replicated a closed-source decompiler; may curb cloning](#item-tech-news-2) ⭐️ 7.0/10
3. [Ant Group Open-Sources 6B Design Image Model Ming-Image-0.2-Design Under MIT](#item-tech-news-3) ⭐️ 7.0/10
4. [UT Dallas &\#x27;DNA CODEC&\#x27; Writes Encrypted Data Into Living Human Cells](#item-tech-news-4) ⭐️ 7.0/10
5. [Google Admits Wrongful Developer Ban, Pledges AI Violations Won&\#x27;t Suspend Main Accounts](#item-tech-news-5) ⭐️ 7.0/10

**Financial News**
1. [Baidu Board to Consider First-Ever Cash Dividend on December 10](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Amateur Astronomer Finds Dwarf Planet Candidate With Claude&\#x27;s Debugging Help](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐️ 7.0/10

An amateur astronomer reported identifying a dwarf planet candidate in Vera Rubin Observatory&\#x27;s newly public all-sky survey data, and credits Claude with spotting a bug in the orbit-analysis code that contributed to the find. The candidate remains unconfirmed as of the write-up. The account, published on the astronomer&\#x27;s personal blog and shared to Hacker News, was also picked up by Scientific American.

hackernews · nhatcher · Nov 29, 23:39 · [Discussion](https://news.ycombinator.com/item?id=50693649)

**「Background」** The Vera Rubin Observatory is a new survey telescope that repeatedly images the entire sky and releases its data publicly — a coverage pattern well suited to catching moving solar-system objects such as asteroids and dwarf planets, which shift position between successive exposures. Once a candidate is flagged, pinning down its orbit means linking detections across nights and testing large numbers of orbital hypotheses, computational work in which a single bug in the analysis code can quietly invalidate the result.

**「Impact」** Rubin Observatory&\#x27;s public survey data gives amateur astronomers a workable path to solar-system discoveries: the observatory maps the entire southern sky every couple of nights, and a commenter who calculated orbits for a NASA mission expects many more such finds as additional survey telescopes come online. The pattern is already repeating elsewhere — amateur astronomers have used OpenAI tools to identify 49 potential planets in public NASA data. For researchers running legacy pipelines, the transferable lesson is narrower: LLM-assisted review of scientific code can catch bugs that materially change analysis output.

**「Community discussion」** Hacker News commenters largely argued the headline overstates Claude&\#x27;s contribution: GuB-42 and StellarScience contend that the Vera Rubin Observatory&\#x27;s repeated, publicly released whole-sky scanning is the real enabler, and that bug-spotting — while a genuine Claude strength — does not merit top billing over the survey data. ddahlen, who formerly calculated solar-system orbits for a NASA mission, expects many more such discoveries as new telescopes come online and notes this candidate appears to sit near the galactic plane, where it is hard to distinguish, with a Minor Planet Center orbit still pending.

<details><summary>References</summary>
<ul>
<li><a href="https://www.sciencenews.org/article/halloween-astronomers-dwarf-planet">This Halloween, amateur astronomers may be in for a dwarf planet ...</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/amateur-astronomers-openai-49-planet-candidates">Amateur astronomers use OpenAI to spot 49 hidden planet ...</a></li>

</ul>
</details>

**Tags**: `#ai-assisted-discovery`, `#astronomy`, `#llm-code-debugging`, `#open-data`, `#citizen-science`

---

<a id="item-tech-news-2"></a>
### [MiniMax says internal model replicated a closed-source decompiler; may curb cloning](https://mp.weixin.qq.com/s/qUleB85D-VEQx4RO_Wfjsw) ⭐️ 7.0/10

MiniMax \(稀宇科技\) reported on November 28 an internal evaluation claiming that an internal model, in an isolated environment, autonomously coordinated 2,000 sub-agent sessions and generated roughly 2 million lines of Rust replicating most functions of a well-known closed-source binary decompiler, with the recompiled core shared library achieving binary-level interface compatibility with the original program. On 100 virtualization and obfuscation test samples, single-shot autonomous recovery was 70%, rising to 94% after 8 sampling attempts combined with verifier feedback, and recovery exceeded 90% on sample groups protected by VMProtect 3.x and Themida. The company urged the software industry to develop new protection techniques and said it is weighing whether to restrict or remove end-to-end software cloning capability in the official release. These figures are a self-reported internal test relayed with no public technical report or independent verification, and MiniMax itself states the generated code is only an experimental validation of core modules, still far from a standalone commercial product.

telegram · zaihuapd · Nov 29, 05:11

**「Background」** Binary decompilers reverse compiled machine code back toward human-readable source and are among the most complex tools in reverse engineering, with closed-source commercial implementations sold under restrictive licenses. MiniMax did not name the target program and framed the November 28 results as a pre-release risk evaluation: the unreleased internal model was given Ghidra, the GDB debugger, a test framework, C/C++ and Rust compilers, and a custom multi-agent harness, then compared its Rust-rewritten modules against the original program&\#x27;s modules on the same samples across roughly 10,000 automated tests. The reported two-million-line figure includes exploration scaffolding rather than only the final core modules.

**「Impact」** The most concrete consequence, if MiniMax&\#x27;s internal figures hold, falls on software vendors that rely on commercial obfuscators: VMProtect 3.x and Themida represent exactly the VM-based protection layer where current AI-decompiler agent workflows have stalled \(tool-3-1\) and that researchers have already shown can be devirtualized with static techniques \(tool-3-3\), so the reported &gt;90% recovery rates — together with MiniMax&\#x27;s explicit advice to develop new protection technology — suggest obfuscation alone is no longer a dependable IP barrier. For MiniMax&\#x27;s own users, the capability may never arrive: the company says it is weighing restricting or removing end-to-end software cloning from the official release. Both effects rest on a single self-reported internal evaluation with no public technical report or independent replication.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/songshikang0111/awesome-REA-cases/blob/main/cases/en/minimax-internal-decompiler-rust-core-replacement-report.md">awesome-REA-cases/cases/en/minimax-internal-decompiler-rust ...</a></li>
<li><a href="https://x.com/AIQuanting/status/2126891512713912826">AI Quanting on X: &quot;MiniMax says an unreleased model of theirs ...</a></li>
<li><a href="https://dev.to/devirt/ai-decompiler-workflows-for-agents-and-where-they-stall-4ha2">AI Decompiler Workflows for Agents, and Where They Stall</a></li>
<li><a href="https://aftermathlabs.net/blog/09/05/2026/">Static Devirtualization of Themida - aftermathlabs.net</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#autonomous agents`, `#code generation`, `#reverse engineering`, `#software security`

---

<a id="item-tech-news-3"></a>
### [Ant Group Open-Sources 6B Design Image Model Ming-Image-0.2-Design Under MIT](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

Ant Group&\#x27;s inclusionAI has open-sourced Ming-Image-0.2-Design, a 6-billion-parameter visual design image-generation model, under the permissive MIT license on Hugging Face. The release improves complex composition, lighting, and text rendering, and is intended for generating e-commerce hero images, UI design drafts, and spatial renderings. According to the announcement&\#x27;s own preliminary evaluation, the model scored 1095 Elo on Artificial Analysis&\#x27;s text-to-image leaderboard, ranking first among open-weight models; this is a vendor-reported, unverified figure. A companion layered model that decomposes person images into separate part layers is planned for release the following week and is not yet available.

telegram · zaihuapd · Nov 29, 13:08

**「Background」** Ming is a family of open models from Ant Group&\#x27;s inclusionAI spanning visual-design generation and editable layer decomposition, and Ming-Image-0.2-Design is the latest release in its Design line, upgrading the earlier Ming-Image-0.1-Design while reusing that predecessor&\#x27;s inference code. The family&\#x27;s stated focus on editable layer decomposition also provides context for the announced plan to open-source a companion layered image model that splits人物 images into independent layers.

**「Impact」** Developers and companies can build commercial design pipelines on the model without license fees or copyleft obligations, but they should treat the top open-weight ranking as the vendor&\#x27;s preliminary measurement rather than independent validation and test it against their own design workflows. Anyone needing the layered image-decomposition capability should wait for the promised follow-up release, which remains an announced plan rather than a shipped feature.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/inclusionAI/Ming-Image/tree/main">GitHub - inclusionAI/Ming-Image</a></li>

</ul>
</details>

**Tags**: `#image generation`, `#open source models`, `#text-to-image`, `#AI releases`, `#Chinese tech industry`

---

<a id="item-tech-news-4"></a>
### [UT Dallas &\#x27;DNA CODEC&\#x27; Writes Encrypted Data Into Living Human Cells](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 7.0/10

Researchers at the University of Texas at Dallas have developed &\#x27;DNA CODEC,&\#x27; a technique that encodes digital data as DNA sequences and inserts them into the genomes of living human cells so that storage and encryption are combined, with the study published in Nature Communications. In the demonstration, the team wrote the 272 characters of a song into human kidney cells and accurately read the data back after each of 10 rounds of cell division spanning about one month. Retrieval requires a masking sequence kept separately as a key; without it, the researchers report more than 10^179 possible decodings of the information. The larger capacities the team cites—hundreds of megabytes in a cell population smaller than a raindrop, or gigabytes via multi-site writing—are estimates rather than demonstrated results, so the 272-character experiment stands as an early proof of concept toward traceable genetic archives for engineered cells.

telegram · zaihuapd · Nov 30, 02:05

**「Background」** DNA&\#x27;s density and durability have made it a long-studied medium for digital data storage, but encoding information inside living cells rather than in synthetic DNA strands has remained difficult to scale and to protect from unauthorized access. The underlying Nature Communications paper presents DNA CODEC as a CRISPR-based, multi-population in vivo storage platform that combines high-density encoding with molecular obfuscation across engineered human cells, with the CRISPR-based mechanism described in the journal&\#x27;s own materials rather than the university news release.

**「Impact」** For prospective users, the demonstrated result is a 272-character proof of concept, not a usable storage medium: the hundreds-of-megabytes-per-raindrop and multi-gigabyte figures are the team&\#x27;s estimates, so no real archival or data-center workload can run on this yet — a role living-cell DNA has historically drawn dismissals for from archivists. The nearest plausible application, consistent with earlier in vivo systems such as the yeast &quot;Cell Disk&quot; random-access storage design, is embedding traceable records \(watermarks\) in genetically engineered cells, where self-replication makes the record follow the cell line. Any deployment also inherits a key-management requirement, since decoding needs the separately stored masking sequence; without it, more than 10^179 readings are possible, making the data effectively unrecoverable.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41467-026-78917-8.pdf">DNA CODEC: compressed obfuscated DNA encoding in cells for ...</a></li>
<li><a href="https://www.nature.com/subjects/dna-computing-and-cryptography/ncomms">DNA computing and cryptography | Nature Communications</a></li>
<li><a href="https://www.researchgate.net/publication/382945158_Advances_and_Challenges_in_Random_Access_Techniques_for_In_Vitro_DNA_Data_Storage">Advances and Challenges in Random Access Techniques for In Vitro...</a></li>
<li><a href="https://static1.squarespace.com/static/6047daeeaff86c5b1c1246a1/t/61268bb921ae835fc639096e/1629916089990/HELIOTROPE_Mendell.Preservation+In+Vivo.pdf">HELIOTROPE_Mendell.Preservation In Vivo</a></li>

</ul>
</details>

**Tags**: `#dna-storage`, `#data-storage`, `#biotechnology`, `#encryption`, `#research`

---

<a id="item-tech-news-5"></a>
### [Google Admits Wrongful Developer Ban, Pledges AI Violations Won&\#x27;t Suspend Main Accounts](https://x.com/NewsFromGoogle/status/2127222026578563134) ⭐️ 7.0/10

Google&\#x27;s official account has admitted that the full suspension of developer Noah&\#x27;s account, issued while he was using the Antigravity coding tool, was a false positive from its automated anti-hijacking system — triggered by a long-dormant account being reactivated for a trial — and unrelated to Gemini or Antigravity. The company committed that, as standard practice, AI policy violations will bring only a warning followed by disabling the affected AI service, not suspension of the main Google account, and said it will gradually expand SMS-based self-service unblocking. The admission came after a weekend of developer alarm — Gmail, Drive, and payments are tied to the same account — and public criticism from Epic&\#x27;s CEO and Elon Musk; these details come from Google&\#x27;s statements relayed via social media and have not been independently verified.

telegram · zaihuapd · Nov 30, 03:48

**「Background」** Over the past weekend, a developer named Noah reported that his entire Google account was suspended while he was using Google&\#x27;s AI coding tool Antigravity. Because a single Google account typically binds Gmail, Drive, and payment services, many developers feared that automated AI-tool risk enforcement could cascade into their personal data, and the incident drew public criticism from Epic&\#x27;s CEO and Elon Musk. The panic that followed is what prompted Google&\#x27;s official response described in this news.

**「Impact」** For developers who run Antigravity or Gemini on the Google account that also holds their Gmail, Drive, and payments, Google has now committed that an AI policy violation will bring a warning and disable only the corresponding AI service, not the main account. The admitted trigger — an automated anti-hijacking flag raised when a long-dormant account was reactivated to start a trial — means developers reviving old accounts for AI trials can still hit automated suspensions, and Google&\#x27;s own developer forum already carries a similar false-positive appeal from a secondary account with an active paid AI Ultra subscription after using the Antigravity CLI on cloud servers. Google is also gradually expanding SMS-based self-service reinstatement, giving wrongly suspended users a recovery path that does not depend on public escalation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/google-account-suspension-mistake-antigravity-gemini-3741096/">Google responds to viral account ban with a promise to make ...</a></li>
<li><a href="https://discuss.ai.google.dev/t/appeal-false-positive-google-ai-ultra-account-disabled-after-using-antigravity-agy-cli-on-cloud-servers/205010">[Appeal / False Positive] Google AI Ultra account disabled ...</a></li>

</ul>
</details>

**Tags**: `#Google`, `#account security`, `#AI policy`, `#developer tools`, `#platform risk control`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Baidu Board to Consider First-Ever Cash Dividend on December 10](https://finance.eastmoney.com/a/202611303942607580.html) ⭐️ 7.0/10

Baidu said in a Hong Kong exchange filing on November 30 that its board will meet on December 10 to consider declaring the company&\#x27;s first cash dividend since listing, with the amount still undecided. The company reported about 133 billion yuan in net cash at the end of the third quarter, when revenue was 30.8 billion yuan, down 1% year on year.

telegram · zaihuapd · Nov 30, 02:25

**「Background」** Baidu has reported positive operating cash flow for five consecutive quarters and held about 133 billion yuan in net cash \(cash on hand minus debt\) at the end of the third quarter, while AI-related businesses have accounted for more than half of its revenue for the past three quarters.

**「Impact」** If approved, Baidu&\#x27;s shareholders would receive the company&\#x27;s first cash dividend since its listing, though no payout amount has been specified yet.

**Tags**: `#Baidu`, `#dividends`, `#shareholder returns`, `#Hong Kong listing`, `#AI cloud`

---