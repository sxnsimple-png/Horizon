---
layout: default
title: "Horizon Summary: 2026-11-26 (EN)"
date: 2026-11-26
lang: en
---

> From 39 items, 9 important content pieces were selected

---

**Technology News**
1. [1Password Discloses Security Incident Involving Compromised Employee Device](#item-tech-news-1) ⭐️ 9.0/10
2. [FCC Reportedly Approves SpaceX&\#x27;s Million-Satellite Starmind Data Center Constellation](#item-tech-news-2) ⭐️ 8.0/10
3. [NVIDIA halts AI server shipments to four Southeast Asian countries](#item-tech-news-3) ⭐️ 8.0/10
4. [NYT tells its photographers not to update Photoshop over AI labels](#item-tech-news-4) ⭐️ 7.0/10
5. [Minipg: PostgreSQL as a Single Executable](#item-tech-news-5) ⭐️ 7.0/10
6. [1Password Confirms Breach: Account Metadata Stolen, Vaults Untouched](#item-tech-news-6) ⭐️ 7.0/10
7. [Huawei to Present HBM Chip Paper Claiming Double Data Pin Density](#item-tech-news-7) ⭐️ 7.0/10
8. [Neuralink Gets FDA Clearance for &\#x27;LINK&\#x27; Pivotal Trial in ALS Patients](#item-tech-news-8) ⭐️ 7.0/10

**Financial News**
1. [China&\#x27;s Double 11 Smartphone Sales Fall 17%, Apple Holds Top Spot](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [1Password Discloses Security Incident Involving Compromised Employee Device](https://1password.com/blog/update-on-nov-2026-security-incident) ⭐️ 9.0/10

1Password disclosed a November 2026 security incident in which an attacker who compromised an employee device pushed malicious code to backend services, copied source code from private repositories, and gained access to the CI/CD system. According to the company&\#x27;s announcement, the stolen source code is not customer data and contains no user secrets. The disclosure does not specify what the malicious code did, whether branch protection was missing or bypassed, or explicitly state whether any customer vault data was downloaded.

hackernews · lxhrstn · Nov 25, 17:18 · [Discussion](https://news.ycombinator.com/item?id=50644817)

**「Background」** 1Password&\#x27;s security design rests on end-to-end encryption: vault contents are encrypted on the client with each user&\#x27;s account password and a unique Secret Key, so a compromise of the company&\#x27;s own infrastructure is not supposed to expose stored secrets. That architecture is why the central distinction in this disclosure is between encrypted vault data — which 1Password says was not affected — and the administrative customer records the attacker&\#x27;s malicious code downloaded \[tool-2-2, tool-2-1\]. The entry point, an employee&\#x27;s corporate GitHub account with reach into source repositories, the CI/CD system, and backend deployment paths, illustrates how a single developer credential can serve as production-level access in modern SaaS infrastructure \[tool-2-1, tool-2-3\].

**「Impact」** Reporting on 1Password&\#x27;s disclosure indicates the attacker accessed some customer names and email addresses, so affected customers face a heightened risk of phishing attempts that reference the incident or their account details. For SaaS engineering teams, the incident demonstrates that a single compromised employee device can be converted into production code-push rights, private source code exfiltration, and CI/CD access, making branch protection, mandatory pre-deploy review, and developer endpoint hardening the concrete controls to audit; the announcement does not make clear whether pushes to protected branches were disabled or were bypassed.

**「Community discussion」** Security practitioner tptacek argued that compromised developer laptops are the dominant SaaS attack vector, since an attacker who can push code that gets deployed effectively owns the service. Other commenters criticized gaps in the disclosure: ctidd noted it never addresses whether push-to-main was disabled or bypassed, fn-mote wanted an explicit statement that encrypted vaults were not downloaded, and vintagedave argued the stolen internal source code will now be mined for exploitable bugs, making the &\#x27;no user secrets&\#x27; reassurance beside the point.

<details><summary>References</summary>
<ul>
<li><a href="https://1password.com/blog/update-on-nov-2026-security-incident">Update on a security incident involving 1Password’s backend ...</a></li>
<li><a href="https://www.ithinkdiff.com/1password-github-security-incident-november-2026/">1Password Security Incident: What Data Was Exposed</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/1password-customer-data-stolen-after-employee-github-account-breach/">1Password customer data stolen after employee GitHub account ...</a></li>
<li><a href="https://9to5mac.com/2026/11/25/1password-confirms-security-incident-heres-what-you-need-to-know/">1Password confirms security incident, here’s what you need to ...</a></li>
<li><a href="https://www.macrumors.com/2026/11/25/1password-security-breach/">1Password Security Breach: What Was Accessed and What Wasn&#x27;t</a></li>
<li><a href="https://cybersecuritynews.com/1password-hacked-2/">1Password Hacked – Attackers Breach Backend Systems and Steal ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#incident-response`, `#supply-chain`, `#ci-cd`, `#saas`

---

<a id="item-tech-news-2"></a>
### [FCC Reportedly Approves SpaceX&\#x27;s Million-Satellite Starmind Data Center Constellation](https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/) ⭐️ 8.0/10

A GeekWire report relayed through Telegram says the U.S. FCC has approved SpaceX to launch up to one million satellites for a &quot;Starmind&quot; in-orbit data processing network, which the FCC reportedly calls the first U.S. authorization of a space-based data center constellation. The satellites would operate at 500–1002 km, with the first satellite required operational no later than 2033 and the full constellation by 2040; the approval reportedly carries conditions including communications backup, periodic progress filings, and a detailed orbital debris mitigation plan, and the FCC overruled objections from Amazon, Viasat, and the American Astronomical Society. The claim rests on a single secondary relay of the GeekWire article, and the &quot;Starmind&quot; program and the million-satellite scale could not be corroborated from the supplied evidence, so the approval should be treated as unverified pending direct confirmation.

telegram · zaihuapd · Nov 26, 04:45

**「Background」** The Starmind satellites represent a new licensing category for the FCC: Chairman Brendan Carr described them as &quot;orbital compute modules&quot; for creating data centers in space, rather than the communications constellations the agency has licensed in the past. The FCC&\#x27;s own documentation and Carr&\#x27;s public statement corroborate the grant, which the agency issued on November 25, confirming an approval that otherwise circulated only as a secondary Telegram relay of a GeekWire report. The FCC says the authorization enables SpaceX to deploy Starmind &quot;at unprecedented scale&quot; in support of what it calls America&\#x27;s &quot;booming Super Intelligence Economy.&quot;

**「Impact」** The ruling leaves astronomers facing the harms they raised in overruled objections: scientists warn that streaks from the million-satellite constellation would severely impair observations, and an analysis of the proposal projects satellites blocking stars, planets, and deep-sky objects for minutes at a time while increasing the likelihood of collisions that could trigger runaway debris production. Amazon and Viasat, whose interference objections were also rejected, will share the 500–1002 km orbital region with up to a million authorized spacecraft.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fcc.gov/document/fcc-authorizes-1-million-satellites-data-centers-space-0">FCC Authorizes 1 Million Satellites for Data Centers in Space</a></li>
<li><a href="https://www.cbsnews.com/news/spacex-fcc-approval-data-centers-space/">FCC approves SpaceX plan for 1 million data center ...</a></li>
<li><a href="https://www.satellitetoday.com/connectivity/2026/11/25/fcc-approves-spacexs-1-million-satellite-orbital-data-center-constellation/">FCC Approves SpaceX’s 1-Million Satellite Orbital Data Center ...</a></li>
<li><a href="https://www.space.com/space-exploration/satellites/spacexs-1-million-orbiting-ai-data-centers-could-ruin-astronomy-scientists-say">SpaceX plan for 1 million orbiting AI data centers could ruin ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/25/spacex-fcc-satellite-approval.html">SpaceX wins FCC approval for 1 million orbital data center ...</a></li>
<li><a href="https://arxiv.org/pdf/2603.28829">data_centers6 - arXiv.org</a></li>

</ul>
</details>

**Tags**: `#space data centers`, `#satellite constellations`, `#FCC regulation`, `#SpaceX`, `#AI infrastructure`

---

<a id="item-tech-news-3"></a>
### [NVIDIA halts AI server shipments to four Southeast Asian countries](https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370) ⭐️ 8.0/10

NVIDIA has instructed manufacturing partners such as Dell and Supermicro to suspend AI server shipments to Malaysia, Singapore, Thailand, and Indonesia, and buyers in those countries have been notified that their orders cannot leave the factory, the Financial Times reported, citing three people familiar with the matter. The halt is linked to new US Commerce Department export rules issued last week that require regional cloud providers to obtain export licenses within 90 days and verify their customers do not include restricted Chinese entities. The four countries have served as transshipment routes through which Chinese AI companies obtain NVIDIA&\#x27;s most advanced processors, which cannot be exported directly to mainland China. Whether the freeze is a temporary measure remains unclear.

telegram · zaihuapd · Nov 26, 07:38

**「US export controls and the cloud workaround」** US export controls already prohibit NVIDIA&\#x27;s most advanced AI processors from being shipped directly to mainland China, and many Chinese companies have sidestepped that restriction by renting computing power from cloud providers in south-east Asia that buy servers containing those chips. The US commerce department&\#x27;s new rules, introduced last week, are designed to close this loophole, which had also helped fuel a regional data center boom driven by Chinese demand for AI compute.

**「Impact」** Buyers in Malaysia, Singapore, Thailand, and Indonesia with NVIDIA-based AI server orders on the books cannot take delivery: Dell and Supermicro have informed customers that their orders will not ship, a halt relayed by Reuters, The National, and TrendForce. Regional cloud providers face a concrete compliance action under the new US Commerce rules: obtain export licenses within 90 days and screen their customer base for restricted Chinese entities, or risk losing access to NVIDIA hardware. Because NVIDIA and its partners have not said whether the suspension is temporary, regional datacenter buildouts and GPU cloud capacity expansion face delivery delays of uncertain duration until licensing conditions are clarified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/nvidia-halts-ai-chip-shipments-four-southwest-asian-countries">&quot;Causing Sheer Chaos&quot;: Nvidia Halts AI Chip Shipments ... | ZeroHedge</a></li>
<li><a href="https://www.ft.com/content/7838a715-07d4-4605-aa60-21f5af2b2370?syn-25a6b1a6=1">Nvidia halts chip shipments to south-east Asia</a></li>
<li><a href="https://www.trendforce.com/news/2026/11/26/news-nvidia-reportedly-suspends-ai-server-shipments-to-four-southeast-asian-countries-as-u-s-targets-chinese-ai-access/">[News] NVIDIA Reportedly Suspends AI Server Shipments to Four ...</a></li>
<li><a href="https://www.thenationalnews.com/future/technology/2026/11/26/nvidia-halts-chip-shipments-to-south-east-asia-amid-us-crackdown/">Nvidia halts chip shipments to South-East Asia amid US ...</a></li>
<li><a href="https://www.reuters.com/world/asia-pacific/nvidia-halts-chip-shipments-southeast-asia-ft-reports-2026-11-26/">Nvidia halts server shipments to four Southeast Asian ...</a></li>

</ul>
</details>

**Tags**: `#nvidia`, `#export-controls`, `#ai-hardware`, `#supply-chain`, `#datacenters`

---

<a id="item-tech-news-4"></a>
### [NYT tells its photographers not to update Photoshop over AI labels](https://www.theverge.com/ai-artificial-intelligence/1041227/the-new-york-times-warns-photographers-not-to-update-photoshop-over-ai-features) ⭐️ 7.0/10

The New York Times has instructed its photographers not to update Adobe Photoshop, The Verge reported on November 25, 2026, out of concern that Adobe&\#x27;s AI features could cause their photojournalistic images to be tagged as AI-generated. The underlying issue is that content-provenance labeling such as C2PA Content Credentials metadata cannot yet reliably distinguish a fully AI-generated image from a real photograph with only minor AI-assisted edits, so even routine retouching risks undermining the credibility of news photography. For now this is an internal usage directive to NYT staff rather than a Photoshop recall or an Adobe policy change.

hackernews · rmason · Nov 25, 21:18 · [Discussion](https://news.ycombinator.com/item?id=50647673)

**「Background」** Photoshop 2027, Adobe&\#x27;s current release, contains functions that &quot;utilize generative AI in ways that may not be apparent to users,&quot; and images edited with them can end up carrying metadata that identifies the photograph as AI-generated. The mechanism is Adobe&\#x27;s Content Credentials provenance data, built on the C2PA content-provenance standard, which records how a file was edited but cannot distinguish an image that was fully generated by AI from a camera photograph that received a minor AI-assisted edit, so a single use of a generative feature flags the entire file. PetaPixel characterizes the Times&\#x27; directive as &quot;another blow to Adobe&\#x27;s reputation with photographers,&quot; reflecting accumulating friction between Adobe and the photography community over its AI features.

**「Community discussion」** A commenter working in the creative-tools space said the industry currently cannot separate images &\#x27;fully generated with AI&\#x27; from photos given only minor AI edits, and that an &\#x27;AI generated&\#x27; tag on Instagram or Facebook is a credibility blow for authoritative brands. Another commenter recounted a first-hand account of a NYT photographer who refused even to clean up a stain on a subject&\#x27;s shirt, presenting photos with only cropping and balancing applied, illustrating the strict editing standards at stake.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dpreview.com/news/new-york-times-adobe-photoshop-2027-restriction-ai/">The New York Times tells photographers not to use the latest ...</a></li>
<li><a href="https://petapixel.com/2026/11/24/new-york-times-prohibits-photographers-from-using-photoshop-2027/">New York Times Prohibits Photographers From Using Photoshop ...</a></li>
<li><a href="https://www.photoworkout.com/nyt-photoshop-2027-ai-label/">The New York Times Bars Photoshop 2027 on ... - PhotoWorkout</a></li>

</ul>
</details>

**Tags**: `#ai-provenance`, `#content-credentials`, `#adobe-photoshop`, `#photojournalism`, `#creative-tools`

---

<a id="item-tech-news-5"></a>
### [Minipg: PostgreSQL as a Single Executable](https://progrium.github.io/minipg/) ⭐️ 7.0/10

Minipg packages PostgreSQL into a single executable that developers can run without Docker or a separately managed server. It embeds h9, a young hypervisor, to boot the Postgres Alpine Docker image directly and exposes the database as a file, positioning it as an alternative to SQLite for local development and self-hosted apps that want full Postgres semantics. Both the tool and its hypervisor are early-stage, so long-term maintenance and reliability remain unproven.

hackernews · rguiscard · Nov 26, 03:00 · [Discussion](https://news.ycombinator.com/item?id=50650892)

**「Background」** PostgreSQL is conventionally obtained as platform-specific packages, installers, or source archives and run as a configured server, with Docker containers being the usual route for local development. The closest prior approach to a single-executable Postgres was PGLite, which compiles the database to WebAssembly; Hacker News commenters contrast that WASM route with Minipg&\#x27;s decision to run the stock Postgres Alpine image without Docker under h9, a young embedded hypervisor.

**「Impact」** Because Minipg runs the actual Postgres Alpine image rather than a Postgres substitute, a project can start with its database as a local file and later move to a dedicated server without reworking its SQL or tooling; commenters describe this as a deliberate scaling path for apps that outgrow file-based storage.

**「Community discussion」** Ciantic sees Minipg as a possible SQLite replacement for small self-hosted apps, but argues unit testing is already well served by podman with the official images, where regular Postgres starts in about 800 milliseconds. Other commenters report that a command starts a shared background server on demand and shuts it down after a minute idle, while cautioning that the underlying hypervisor h9 is still young.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50650892">Minipg : PostgreSQL as a Single Executable | Hacker News</a></li>
<li><a href="https://www.postgresql.org/download/">PostgreSQL : Downloads</a></li>

</ul>
</details>

**Tags**: `#postgresql`, `#databases`, `#developer-tools`, `#self-hosting`, `#hypervisor`

---

<a id="item-tech-news-6"></a>
### [1Password Confirms Breach: Account Metadata Stolen, Vaults Untouched](https://9to5mac.com/2026/11/25/1password-confirms-security-incident-heres-what-you-need-to-know/) ⭐️ 7.0/10

1Password has confirmed a security incident in which attackers compromised an employee&\#x27;s enterprise GitHub account, used it to access source code, and pushed malicious code to backend services, downloading some customers&\#x27; account metadata: names, email addresses, account identifiers, and account creation and last-login timestamps. The company says it began investigating on November 19, that vaults and their contents were not accessed, and that it has since disabled the affected account, rotated or revoked potentially exposed internal credentials, and strengthened verification codes for invitation and recovery emails. 1Password has not disclosed the number of affected users; it states that users do not need to change their accounts but should remain vigilant against phishing.

telegram · zaihuapd · Nov 26, 01:15

**「Background」** 1Password is a widely used commercial password manager, so its security disclosures hinge on the line between account-level data and the vaults that actually hold users&\#x27; stored credentials. The company&\#x27;s incident update enumerates the exposed data as account and user identifiers, account creation and last sign-in times, public keys \(which 1Password describes as public by design\), and Secure Remote Password \(SRP\) protocol parameters \(which it says cannot be used to access an account\). Outside coverage additionally reports that tokens embedded in certain emailed links for invitations, provisioning, and account recovery were among the stolen items, which aligns with the company&\#x27;s stated strengthening of verification codes in those emails.

**「Impact」** The stolen names, email addresses, account identifiers, and login timestamps give attackers the raw material for targeted phishing, and 1Password is warning customers to watch for scams; users should treat unexpected invitation or account-recovery emails with suspicion, especially since the company added stronger verification codes to exactly those flows after the intrusion. No account changes are needed because vault contents were never accessed, though 1Password has not disclosed how many customers were affected.

<details><summary>References</summary>
<ul>
<li><a href="https://1password.com/blog/update-on-nov-2026-security-incident">Update on a security incident involving... | 1 Password</a></li>
<li><a href="https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html">1 Password Hacked, Customer Data and Source Code Stolen in...</a></li>
<li><a href="https://1password.com/blog/update-on-nov-2026-security-incident">Update on a security incident involving 1Password’s backend ...</a></li>
<li><a href="https://appleinsider.com/articles/26/11/25/what-to-watch-for-after-the-new-1password-data-breach">1Password breach exposes customer account data - AppleInsider</a></li>

</ul>
</details>

**Tags**: `#security incident`, `#data breach`, `#1Password`, `#GitHub compromise`, `#phishing`

---

<a id="item-tech-news-7"></a>
### [Huawei to Present HBM Chip Paper Claiming Double Data Pin Density](https://www.bloomberg.com/news/articles/2026-11-26/huawei-teases-next-gen-ai-memory-chip-to-take-on-samsung-hynix) ⭐️ 7.0/10

Huawei plans to present a research paper at a February conference in San Francisco detailing a next-generation high-bandwidth memory \(HBM\) chip whose data pin density is double that of the HBM parts Samsung and SK Hynix currently mass-produce, which in theory could substantially increase memory bandwidth, according to a Bloomberg report. The claim derives from the paper&\#x27;s title, and this is a pre-announcement of unpublished research rather than a shipped or independently measured product; no mass-production timeline is given. The paper comes as Huawei pushes to bring HBM production to China, since the component is currently restricted under US sanctions.

telegram · zaihuapd · Nov 26, 05:30

**「Background」** High-bandwidth memory \(HBM\) is the stacked DRAM mounted alongside AI accelerators to supply the memory bandwidth they need, and mass production today is dominated by Samsung, SK Hynix, and Micron. Huawei&\#x27;s paper is scheduled for presentation at the ISSCC 2027 chip-design conference in San Francisco on February 16 according to the conference schedule, and reports indicate Huawei and fellow Chinese firm ChangXin Memory Technologies \(CXMT\) are presenting advanced-memory research there as they step up competition with the Korean incumbents.

**「Impact」** For Chinese AI accelerator developers, the claim matters because HBM capacity and bandwidth directly shape AI training and inference performance, and US export curbs already block Chinese buyers from sourcing that memory from Samsung and SK Hynix \(tool-3-2, tool-3-3\). The practical consequence is conditional: the doubled data pin density exists only as an unpublished paper scheduled for a February conference, so teams needing HBM today still face the same restricted supply, and the design&\#x27;s scalability to mass production remains untested against the Korean vendors&\#x27; shipping parts.

<details><summary>References</summary>
<ul>
<li><a href="https://letsdatascience.com/news/huawei-previews-custom-hbm-design-with-4096-bit-interface-cde60c86">Huawei Previews Custom HBM Design With 4096-Bit Interface</a></li>
<li><a href="https://www.yicaiglobal.com/news/huawei-cxmt-challenge-south-korean-rivals-in-advanced-memory-chip-research">Huawei, CXMT Challenge South Korean Rivals in Advanced Memory ...</a></li>
<li><a href="https://seekingalpha.com/news/4676781-huawei-eyes-ai-memory-market-dominated-by-samsung-sk-hynix-micron">Huawei eyes AI memory market dominated by Samsung, SK Hynix ...</a></li>
<li><a href="https://www.digitimes.com/news/a20250820PD219.html">Commentary: CXMT targets HBM 3 by 2026 as Trump redefines chip...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-26/huawei-teases-next-gen-ai-memory-chip-to-take-on-samsung-hynix">Huawei Teases Next-Gen AI Memory Chip to Take On... - Bloomberg</a></li>

</ul>
</details>

**Tags**: `#HBM`, `#AI hardware`, `#Huawei`, `#semiconductors`, `#memory bandwidth`

---

<a id="item-tech-news-8"></a>
### [Neuralink Gets FDA Clearance for &\#x27;LINK&\#x27; Pivotal Trial in ALS Patients](https://www.bloomberg.com/news/articles/2026-11-25/neuralink-gets-clearance-for-brain-implant-trial-in-als-patients?srnd=phx-technology) ⭐️ 7.0/10

Neuralink has received FDA clearance to launch &quot;LINK,&quot; a pivotal clinical trial of its implantable brain-computer interface in ALS patients in the US, according to a relayed Bloomberg report. The trial is intended to translate brain signals directly into computer control commands and is described as the first pivotal trial of this kind cleared in the US. The report states that Neuralink&\#x27;s earlier studies have already implanted the device in more than 30 paralyzed patients worldwide, and that data from this pivotal stage will serve as the core evidence for a future medical-device market approval application. Because the item is a secondhand summary of a paywalled Bloomberg article, details such as enrollment size, endpoints, and timelines are not independently verified here.

telegram · zaihuapd · Nov 26, 07:15

**「Background」** A pivotal trial is the late-stage clinical study whose results regulators use as the primary basis for a medical-device marketing application, distinguishing it from the safety and feasibility studies that precede it. Neuralink&\#x27;s LINK implant had until now been tested only in early-stage research — the relayed report says more than 30 paralyzed patients have received the device worldwide, a figure the item itself does not independently verify — and per Neuralink&\#x27;s announcement and third-party coverage, enrollment in the newly cleared study is open, with the device remaining investigational rather than an approved product.

**「Impact」** If the reported clearance is accurate, US ALS patients who meet enrollment criteria could join a pivotal trial of an implant that converts brain signals into computer commands, and the trial&\#x27;s data is intended to serve as the core evidence for a future medical-device marketing application — a step beyond the feasibility-stage studies Neuralink and its peers were still running in the US as of an October 2026 industry overview. Because the item is a secondhand relay of a paywalled Bloomberg article without independent confirmation, prospective participants and clinicians should verify the trial&\#x27;s registration, sites, and eligibility criteria through official channels before acting on it.

<details><summary>References</summary>
<ul>
<li><a href="https://neuralink.com/updates/neuralink-receives-fda-approval-to-launch-link-pivotal-study/">Neuralink Receives FDA Approval to Launch LINK Pivotal Study</a></li>
<li><a href="https://www.engadget.com/2329008/neuralink-receives-fda-approval-for-brain-implant-trial-in-als-patients/">Neuralink receives FDA approval for &#x27;pivotal&#x27; brain implant ...</a></li>
<li><a href="https://casrai.org/news/neuralink-link-pivotal-trial-als-fda-clearance-2026">Neuralink LINK: First US Pivotal BCI Trial in ALS — CASRAI</a></li>
<li><a href="https://www.neurapod.com/bci-companies-compared">BCI Companies 2026: Neuralink vs Synchron, Paradromics, More</a></li>

</ul>
</details>

**Tags**: `#brain-computer interface`, `#neuralink`, `#fda-approval`, `#clinical-trials`, `#neurotech`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China&\#x27;s Double 11 Smartphone Sales Fall 17%, Apple Holds Top Spot](https://counterpointresearch.com/en/insights/china-double-11-smartphone-sales-drop-17-percent-on-weak-demand) ⭐️ 7.0/10

China&\#x27;s smartphone sales during the Double 11 shopping festival \(October 12 to November 13, 2026\) fell 17% year-over-year, as price hikes driven by component costs outweighed brand discounts and trade-in subsidies, according to research firm Counterpoint. Apple kept the No. 1 spot despite an 8% sales decline, while Huawei was the only major vendor to grow, with sales up 29%.

telegram · zaihuapd · Nov 26, 09:38

**「Background」** Double 11, centred on November 11, is China&\#x27;s largest annual online shopping festival, and its mid-year counterpart, the 618 festival, also saw smartphone sales fall 13% year-on-year, according to Counterpoint Research. The price rises behind the slowdown largely reflect memory-chip costs, which have climbed sharply as demand from AI server makers absorbs supply.

**「Impact」** The drop deepens a year-long downturn in the world&\#x27;s largest smartphone market, where shipments already fell in Q2 and Q3 2026 as rising memory and component costs pushed Android vendors to raise prices, squeezing brands like Xiaomi, vivo, OPPO and HONOR — which have been losing share to Huawei and Apple — while consumers hold off replacing their phones.

<details><summary>References</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lnMlBuQUVSR3VkaDZzTENKc1h5Z0FQAQ?hl=en-IN&amp;gl=IN&amp;ceid=IN:en">Google News - China smartphone sales fall 13% during 618 shopping...</a></li>
<li><a href="https://www.linkedin.com/posts/manisinghheer_ai-memory-dram-activity-7427733835850788864-mqh6">Memory Price Surge Hits Routers, AI Demand Drives 600... | LinkedIn</a></li>
<li><a href="https://telecomlead.com/smart-phone/china-smartphone-market-q3-2026-huawei-and-apple-gain-share-as-xiaomi-vivo-oppo-and-honor-decline-128351">China Smartphone Market Q3 2026: Huawei and Apple Gain Share ...</a></li>
<li><a href="https://www.idc.com/resource-center/blog/china-smartphone-market-decline-q2-2026/">China Smartphone Market Decline Hits Q2 2026 - IDC</a></li>
<li><a href="https://omdia.tech.informa.com/pr/2026/july/mainland-china-smartphone-market-shipments-decline-2percent-in-2q26-huawei-and-apple-buck-the-trend">Omdia: Mainland China smartphone market shipments decline 2% ...</a></li>

</ul>
</details>

**Tags**: `#China smartphone market`, `#Double 11 sales`, `#Apple`, `#Huawei`, `#consumer demand`

---