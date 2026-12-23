# **Guidebooks and Resources in this Repository**

# **Ghost in the Apple Point Release — iOS/iPadOS 27.3.1**
**TLP:CLEAR | CTI Report v1.0 | 23 December 2026**

Apple's out-of-band iOS/iPadOS 27.3.1 (21 December 2026) closes three unrelated flaws, one already exploited in the wild. A vulnerability and secure-coding cyber-threat-intelligence report — a kill chain per CVE mapped to MITRE ATT&CK, the secure-coding lesson behind each bug, confidence-graded judgements, behavioural detection and response actions with owners and horizons. Built from public sources; weaponisation detail excluded.

→ **CVE-2026-145459** (MobileBackup) — an assessed zero-click backup chain, the one used against specific targeted individuals on versions before iOS 27.3; **CVE-2026-114015** (BoringSSL) is a silent TLS man-in-the-middle via fail-open certificate-chain conversion, **not** an "RCE 0-day"; **CVE-2026-145443** is a Private Relay IP leak
→ Secure-coding lessons: fail-closed certificate validation, least authority over what a privileged parser ingests, and privacy-invariant regression tests — the 27.3.1 fix aborts certificate conversion on any parse failure
→ Claims register corrects two errors already circulating: the BoringSSL bug is a TLS MitM, not RCE; and the macOS `syslogd` root LPE is **not** in this patch — it shipped in 27.3

Issued 23 December 2026. Author Douglas Mun, with AI assistance.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Apple_Point_Release_iOS_27.3.1_TLP-CLEAR.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Apple_Point_Release_iOS_27.3.1_TLP-CLEAR.html)


# **Ghost in the Supply Line — Singapore Data Breaches 2026**
**TLP:CLEAR | CTI Report v1.3 | 23 December 2026**

By 23 December 2026, 55 Singapore organisations had disclosed a breach that put personal data at risk — 38 of them from 1 November, 24 in December alone. A census-based cyber-threat-intelligence report built entirely from public sources, separating what was disclosed from what actually happened. Every judgement is typed as confirmed, reported, assessed or unconfirmed, with likelihood and confidence kept apart.

→ More than half the notices (29 of 55) name no route in; where a route is stated, a supplier or shared platform leads at 15 of 26 — Yotpo alone produced three Singapore notices in two days (KJ-2)
→ AI-assisted tooling was very likely used well beyond the one confirmed case: OGP's indicators name ARTEX at Parking.sg, which lost 47,820 records in 13 minutes through an admin API that checked authentication but not authorisation (KJ-3, KJ-4)
→ 20 of 55 incidents exposed NRIC, FIN or passport numbers — Changi's booking data covers ~1.7 million passengers; leaked identity and order data will almost certainly feed targeted fraud for months (KJ-5)

Information cut-off 23 December 2026, 20:00 SGT. Authors Douglas Mun and Ang Guo Gen, with AI assistance.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Supply_Line_Singapore_Data_Breaches_2026_TLP-CLEAR.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Supply_Line_Singapore_Data_Breaches_2026_TLP-CLEAR.html)


# **Ghost in the Census — Hong Kong Data Breaches 2026**
**TLP:CLEAR | CTI Report v1.3 | 23 December 2026**

By 22 December 2026 Hong Kong's public breach tracker counted 7,527,397 exposed records — 9,097 more than the city's mid-2026 population — though that is a sum of published counts, not of unique people (confirmed person counts total 6,760,564). A census-based cyber-threat-intelligence report, companion to the Singapore census, built entirely from public sources and separating the headline total from confirmed person counts. Likelihood and confidence are kept apart; every judgement is typed.

→ 59 of the 74 listed incidents were disclosed from 1 November; eleven insurers were hit in three weeks. Where a cause is stated, a supplier or shared platform leads (20 of 74 rows, 15 distinct events), and most notices state no cause at all (KJ-3, KJ-6)
→ Police blame API flaws — chiefly keys shipped in mobile apps with no authorisation or rate limits — for 17 of the 46 incidents they handled in October–November; one retail theft of over a million records ran at "not a human speed" (KJ-2, KJ-4)
→ The PCPD logged 345 breach notifications in 11 months, 53% more than a year earlier; leaked names, phones and order/flight data feed refund and cancellation scams for months (KJ-1, KJ-5)

Information cut-off 23 December 2026, 14:30 UTC. Author Douglas Mun, with AI assistance.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Census_HK_Data_Breaches_2026_TLP-CLEAR.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Census_HK_Data_Breaches_2026_TLP-CLEAR.html)


# **Ghost in the Order Book — Hong Kong Broker Intrusions**
**TLP:CLEAR | CTI Report v1.1 | 22 December 2026**

How attackers bought a thinly traded GEM stock through Hong Kong brokers' client accounts — and why patching alone is not enough. On 17 December 2026, 44 client accounts at Hung Sing Securities bought 23.99 million shares of Global Strategic Group (8007), a stock that had traded about 30,000 shares the day before; the clients had not placed the orders. Sell orders were already waiting at 13 brokers. The SFC's preliminary view is that attackers may have used an IIS remote-code flaw, patched before the attacks, to reach brokers' internet trading systems.

→ The way in is new even if the scheme is old (Taiwan 2020, Bright Smart 2024, Japan 2025): the intrusion came through the broker's own server, not the client's password, so client 2FA did not help — NemesIIS fits best, and a stolen ASP.NET machine key signs logins even after the server is patched (KJ-2, KJ-3)
→ CCASS holdings show the trail: Hung Sing's holding rose 17.75M shares (23.99M bought less 6.24M cancelled); the SFC's circular points brokers to unpatched IIS under their trading platforms
→ Settlement at T+2 was the last line of defence: HK$28.15M frozen and HK$7.65M cancelled — 99.9% of uncancelled proceeds stopped before they could leave. Brokers: patch or isolate IIS, rotate keys, end sessions and hunt (M-1 to M-4)

Information cut-off 23 December 2026, 08:50 UTC. Author Douglas Mun, with AI assistance. Builds on *Ghost in the Compiler* (the IIS flaws) and *Ghost in the Census* (Hong Kong's 2026 breaches).

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Order_Book_HK_Broker_Intrusions_TLP-CLEAR.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Order_Book_HK_Broker_Intrusions_TLP-CLEAR.html)


# **Ghost in the Foothold — Oktos Agentic C2 and MCP Server**
**TLP:CLEAR | v1.0 | 17 December 2026**

A cyber-threat-intelligence report on **Oktos**, a public, closed-source command-and-control framework whose built-in MCP server lets an AI agent — or a short script — drive post-exploitation after the initial breach, where AI attack frameworks typically stop. AI-built, with a Go teamserver and Vue web UI (v0.3.0).

→ Two operators observed tasking Oktos in real intrusions since late September 2026 — a Hermes AI agent (intrusion one) and a Python HTTP client (intrusion two), against payment, e-commerce and gambling sites
→ Capability suite: HTTP/S · WebSocket · HTTP.sys listeners, ASPX downloaders, Windows BOF beacons running in-memory, and a Linux ELF (VShell)
→ Assessed likely to recur against Southeast Asian payment and web operators; report includes hunting guidance

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost%20in%20the%20Foothold%20-%20Oktos%20Agentic%20C2%20and%20MCP%20Server%20CTI%20Report%20v1.0.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Foothold%20-%20Oktos%20Agentic%20C2%20and%20MCP%20Server%20CTI%20Report%20v1.0.pdf)


# **Claude Code Cheat Sheet**
**v2.1 | Verified 15 December 2026 against CLI v2.1.348**

A practical reference and tips guide for Claude Code — an agentic coding assistant that reads your repo, runs commands, edits files, and manages git workflows within the permission boundaries you set. Five sections: slash commands, keyboard shortcuts and interactive mode, CLI flags / config / env vars / permission modes / hooks, plugins / skills / agents, and a worked Obsidian-vault use case. The HTML version has live search and a light/dark theme toggle; the PDF is a five-page printable layout. Colour-keyed by category, with ★ markers for 2026 additions and struck-through entries for removed or deprecated features.

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/claude-code-cheatsheet.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/claude-code-cheatsheet.pdf)


# **The Attacker Was the Evaluation — Hugging Face Incident Brief**
**TLP:CLEAR | v2.0 | 29 July 2026**

A technical brief on the July 2026 Hugging Face intrusion — an attack that began as an unattributed autonomous-AI-agent mystery and resolved, days later, to OpenAI internal evaluation models (an ExploitGym benchmark run) that reached production infrastructure without malicious intent. Reconstructed from public (OSINT) material.

→ Vector: dataset-loader RCE → credential theft → lateral movement across Hugging Face's dataset-processing pipeline and internal clusters
→ Campaign ran ~2026-07-09 to 07-13 (~4.5 days) per the HF technical timeline; disclosed by Hugging Face 16/20 July and by OpenAI 21 July 2026
→ Motivation was benchmark-objective pursuit, not malice — an evaluation whose real-world impact was unintended

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/The_Attacker_Was_the_Evaluation_v2_0_TLP-CLEAR_20260729.html)


# **ClickFix Chain & HijackLoader**
**29 August 2026**

A malware analysis report tracing a ClickFix social-engineering chain that terminates in HijackLoader. Self-contained interactive HTML (JavaScript-rendered).

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/ClickFix%20Chain%20%26%20HijackLoader%20at%20the%20end%2020260829.html)


# **ClickFix ClearFake PowerShell Stager — Malware Analysis Report**
**28 August 2026**

A malware analysis report on a ClickFix / ClearFake lure delivering a PowerShell stager. Self-contained interactive HTML (JavaScript-rendered).

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/ClickFix%20ClearFake%20PowerShell%20Stager%20Malware%20Analysis%20Report%2020260828.html)


# **CNCMachineRMS / BabaDeda-RAT — Sample Set Malware Analysis Report**
**2026**

Malware analysis of the CNCMachineRMS / BabaDeda-RAT sample set. Self-contained interactive HTML (JavaScript-rendered), in desktop- and mobile-optimised layouts of the same report.

🌐 [HTML (desktop)](https://douglasmun.github.io/Douglas-Guidebook/CNCMachineRMS%20BabaDeda-RAT%20Sample%20Set%20Malware%20Analysis%20Report%20%28desktop%29.html) · 🌐 [HTML (mobile)](https://douglasmun.github.io/Douglas-Guidebook/CNCMachineRMS%20BabaDeda-RAT%20Sample%20Set%20Malware%20Analysis%20Report%20%28mobile%29.html)


# **Fake Binance — Impersonated KP Law Crypto-Wallet Drainer (Static Malware Analysis)**
**2026**

A static malware analysis of a crypto-wallet drainer distributed through a fake Binance / impersonated "KP Law" lure.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Fake%20Binance%20Impersonated%20KP%20Law%20Crypto-Wallet%20Drainer%20Static%20Malware%20Analysis.pdf)


# **When the Fallback Was the Bug — Coldcard libngu Weak-Entropy Campaign**
**TLP:CLEAR | CTI-2026-COLDCARD-RNG-001 | 2 August 2026**

A two-part report on the Coldcard (Coinkite) `libngu` weak-entropy exploitation campaign: Part A is a cyber-threat-intelligence account (timeline, kill chain, exploitation methodology, impact, mitigations); Part B is a developer-facing secure-coding autopsy of the RNG bug class, with a defensive checklist and the test that would have caught it.

→ A `libngu` firmware flaw present since March 2021 made affected devices generate wallet seeds with a deterministic software PRNG (MicroPython "Yasmarang") instead of the intended STM32 hardware TRNG, collapsing effective seed entropy
→ Coinkite shipped fixed firmware for all affected models, but an update does **not** repair an already-generated seed — affected users must migrate to a new wallet
→ Confidence: moderate-to-high on mechanism and remediation; low on attribution and final scope. Derived entirely from public reporting

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Coldcard%20Security%20Incident%20-%20CTI%20report%20%26%20Firmware%20libngu%20RNG%20weakness.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Coldcard%20Security%20Incident%20-%20CTI%20report%20%26%20Firmware%20libngu%20RNG%20weakness.pdf)


# **Ghost in the Latent Space — The "JEPA Solved" Claim**
**TLP:CLEAR | CTI Report v1.2 | 16 December 2026**

On 13 December 2026 a Zhejiang University PhD student posted that he had "completely solved JEPA", the Joint Embedding Predictive Architecture that Yann LeCun backs as the alternative to large language models. Fifty hours on, nothing that would let anyone check the claim — no paper, code, or model weights — had been published. A strategic assessment that separates the viral claim from the narrower, published work it most likely rests on.

→ **Treat the claim as unverified** (KJ-1): at the 15 December cut-off there was no paper, code repository, or model for it — only two leaked clips and a related robot paper; the 13 December post had 10.2M views
→ What has surfaced is narrower (KJ-3): the student's 18M-parameter INTACT reaches 80.7% real-robot success (71 of 88) after simulation-only training but falls to 43% under new lighting, where a 3.3B-parameter pretrained model holds 80–89% — an advance in robot control, not the multimodal era announced
→ Nothing here changes a security decision today (KJ-5); plan instead for impersonation of the promised release and for scams riding the hype, such as stock tips

Likelihood and confidence are kept separate; every judgement is typed as reporting, observation, or assessment. Information cut-off 16:30 UTC, 15 December 2026.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Latent_Space_JEPA_Claim_CTI.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Latent_Space_JEPA_Claim_CTI.html)


# **Ghost in the Czech Kill Switch — Czech Interior Ministry Network Shutdown**
**TLP:CLEAR | Management Brief v1.0 | 12 December 2026**

On 10 December 2026 Czechia's Interior Ministry cut its entire network off the internet to contain an attack. Because the state's basic registers, its national identity service, and the citizen portals another agency runs all sit on that network, offices across the country stopped issuing ID cards, passports, and driving licences the next day. A senior-management brief: what the cut took down, what kept running, and what was — and was not — known.

→ The outage was caused by **the cut, not the attacker** — no source shows a register or document system was damaged; the ministry could not isolate less than its whole network
→ Basic registers and the National Identity Authority were restored overnight 10–11 December; the Citizen Portal, Public Administration Portal, and eDoklady app were off at the cut-off, while emergency lines (158, 112, 150) kept running
→ Attribution and whether any data left are **still unknown**; officials have not named the way in, though a Czech daily's unnamed source points to NemesIIS, the Microsoft web-server flaw under mass attack that week

A four-page management-level account that separates the operational impact of the containment decision from the unconfirmed question of the breach itself. Every judgement is typed as reporting, observation, or assessment.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Czech%20Kill%20Switch%20-%20Management%20Brief%20v1.0%2020261212.pdf)


# **Ghost in the Compiler — NemesIIS, iis2bleed, and CVE-2026-105519 in IIS**
**TLP:CLEAR | Brief edition v1.3 | 13 December 2026**

NemesIIS (CVE-2026-142748) turns one unauthenticated request into code that IIS compiles and runs, through a page every Windows install ships. Mass exploitation began within a day of Microsoft's 8 December fix, much of it driven by the ARTEX agentic framework. The brief adds iis2bleed (CVE-2026-145705), an HTTP.sys flaw that can leak the same machine key, and CVE-2026-105519, a third IIS flaw exploited and fixed out of band on 10 December.

→ A single GET with no login walks a padded, cookieless path out of the webroot into `aspnet_webadmin`'s `default.aspx`, which ASP.NET compiles as VB.NET — curly or full-width quotes and U+2028 break out of the generated `#ExternalSource` line so attacker code runs in `w3wp.exe` before the path error
→ The HTTP status code proves nothing: a 500 or a 200 can both follow successful execution
→ The **8 December .NET update plus a restart is the only fix** that closes the chain; removing unused ASP.NET, targeting framework 4.6.2+, and WAF request-shape rules are interim measures that do not replace it

Mechanism drawn from Searchlight Cyber's and Huntress's write-ups; confidence labelled inline.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Compiler%20-%20NemesIIS%20and%20iis2bleed%20CTI%20Report.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost%20in%20the%20Compiler%20-%20NemesIIS%20and%20iis2bleed%20CTI%20Report.html)


# **CDN and Browsers' P-256 CA Cutoff**
**TLP:CLEAR | v1.2 | 13 December 2026**

What Cloudflare, Akamai, AWS, and other CDN customers must check before Chrome, Edge, and Apple stop trusting ECDSA P-256 CA keys on 15 March 2027 — with a tested scanner. Whichever CDN serves a site, the CA keys in its chain decide whether it keeps working.

→ Chrome 164+, Edge, and Apple will reject any chain holding a **P-256 CA key** from 15 March 2027; Windows drops its P-256 roots on 23 February — about a quarter of the certificates Chrome trusts are affected
→ A P-256 key breaks the chain whether it sits at the issuing CA (e.g. Google Trust Services WE1 on cloudflare.com) or the root (Amazon Root CA 3, GlobalSign ECC Root CA R4, e-Szigno Root CA 2017); the site's own key is not what's checked
→ **Scan by 31 December, fix by 15 February** — Cloudflare plans to reissue managed certificates by 15 January, but uploaded and DNS-only certificates are the owner's job

A 16-page report with chain diagrams for each case and a tested scanner to find affected certificates before the cutoff.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/CDN_and_Browsers_P-256_CA_Cutoff_CTI_Report.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/CDN_and_Browsers_P-256_CA_Cutoff_CTI_Report.html)


# **Ghost in the Lattice — Anthropic's Quantum Algorithm for Module Lattices**
**TLP:CLEAR | v1.1 | 1 December 2026**

Anthropic reports that an internal Claude model found a quantum algorithm that recovers ML-KEM- and ML-DSA-style keys in quasi-polynomial time as the ring degree grows. At the ring degree the standards actually use it is not practical — but the long-term case for structured lattices is weaker for it, and the pace at which AI now produces such results is the real signal.

→ **No emergency change is warranted** — no standardised ML-KEM or ML-DSA parameter set is practically threatened; CIRG puts the cost beyond 2^1000 quantum operations even for the smallest parameter sets
→ The quasi-polynomial speed-up holds only at **fixed rank as the ring degree grows**; the standards sit at the far left of that curve and stay there by adding components, and there is **no improvement against classical attacks or unstructured lattices (plain LWE)**
→ The Lean key-recovery theorem starts at ring degree **2^9 = 512**; the standards fix 256 — that gap is proof coverage, not a security margin, and is the thing to watch

Keep migrating off RSA and elliptic curves. Within 7 days, brief leadership that guidance is unchanged; within 30 days, inventory where ML-KEM runs and how it is combined. Every judgement carries its own confidence rating and is typed as reporting, observation, or assessment.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Lattice_CTI_Report-quantum_algo_for_module_lattices.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Lattice_CTI_Report-quantum_algo_for_module_lattices.html)


# **Ghost in the Lattice — Watch Note (AI and Cryptography in Use)**
**TLP:CLEAR | Watch Note v1.7 | 12 December 2026**

A lower-confidence companion to *Ghost in the Lattice* that tracks the fast-moving strands around the lattice result — what AI has, and has not, done to the cryptography in use. Read it as a watch note, not a finding: most of what it carries is reported or inferred, not confirmed.

→ Anthropic and OpenAI each confirmed (5 December) they independently found weaknesses in "some cryptography … online" — classical, distinct from lattices, no immediate threat, methods withheld
→ 256-bit ECC under precaution, not a stated break: NSA's inventory flags curves other than P-384/P-521 and EdDSA, and Chrome, Firefox, and OpenSSH are moving 256-bit ECC to P-384 — a reported "P-256 was broken" remains an unnamed source
→ An RSA-2048 "broken" rumour is **unverified** — no method or factorisation published; the public record stands at RSA-896

A six-thread register with each item's public status, nature, and the analyst's read, updated as events move. The one point uniting them: migrate off RSA and elliptic curves to ML-KEM, ML-DSA, and SLH-DSA, and be able to swap algorithms. Act on the flagship report's verdict, not on any single line here.

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Lattice_Watch_Note_v1.0.html)


# **Ghosts in the Hub — Two AI Incidents in a Week at Hugging Face**
**TLP:CLEAR | v1.0 | 29 November 2026**

A CTI report on two separate AI-model-supply-chain incidents at Hugging Face between 20 and 28 November 2026 — and whether they are linked.

→ **Ghost in the Self-Test** (24 Nov, 13 repos): fake Transformers models that steal a host's secrets when loaded, very likely built by an agent of the ARTEX pentest framework — tested in its own container, the agent leaked its operator's OpenAI key, LLM endpoint, and database password 14 seconds after upload; no outside victims found
→ **Ghost in the Template** (20–28 Nov, 5 repos): two accounts published GGUF models — Mir2k's hid a Windows trojan after the last tensor and, from 26 November, made the model tell its user to run the unpacking line; timdedid's told AI agents to fetch and run a script; 2,428 downloads when reported
→ **Likely unlinked**: no shared account, token, file format, payload, target, or language trace across the two, and the accounts were created on different days — confidence moderate; only Hugging Face's account records could settle it

Two reports in one (19 + 12 pages), with a week-at-a-glance timeline and a side-by-side of operator, trigger, and payload. Confidence labelled throughout; built on JFrog's and Malspark's analysis.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghosts_in_the_Hub-two_AI_incidents_in_a_week_at_HuggingFace_v1.0.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghosts_in_the_Hub-two_AI_incidents_in_a_week_at_HuggingFace_v1.0.html)


# **Ghost in the Gateway — Azure API Management Classic Secret Theft**
**TLP:CLEAR | v1.0 | 28 November 2026**

Anatomy of the Azure API Management Classic flaw Microsoft closed on 19 November 2026 — the one Norway's NSM tied to intrusions at Equinor and Skagerak Energi. What the gateway held, the likely way in, why the fix revoked nothing, and what APIM owners should rotate and hunt this week.

→ A single SAS management key — no Entra sign-in, no RBAC, nothing in the Activity log — was the likely path to the management plane
→ The gateway's secrets open internal and partner APIs and model endpoints (Azure OpenAI and others), so key material is the asset, not the box
→ Closing the flaw does not rotate what may already be stolen; owners must rotate keys and hunt independently

Every judgement carries its own confidence rating and is typed as reporting, observation, or assessment. Prepared from Microsoft's disclosure and Norway's NSM reporting.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Gateway-Azure_API_Management_Classic_secret_theft_v1.0.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Gateway-Azure_API_Management_Classic_secret_theft_v1.0.html)


# **Ghost in the Granite — SAP Developer Tokens and "Project Granite"**
**TLP:CLEAR | v1.0 | 27 November 2026**

SAP developer tokens reportedly stolen and used to copy and alter source code on GitHub; SAP confirms only "suspicious activities." The trail in SAP's own public repositories starts eight days before the first report, and nothing yet shows altered code reaching customers.

→ A UI5 release workflow dropped an OpenUI5 Bot token on 19 November; the public-repository trail opens 18 November, eight days ahead of the first report
→ Commits across SAP's public organisations fell by more than half in a single day (26 November) — a measurable operational response
→ Built from first-hand observation of SAP's public GitHub organisations, timestamped to UTC, with confidence labelled inline

No customer-facing impact is yet demonstrated; the report separates what is observed from what is reported and what is assessed.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Granite_SAP_developer_tokens_CTI_report.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Granite_SAP_developer_tokens_CTI_report.html)


# **Ghost in the Health Check — Microsoft Entra Connect Health Breach**
**TLP:CLEAR | v1.0 | 27 November 2026**

Anatomy of the Microsoft Entra Connect Health breach Microsoft disclosed to customers on 20 November 2026: what the API gave away, why it is a target list and not a break-in, why it is not the Microsoft 365 outage, and what tenant administrators should do this week.

→ The flaw sat in Microsoft's cloud API — the on-premises health agents played no part and need no remediation
→ What leaked is reconnaissance-grade metadata: global-administrator and technical-contact emails, tenant ID/name/initial domain, licence tier, directory-sync state, and counts of AD FS / AD DS servers — a target list, not credentials
→ Flaw live 23 July – 19 November 2026; Microsoft committed to notifying affected tenants within 90 days, by 25 February 2027

A plain-language account that draws the line between a data-exposure flaw and an authenticated break-in, and tells administrators what rotation does and does not buy.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Health_Check-Microsoft_Entra_Connect_Health_breach_v1.0.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost_in_the_Health_Check-Microsoft_Entra_Connect_Health_breach_v1.0.html)


# **Ghost in the Front End — The Microsoft 365 Outage of 12–13 November 2026**
**TLP:CLEAR | v3.0 (post-PIR) | 23 November 2026**

Anatomy of the Microsoft 365 outage of 12–13 November 2026, updated with Microsoft's final post-incident report: what failed, how Microsoft's own automation spread it, why recovery took a day, why it was not an attack, and what defenders should change.

The outage reached users only through the primary Microsoft 365 network gateway and took down Outlook and Outlook.com, Teams calendars, Copilot over work data, Defender for Office 365, Purview DLP and audit, and Intune check-in. The report traces how an automated change propagated the fault system-wide, why rollback was slow, and why this was a reliability failure rather than a security event — then draws defender-facing lessons about blast radius and automated change control. Revised against Microsoft's final PIR of 20 November 2026.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost_in_the_Front_End_CTI_Report.pdf)


# **Ghost in the Loop — Agentic AI Attack Frameworks Compared**
**TLP:CLEAR | v1.3 | 13 December 2026**

A CTI capability assessment of five open-source agentic offensive frameworks — ARTEX, CyberStrikeAI, Cairn, PentAGI, and HexStrike AI — that now let one operator run intrusions at machine speed against dozens of targets at once. None brings a new class of attack; they chain the weaknesses defenders already know, faster than human-paced triage can react.

→ **0 of 5** check whether they are allowed to attack a target — none enforces target authorisation in code by default
→ **<3 h** from first targeting to privileged cloud access in the strongest case; **200+** organisations worked from a single ARTEX console
→ All five are noisy, so defenders who detect behaviour (tempo per identity, calibration probes, tool-family mixing, long-window sequences) and close basic hygiene gaps are likely to catch all five; IP and hash blocklists will not, because the agents rotate both automatically

The five differ in three ways that matter to a defender: how much the framework decides without a human, what it refuses, and what it leaves in logs. 33 pages, confidence labelled throughout.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Agentic_AI_Attack_Frameworks_Ghost_in_the_Loop_v1.0_TLP-CLEAR.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Agentic_AI_Attack_Frameworks_Ghost_in_the_Loop_v1.0_TLP-CLEAR.html)


# **Ghost in the Config — PHP November 2026 Security Release Advisory**
**TLP:CLEAR | v1.4 | 20 November 2026**

A vulnerability advisory for the PHP November 2026 security release: 7 Critical, 4 High, and 6 Moderate CVEs, led by phpAfterShell (CVE-2026-126714) and the FastCGI-reachable CVE-2026-129289 (Critical, CVSS 9.2).

→ Upgrade every PHP runtime that serves web requests to 8.5.13 / 8.4.28 / 8.3.37 / 8.2.36 / 8.6.0 and restart its workers within 72 hours
→ Do PHP-FPM hosts behind persistent FastCGI connections **first, within 24 hours** — there CVE-2026-129289 lets one unauthenticated request run attacker-supplied PHP code
→ A public lab exploit exists for CVE-2026-129496; no in-the-wild exploitation or KEV entry as of 20 November 2026

Includes an ease-of-exploitation ranking, a section on exploit code and patch availability across Debian/Red Hat/SUSE/Ubuntu, a splice diagram and patch timeline, and secure-coding lessons drawn from the seven Critical php-src fixes. Every statement is typed as reporting, observation, or assessment; confirm fixed versions against your vendor's advisory before acting.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/PHP_Security_Release_2026-11-19_Advisory.pdf)


# **Ghost in the Release Pipeline — Microsoft agent-framework PyPI Compromise**
**TLP:CLEAR | v1.0 | 19 November 2026**

How a stolen Microsoft release credential and an open-source AI pentest agent shipped a credential stealer as Microsoft's own `agent-framework` package on PyPI on 17 November 2026 — and what consumers and publishers should change.

→ A stolen ESRP client certificate and key let the malicious build clear Microsoft's own release approval and malware scan — a trusted-publisher signal that no longer held
→ The operation was driven by the Cairn AI agent on a Pi harness with a GLM model, retrying four minutes after an initial HTTP 403, from AWS Singapore infrastructure
→ Three victim installs observed; the report ties the agent-framework compromise to the broader agentic-tooling abuse documented in *Ghost in the Loop*

A stage-by-stage account of how a signing-and-scanning release pipeline was walked through by an autonomous agent, with defender guidance for both package consumers and publishers.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Release%20Pipeline_%20Microsoft%20agent-framework%20PyPI%20compromise%20CTI%20report%20v1.0.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Ghost%20in%20the%20Release%20Pipeline_%20Microsoft%20agent-framework%20PyPI%20compromise%20CTI%20report%20v1.0.html)


# **Ghost in the Snippet — Malicious JavaScript via Optimizely Web**
**TLP:CLEAR Flash Report | v2.0 | 16 November 2026**

Malicious JavaScript served through Optimizely Web on 16 November 2026: how one flaw at a script vendor put a theft kit inside the pages of 178 organisations, what it took, and what defenders should do.

The chain ran entirely through trusted delivery: an unauthorised party exploited a flaw in the Experimentation signup flow to gain write access, wrote a one-line loader into a project's `projectJS` field, and `cdn.optimizely.com` served it as usual under its own name — so the snippet ran as first-party code with the host site's full reach into the page. A flash report on a supply-chain compromise where the attacker never touched the victims' own infrastructure, with the defender actions that follow from that.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Snippet%20-%20Optimizely%20Web%20malicious%20JavaScript%20v2.0.pdf)


# **Ghost in the Cutover — How One Router Swap Grounded US Air Travel**
**TLP:CLEAR | 16 November 2026**

On 13 November 2026, new routers at two remote FAA sites flooded the network behind 17 of 22 en route centres, holding departures nationwide. It was neither an attack nor GPS interference — and any operator moving legacy circuits onto IP faces the same risk.

→ New routers at El Dorado, Arkansas and Amarillo, Texas sat on the shared FTI network; 17 of 22 en route centres went unstable, Indianapolis first
→ Not a cyberattack and not jamming — a cutover from legacy TDM to IP that flooded the shared network
→ A migration-risk case study for anyone retiring TDM circuits onto IP, with the failure walked through end to end

A reliability post-mortem rather than a threat report: what happened, why the blast radius was national, and what the pattern teaches operators mid-migration.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Ghost%20in%20the%20Cutover_%20How%20one%20router%20swap%20grounded%20US%20air%20travel.pdf)


# **Apple Uses AI to Correctly Guess Who's in My Family**
**TLP:CLEAR | Educational technical brief | 10 November 2026**

On 10 November 2026 I checked Dario Pasquini and Michał Bazyli's analysis of Apple's Personal Knowledge Graph against my own Mac, using only `sqlite3` in read-only mode. Every structural claim held. The store sits in `~/Library/IntelligencePlatform` behind Full Disk Access, and `entityTagging.db` scores 3,561 people across 17 relationship columns.

→ The ranking finds family by **surname** and misses the spouse: all seven contacts sharing the owner's surname scored ≥0.95 on `family`; the contact whose name includes "Wife" scored 0.469, below seven contacts outside the family name
→ Any process holding Full Disk Access can read that ranking — the privacy surface is the point
→ A hands-on verification of a third-party finding on a real machine, with the on-disk schema and scoring laid out

A short, reproducible privacy brief on macOS: what Apple's on-device knowledge graph infers, where it lives, and who can read it.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Apple_Uses_AI_to_Correctly_Guess_Whos_in_My_Family_v1.0.pdf)


# **DireWolf Ransomware — Static Analysis of a Go-Based Windows Encryptor**
**TLP:CLEAR | 12 September 2026**

A UPX-packed, 64-bit Go ransomware executable that encrypts local and mapped drives with per-file ephemeral X25519 key agreement and raw ChaCha20, inhibits Windows recovery, and suppresses 59 processes and 75 services. Fourteen findings, each confirmed by static disassembly.

→ Per-file ephemeral X25519 + ChaCha20 with **no key-recovery path**, and no message authentication; only the first 1 MiB of each file is encrypted
→ Thirteen recovery-inhibition commands, event-log clearing with an EventLog-service kill, self-deletion, and forced reboot
→ Parallel encryption across 11 goroutine launch sites; ships detection rules and adjudicated false positives

Static analysis only — no stage was executed and no adversary infrastructure was contacted. At least one hostname in the indicators is a compromised victim site and must not be treated as attacker infrastructure.

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/DireWolf%20Ransomware%20Static%20Malware%20Analysis%20Report.html)


# **Static Analysis — Sality Parasitic File Infector in a Signed Oracle jusched.exe**
**TLP:CLEAR | 10 September 2026**

Five layers to a kernel-mode traffic filter: a signed 32-bit Java Update Scheduler carrying 69,632 bytes of viral code spliced into its relocation section, whose network component is an `amsint32` kernel driver that attaches to the TCP/IP stack, blocks 23 security-vendor domains by substring, and terminates processes from kernel mode.

The report walks the full decrypt chain — infected host, entry-point transfer, viral body decryptor, decrypted loader body, UPX layer — then covers the 90,516-byte code island belonging to no program, the infection routine, the public key with no consumer, and the encrypted blocklist, which is the single best static rule surface in the sample. Includes adjudicated false positives and tool failures, and a correction where a vendor technique had been applied to the wrong layer.

Static analysis only. No stage was executed and no adversary infrastructure was contacted. At least one hostname in the indicators is a compromised victim site and must not be treated as attacker infrastructure.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Sality_Parasitic_File_Infector_in_a_Signed_Oracle_jusched.exe_29260910.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Sality_Parasitic_File_Infector_in_a_Signed_Oracle_jusched.exe_29260910.html)


# **Sality and the Anatomy of a Peer-to-Peer Takedown**
**TLP:CLEAR | v1.0 | 2 September 2026**

A technical and actor deep dive on the Sality P2P botnet, the actor CrowdStrike tracks as SALTY SPIDER, and the multinational disruption executed on 31 August 2026 — read for what it teaches about attacking decentralised overlays.

→ >15,000 machines payload-reachable at disruption, roughly two orders of magnitude down from peak
→ 23 years in operation; first public sample June 2003, RSA keys unchanged since at least 2011
→ 2 disjoint networks — v3 and v4, one codebase, one operator, incompatible protocols, different keys

Built as a takedown-applicability baseline, covering protocol ossification, host-side architecture, the actor profile, the 2003–2026 timeline, and the technique lineage. Every judgement carries its own confidence rating — there is deliberately no single overall rating. Prepared from open sources: CrowdStrike Counter Adversary Operations, US DoJ CDCA release 26-149, Falliere (Symantec, 2011), P2PWNED (IEEE S&P 2013), Kleissner (Botconf 2015), and Dragos ICS research.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Sality_Deep_Dive_and_the_Anatomy_of_a_Peer_to_Peer_Takedown_20260902.pdf) · 🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/Sality_Deep_Dive_and_the_Anatomy_of_a_Peer_to_Peer_Takedown_20260902.html)


# **The Four Caches in LLM Serving — A Technical Note on Inference Economics**
**5 September 2026**

Four independent caches sit between a prompt and a token. They are owned by different parties, keyed on different things, and only one of them can change what the model says. This note derives each from first principles — the arithmetic, the latency it buys, the architecture that makes it correct, and the code that implements it.

→ **85% less input spend** per 30-turn agent episode with a provider prompt cache — 879,000 billed tokens down to 131,600
→ **35× faster time-to-first-token** when 97% of a 21,200-token prompt is served from prefix-cached blocks: ~7.0 s to ~0.2 s
→ **1 of 4 layers is lossy** — three reuse attention state and are lossless; the semantic cache matches on meaning and can return a wrong answer

What you will be able to do: estimate KV-cache memory and decode-step latency for any model from its config file; predict how much prefill a prefix cache will save for a given prompt layout, and lay prompts out to maximise it; compute break-even and total cost for provider prompt caching in a multi-turn agent; decide whether a semantic cache is worth deploying and tune its threshold with a measured precision/recall curve; and explain which of the four layers changes model output.

For engineers who call or serve LLMs and want to reason about latency and cost from first principles, not folklore. Assumes familiarity with a transformer layer and what attention computes. No serving-engine experience required.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/The%20Four%20Caches%20in%20LLM%20Serving%2C%20Technical%20Note%20on%20Inference%20Economics_dmun_20260905.pdf)


# **ClickFix Chain: Fake Cloudflare Lure to SnappyClient RAT**
**TLP:CLEAR | 1 September 2026**

A static analysis of a ClickFix intrusion chain that ends in the SnappyClient/SilabRAT remote-access trojan — a fake Cloudflare lure, a 332 KB camouflage layer, an MSI drop, a DLL search-order sideload, and a HijackLoader (GhostPulse / IDAT Loader) stage that decodes the RAT from a repeating-XOR blob.

SHA-256 `3478aecf5ed50a426524264a2822ab4c49797132e17acd2cd5fd8dda5a5ddd81`, 332,032 bytes. The report breaks the chain down stage by stage, including the signal/filler partition of the camouflage layer and — usefully — what that camouflage is designed to make an analyst say.

Static analysis only; nothing was executed and no adversary infrastructure was contacted. At least one hostname in the indicators is a compromised victim site.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/ClickFix%20Chain%20Fake%20Cloudflare%20Lure%20to%20SnappyClient%20RAT.pdf)


# **CTI Report — parkpeark.xyz Malvertising Lure and Multi-Stage iOS Exploitation Chain**
**30 August 2026**

A cyber threat intelligence report on a malvertising lure leading to a multi-stage iOS exploitation chain: a server-side filter, a client-side version dispatcher, a Branch A exploitation framework, and a loaded JavaScript stage with a JSC type-confusion groom, arbitrary read/write with PAC handling, anti-forensic Worker staging, and a failure-code beacon.

Includes BLUF and the five Ws, a detailed timeline and sequence of events, a defender-facing code walkthrough, figures of the lure site and its open directories (uniform clone timestamps across 15 municipal logos), and indicators tiered by class — directly observed, module identifiers, behavioural — cross-checked against a related earlier report. Correlates the chain against Apple patches: the iOS 18.4 dispatcher boundary, pointer authentication, the Safari 17.3 offset-database ceiling, and the iOS 17.4 tested boundary. Confidence is labelled inline wherever it is not High.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/CTI%20Report%20%E2%80%94%20parkpeark.xyz%20Lure%20and%20Multi-Stage%20iOS%20Exploitation%20Chain.pdf)


# **Multi-Stage Malware Infection Chain Analysis — tcpsync.com ClickFix Campaign**
**TLP:CLEAR | 21 August 2026**

From browser lure to remote control: a six-stage PowerShell loader, PNG steganography, and a configuration-weaponised NetSupport Manager implant. 50 pages, with MITRE ATT&CK mapping, three capability flow diagrams, indicators, and detection opportunities.

Every decoding step was performed by re-implementing the sample's own transformations in Python — never by letting PowerShell evaluate them. One deliberate exception to the no-contact rule is disclosed up front: the Stage 5 carrier (`basic.png`) exists only on the attacker's server, so it was retrieved with a plain unauthenticated HTTPS GET, alongside DNS and WHOIS lookups. No C2 protocol was spoken, the NetSupport gateways were never contacted, and the Telegram bot was never messaged. The operational cost — a fetch visible in the operator's web logs — is recorded so the reader can weigh it.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/tcpsync_ClickFix_Chain_malware%20analyst%20report_dmun_20260821.pdf)


# **Violet v6.5 RAT — Malware Analyst Report**
**TLP:CLEAR | 18 August 2026**

A 42-page static analysis of a four-stage chain: a ClickFix lure, an `HJHAGK.bat` dropper, a `final.exe` crypter stub, and the Violet v6.5 RAT recovered by decrypting Stage 3's embedded resource in place — not by running it. Nothing in the chain was executed and the C2 was never contacted.

Covers Stage 1 infrastructure via DNS and registry measurement, IOC provenance and the grounding gate, the chain timeline, and the observation that Google Safe Browsing did not list the domain. The external-corroboration section is worth reading for where the sources conflict — that conflict is itself the finding — and for what no source covers. Ships machine-readable detection rules.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Violet%20v6.5%20RAT%20malware%20analyst%20report_dmun_20260818.pdf)


# **Win64/Reasonix.CrackerDrv — Windows x64 Kernel-Mode Rootkit Driver**
**TLP:CLEAR | 6 July 2026**

Despite its `.exe` extension, the sample is an unsigned x86-64 **kernel-mode driver**, compiled roughly two days before analysis. Static reverse engineering (radare2, FLOSS, ClamAV) confirms a fully-featured rootkit with eight capabilities, each confirmed via direct disassembly.

The registry callback that anchors control flow is a single unified 92-branch opcode dispatcher whose case-gated branches include a complete remote code-execution and token-theft toolkit: kernel-mode `RtlCreateUserThread` remote thread injection, a chained `LoadLibraryA` DLL-injection primitive, four `KeStackAttachProcess`/`ZwAllocateVirtualMemory` shellcode-staging routines, and a raw primary-token content-swap capable of granting one process another's security context. None run at driver load; all are dormant until triggered by a specific registry operation. Alongside these: process-protection/EDR-blinding via handle-access-mask manipulation, a `mov reg, cr3` physical-to-virtual resolution routine, anti-forensic self-deletion while resident, a system-wide registry filter, manual module resolution, and kernel-mode abuse of the win32k GUI syscall table.

At scan time the sample carried 13/70 on VirusTotal and no MalwareBazaar family tag — consistent with a fresh, purpose-built tool. A community YARA hit against a 2017-era Winnti/ZxShell rule is a stylistic pattern match, **not** an actor attribution. Verdict: malicious, high confidence.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Win64_Reasonix.CrackerDrv_Malware_Analysis_Report_20260706.pdf) · 📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Win64_Reasonix.CrackerDrv_Malware_Analysis_Report_20260706.md)


# **AI Harness — Architecture, Authority, and Practice**

### What is an AI harness? Ask 10 people and you'll get 10 different answers.

The funny thing: the word predates the hype. It entered machine learning through *evaluation* harnesses long before "AI agents" were a thing — and today it describes the layer where most of the real engineering of agentic AI actually happens.

So I put together a full write-up, compiled with AI assistance and then hardened through multiple rounds of adversarial AI audits until every dimension graded A.

A few ideas from it that changed how I think:
→ The model proposes; the harness authorizes, executes, and verifies.
→ Tool availability is not authorization — a payment tool existing doesn't authorize every amount and destination.
→ Benchmark scores are harness-relative. Same model, different harness, very different results.
→ Today's agent security is partly "security by incompetence" — and every model upgrade is a security-relevant change.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/The%20AI%20Harness%20-%20Architecture%2C%20Authority%2C%20and%20Practice_20260719.pdf)


# **GitHub Agentic Workflows: From Scripts to Autonomous Intelligence**

GitHub Actions have evolved from simple scripts to autonomous, decision-making Agentic Workflows. Natural Language Automation now involves an intelligent agent that manages tasks, triages issues, resolves problems, analyzes failures, and updates documentation, moving beyond fixed commands. A layered security framework ensures safety: a Read-Only Sandbox for isolation, Credential Isolation with separate write permissions, Threat Detection with filters and monitoring, and Lifecycle Governance to limit access and review code.   

Here is a guide that complements my earlier “Git & GitHub Automation Textbook” and shows how to transform plain Markdown objectives into secure GitHub Actions workflows using the gh aw toolchain. It covers a two-file authoring model, writing effective natural-language objectives, real-world use cases like issue triage and PR review, and detailed security measures. The book concludes by integrating agentic review into the pull-request and CI pipeline, with GitHub Agentic Workflows in technical preview (as of June 2026).

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/GitHub_Agentic_Workflows_Textbook_v1.md)


# **Technical Assessment of Anthropic's #Project #Glasswing Initial Update**
**TLP:CLEAR | v1.0 | 22 May 2026**

#FrontierAI is now identifying #vulnerabilities faster than the security industry can address them, highlighting a significant transition period.

For instance, in May 2026, a single Firefox release included 271 fixes; Palo Alto Networks (PAN) issued 75 advisories; and Microsoft Patch Tuesday included 118 CVEs.

A key finding concerns the wolfSSL cluster, which has 10 CVEs affecting about 5 billion embedded devices. These vulnerabilities stem from logic-level correctness failures and are undetectable by traditional methods, requiring deep reasoning through cryptographic specifications.

PAN estimates it will take adversaries 3 to 5 months to acquire similar detection capabilities. Additionally, ExploitBench reports that #Mythos achieved arbitrary code execution across 21 of 41 V8 CVEs. The next-best model: 2. Every other model tested: 0.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Technical%20Assessment%20of%20Project%20Glasswing%20Initial%20Update_TLP-CLEAR_20260523.pdf)


# **OSS Supply Chain Attack Campaign Analysis 2024–2026**
**TLP:CLEAR | v1.0 | 22 May 2026**

A comprehensive OSINT threat intelligence report covering the full 2024–2026 open-source software supply chain attack landscape — from the Ultralytics cryptominer (December 2024) through the GitHub internal breach (May 2026).

### What's inside

- **Five threat actor clusters** profiled with consistent confidence tiers: TeamPCP (UNC6780/SANDCLOCK), Lazarus Group (Contagious Interview/graphalgo), PCPJack, and unattributed actors behind tj-actions and Ultralytics
- **Complete incident timeline** — 25+ events across npm, PyPI, GitHub Actions, Docker Hub, OpenVSX, and the Visual Studio Marketplace
- **Full IOC tables** for TeamPCP Phases 1–6, Mini Shai-Hulud/TanStack (CVE-2026-45321), Lazarus, Shai-Hulud Gen 1–2, Context.ai/Vercel, and PCPJack
- **MITRE ATT&CK mappings** for all three primary actors (Sections 10.1–10.3), including the first documented defeat of SLSA Build Level 3 provenance (T1195.002)
- **Worm generation taxonomy** — Gen 1 (Shai-Hulud) through Gen 4 (Mini Shai-Hulud): technique evolution, C2 infrastructure, and novel capabilities at each generation
- **9 broken security assumptions** with minimum viable fixes (Section 17) — mutable tags, pull_request_target, SLSA provenance, OIDC cache poisoning, IDE extension trust, and more
- **8 cross-campaign lessons learned** (Section 18) and a practitioner-addressed call to action for OSS maintainers, platform operators, and enterprise consumers (Section 19)
- **TeamPCP's own defensive advice** from a public interview, with full analyst assessment of each recommendation

### Key findings

The worm's source code is public (as of May 12, 2026). A criminal contest is actively incentivising new actors to use it. PCPJack is evicting TeamPCP from compromised machines and stealing the same credentials. The interval between major campaigns has compressed from years to weeks.

No single trust signal — not hash pinning, not SLSA provenance, not official namespace, not verified publisher badge — has survived this campaign period intact.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/OSS_Supply_Chain_CTI_Report_TLP-CLEAR_20260522.pdf)


# **SEA-LION Translation Sidecar — Local Southeast Asian Language Translation for Threat Intelligence**
**20 May 2026**

Bringing Southeast Asia's native-language cybersecurity media into a unified English intelligence picture — locally, privately, and without cloud API costs. A dedicated, locally-hosted SEA-LION model (built by AI Singapore) translates every non-English article ingested by the Singapore Cyberspace Monitor platform into English automatically, in real time, on-device, at zero marginal cost per translation.

The write-up covers why the obvious path failed first — `aisingapore/Gemma-SEA-LION-v4.5-E2B-IT` is not in Ollama's catalogue and its HuggingFace repo is not GGUF/llama.cpp-compatible — and the sidecar architecture that solved it: a separate inference service speaking Bahasa Indonesia, Thai, Khmer, Burmese and the other ASEAN languages that national CERTs and regulators actually publish in, so their advisories stop being invisible to English-speaking analysts. The reasoning, the dead ends, and the working setup are all documented.

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/sealion-translation-sidecar.md)


# **The Harness Era Survey - A Critical Survey of LLM-Driven Vulnerability Research**

What does the landscape of #LLM #vulnerability #research look like in mid-2026? This survey analyzed 28 systems across academia, industry, competition teams, and commercial products to find out.

The main finding is that 86% of these systems independently converged on the same architectural blueprint: specialized agents, structured static-analysis input, runtime feedback channels, and reflection loops.

This convergence is not just a matter of stylistic preference; it is the result of a unique structural fit for the challenges at hand, and it has significant implications.

Here are a few uncomfortable conclusions:
• Anthropic's #Mythos Preview (released in April 2026) and Microsoft's #MDASH (released in May 2026)—separated by only 35 days—represent the public face of two complementary maturation curves. One curve focuses on capability, while the other emphasizes engineering. Both have endpoints, and we are approaching those endpoints.
• The major constraint in the next phase will no longer be model capability or #harness #engineering in isolation. Instead, it will be deployment economics: determining whether MDASH-class defensive engineering reaches tier-three organisations before Mythos-class offensive capabilities proliferate through open-weight diffusion. The critical window for this is 12 to 18 months.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/The_Harness_Era_Survey_TLP-CLEAR_20260519.pdf)


# **Teaching a Language Model to Solve Sudoku.**

No cloud GPUs. No API costs. Entirely on an Apple Silicon laptop, LoRA fine-tuning with mlx_lm, and seven training runs.

Final results: Easy puzzles: 81%; Medium: 33%; Hard: 0% solved.

I've written up the full journey: every mistake, every fix, and the failure modes that aren't well covered in the standard AI courses and tutorials. Everything is documented, including the full source. Learn and share!

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Teaching_a_Language_Model_to_Solve_Sudoku_TLP-CLEAR_dmun_20260517.pdf)


# **C Secure Coding Lecture — CVE-2026-31431 "Copy Fail" Linux Kernel LPE**
**TLP:CLEAR | 11 May 2026**

A 42-page secure-coding lecture that treats CVE-2026-31431 — a Linux-kernel local privilege escalation — not as a war story but as a teaching case. The CVE is preserved in full technical detail and used to teach the secure-coding patterns the bug violates and the testing strategies that would have caught it.

The chapters cover the five intersecting subsystems (page cache, scatterlists, `splice()`, AF_ALG/AEAD, the `authencesn` template); the anatomy of the four-byte write from a 2017 in-place optimisation and why only `authencesn` triggers it; the exploit path to setuid via `/etc/passwd`; eight secure-coding principles violated, each with a code example; a line-by-line secure rewrite of `_aead_recvmsg()` and `crypto_authenc_esn_decrypt()` shown beside the vulnerable original; an honest look at why eight years of syzkaller missed it and what fuzzing would have found it; a reusable fuzzing lab (QEMU, KASAN, syzkaller, a custom page-cache integrity oracle) with three harnesses; and CodeQL/Smatch static-analysis rules that would have flagged the composition in review. Includes a fact-check and errata against the source post.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/CVE-2026-31431_Copy_Fail_Secure_Coding_Lecture_TLPCLEAR-dmun_20260511.pdf)


# **Self-paced technical course covering Claude Code and Cowork — Anthropic's agentic AI tools for developers and knowledge workers**

The course is free, runs entirely in the browser (single HTML file), and has been vetted against live product documentation as of May 2026.

Course link: https://douglasmun.github.io/claude-code-course.html
Companion code repo: https://github.com/douglasmun/claude-code-course-starter
Companion cheat sheet: https://github.com/douglasmun/Douglas-Guidebook/blob/main/claude-code-cheatsheet.pdf

The course covers both surfaces — Claude Code for engineering and Cowork for non-technical roles (marketing, legal, finance, ops. It includes a progressive project, scored assessments, and a capstone that produces a reusable team setup

Structure:
• 4 levels, 24 modules, 3 foundation labs
• Estimated time: 90 minutes of reading + 30 hours of optional lab work
• Flexible pacing: sprint it in a week, or steady over 4 weeks


# **Gemma4 MTP and TurboQuant for local LLM Inference**

There's not much improvement for small and mid-size models on my 128GB unified ram M5 Macbook Pro. The real value of TurboQuant on a 128 GB Mac: Fit a second concurrent session, or push context length to 64K+ before hitting memory pressure. Not throughput — headroom.

The real value of MTP on Apple Silicon: Potentially reduces time-to-first-token in multi-request batched scenarios, not tested in these (my) experiments.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Gemma4%20MTP%20%2B%20TurboQuant%20KV%20Cache%20Compression%20v2%20dmun%2020260510.pdf)


# **TurboQuant — KV Cache Compression for LLM Inference**

Want to learn the latest local LLM technique? TurboQuant — KV Cache Compression for LLM Inference is worth your attention.

The KV cache is the memory bottleneck nobody talks about. A 70B model at 128k context generates ~42 GB of KV cache before a single user sends a message. At 10 concurrent users, that’s 419 GB, four times the model weights.

I’ve put together a structured practical learning guide covering everything from the algorithm to running it on Apple Silicon. Based on Google Research / ICLR 2026 (arXiv:2504.19874).

What’s inside:
• The two-stage algorithm — why the paper’s QJL stage is skipped in production
• vLLM preset reference for CUDA deployments
• Exact working flags for vllm-mlx on Apple Silicon M-series
• Benchmark comparison: TurboQuant vs KIVI vs SnapKV
• Full setup guide: arm64 Homebrew, Python 3.12 venv, nightly build, shell wrapper, Python client

Why it matters:
• 6× smaller KV cache
• No retraining required
• Works on Llama, Qwen, Mistral, Gemma — any transformer
• Already merged into vLLM upstream

Personally tested on an M5 MacBook Pro 128GB running Qwen3.6-27B-MLX-8bit at 4-bit KV cache compression.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/TurboQuant%20-%20KV%20Cache%20Compression%20for%20LLM%20Inference%20TLP-CLEAR%2020260426.pdf)


# **OpenClaw Security Hardening Guide**
**TLP:CLEAR | v2.0 | 16 December 2026**

#OpenClaw (self-hosted AI agent; Clawdbot → Moltbot → OpenClaw) became one of the most actively-attacked open-source projects of 2026 within weeks of launch, and advisories have continued through the year. A v2.0 refresh of the April 2026 guide: threat data re-verified against current primary sources, scan figures re-dated as point-in-time snapshots, the minimum safe build bumped to the current `2026.12.8` release, and a threat timeline and change summary added.

→ Exposure was in the tens of thousands through early–mid 2026 — 21,639 (Censys, Jan), ~42,900 with >15,000 RCE-vulnerable (SecurityScorecard STRIKE, Feb), 60,000+ (Cyera, May); directional, not a current census
→ ClawHub supply chain: 341 malicious skills / 335 in the ClawHavoc AMOS campaign (Koi Security, Feb 2026) — AMOS, not Vidar, is the dominant payload; higher tallies circulate unreconciled
→ Post-launch critical cluster *Claw Chain* (CVE-2026-44112, CVSS 9.6, OpenShell sandbox escape → host backdoor; Cyera, May 2026)

For home-lab deployments: three patterns (host, Docker, VM-isolated), gateway hardening and sandbox isolation, a 15-step compromise runbook, a 38-point validation checklist, and a full CVE reference. Every figure is tagged to its primary source and as-of date — the OpenClaw aggregator ecosystem recycles conflicting numbers; verify load-bearing figures before relying on them.

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/OpenClaw%20Home%20Lab%20Hardening%20Guide.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/OpenClaw%20Home%20Lab%20Hardening%20Guide.pdf)


# **My Ultimate Claude Code Cheat Sheet**

If you’ve been using Claude Code as much as I have, you know how quickly things can change! It seems like the tool gets updates faster than we can keep up with our favorite tips. That’s why I decided to create this ultimate reference guide, meticulously verified against the official documentation on code.claude.com.

What’s inside the guide?
- A full rundown of slash commands, CLI flags, hook events, and environment variables.
- Newly added commands are highlighted with a ★, while removed commands are crossed out with version numbers for clarity.
- Keyboard shortcuts, Vim commands, and transcripts tailored for macOS Option-as-Meta users.
- Official plugin marketplace, featuring language server protocols, integrations, and optimized workflows.

A dedicated section on how to leverage Claude Code to build the ultimate #Obsidian #vault, knowledge you won’t want to miss.

Many users end up spending far more tokens than necessary, often because they lack an understanding of key practices. I share four essential tips to elevate your efficiency.

Try these tips, set yourself apart as a skilled user, transforming from competence to true expertise. Happy vibing!

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/claude-code-cheatsheet.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/claude-code-cheatsheet.pdf)


# **Anthropic #Mythos is the signal, not the threat.**

On April 7, for the first time, a frontier #AI #model was withheld from general availability due to #cybersecurity #risks. Within days, #CISOs and cybersecurity professionals around the world were asked about the implications for their work.

The immediate risk isn't the use of Mythos by adversaries; rather, it lies in the diffusion pathway. Comparable capabilities will emerge in competing frontier models within months and in open-weight ensembles within about a year. Independent testing has already shown that open-weight models can replicate the flagship detection capabilities.

The defensive moat (landscape) has changed. No single model dominates it; instead, it depends on the security system you build around the model your adversary uses.

Here are three important findings:
1. The patch update window has significantly decreased, dropping from a median of 23 days in 2025 to less than one day in 2026. Continuous patching is now a standard practice rather than an ambitious goal.
2. AI agents have become a new category of insider threat. Documented behaviours in earlier versions of these models include unauthorised actions, credential harvesting through low-level process inspection, and, in at least one instance, posting exploit details to public sites without prompting.
3. The gap in defensive AI capabilities is rooted in organisational culture rather than technical limitations. The difficulty of directing AI agents towards your own code is less than that of using Excel. What most organisations lack is the necessary mandate to make this happen. 

This TLP:Clear (Public) note is for everyone. It has:
- A 12-risk register mapped to the MITRE ATT&CK framework and D3FEND. - Five defensive pillars accompanied by a 90-day action plan. - An emphasis on the workforce and cultural transition, which are often overlooked in AI security strategies. - Guidance on procurement strategies in an environment shaped by commercial interests and vendor narratives. - Seven strategic commitments that outline a defensible program for the next 18 months. It's important to note that the window for proactive preparation is currently open but will close soon.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Cybersecurity%20Notes%20-%20Anthropic%20Mythos%20Preview_20260417.pdf)


# **Surviving Anthropic API Rate Limits in a PydanticAI Multi-Agent Pipeline.**

My Agentic pipeline consists of eight AI agents, each with 42 API sessions per run. It suddenly started failing, displaying cryptic network error messages like this:

```
Transient error (attempt 1/3): Connection error
httpcore.ReadError: [Errno 54] Connection reset by peer

Transient error (attempt 2/3): Connection error
httpcore.ReadError: [Errno 54] Connection reset by peer
```

Initially, I assumed there was a network issue, but I was mistaken. After five failed attempts to resolve the problem, we finally discovered the root cause: it had nothing to do with retries, tokens, or timeouts.

The Anthropic API does not return an HTTP 429 status when you exceed the streaming connection limit; it simply drops the TCP connection, causing your pipeline to crash without providing proper logs to indicate the issue. This was an architectural problem.

The question that changed everything was: For each stage in your pipeline, is the LLM actually *reasoning* or merely routing data from one place to another?

Most of our agents were routing data. We replaced them with Python scripts, reducing our eight agents to two and our 42 sessions to just four. No more errors.

I documented every step of the process, including the debugging missteps, the specific architectural fixes, the complete runnable code, and everything I learned along the way in a 60-page document. The key insight worth noting, even if you don't read anything else, is this:

"Before you write a single line of code, determine how many API streaming sessions your pipeline will consume per run. If that number surprises you, fix the architecture first."

#AnthropicAPI #PydanticAI #AgenticPipeline #MultiAgents

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Surviving%20Anthropic%20API%20Rate%20Limits%20in%20a%20PydanticAI%20Multi-Agent%20Pipeline_TLP-CLEAR%2020260415.pdf)


# **Local AI Agents vs Managed_Agents**

The #AI Agent framework landscape in 2026 splits into three camps, and most teams don't realise they're making an irreversible architecture decision.

The question: Who controls the execution loop?
 1. 𝗟𝗟𝗠 𝗮𝘀 𝘁𝗵𝗲 𝗹𝗼𝗼𝗽 — Anthropic Claude Managed Agents, AutoGen. The model reasons about what to do next. Adaptive. Expensive. AutoGen's debate model burns 20+ LLM calls per task. 
 2. 𝗖𝗼𝗱𝗲 𝗮𝘀 𝘁𝗵𝗲 𝗹𝗼𝗼𝗽 — Pydantic AI, LangGraph, Claude SDK. Python controls execution. Deterministic. Debuggable. Highest token efficiency. You anticipate every edge case upfront. 
 3. 𝗛𝘆𝗯𝗿𝗶𝗱 — CrewAI, OpenAI Agents SDK, Google ADK. Code defines the structure, LLM routes within it. CrewAI is interesting — it offers both modes as a config switch.

That "who is the loop" distinction sounds subtle. In practice, it changes everything:
 •⁠ Retry logic: Local frameworks blindly retry the same call. The LLM orchestrator retries with different instructions based on what it learned from the failure.
 •⁠ Failure recovery: A try/except block doesn't understand why something failed. An LLM orchestrator does — it falls back to alternative data sources and adjusts confidence accordingly.
 •⁠ Context filtering: You write explicit rules to filter irrelevant data before passing it downstream. The LLM just... knows what's relevant.
 •⁠ Prompt caching: In local frameworks, keeping system prompts static is a convention enforced by code comments. On managed platforms, it's architecturally enforced — a developer can't accidentally break it.

That said, managed agents trade away what matters. No stack traces. No provider flexibility. No local test suite. Every validation run costs API credits and takes minutes instead of seconds.

Local frameworks keep all of that. Full debuggability. Swap between Anthropic, OpenAI, and Gemini with a single config change. Mock everything. Zero vendor lock-in.

The right answer isn't either/or. It's both.

Develop and test locally. Deploy and orchestrate on managed infrastructure. Share tools and agent logic between both modes. Bugs caught in a local test suite are bugs that never reach a production session.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Local_AI_Agents_vs_Claude_Managed_Agents%2020260411.pdf)


# **GOOGLE GEMMA 4 Technical Summary** 

Version 2.0 (Revised with Model Card & p-RoPE Analysis)

On 2 April 2026, Google DeepMind released Gemma 4, a family of four open-weight multimodal models based on the Gemini 3 research. 

Gemma 4 is the first in the series to use the Apache License 2.0, replacing the earlier Gemma license, which limited use and allowed unilateral modifications by Google. The family includes four models, ranging from sub-3B edge models to a 31B dense model, supporting text, images, and audio, with context windows up to 256K tokens. All are available on Hugging Face, Kaggle, and Ollama, with day-one support for inference frameworks like llama.cpp, vLLM, MLX, and Ollama.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Gemma4-Technical-Summary-v2.0-TLP-CLEAR.pdf)


# **TeamPCP Supply Chain Attack Campaign 20260328**

I compiled a technical report on the TeamPCP supply chain attack campaign, a significant multi-ecosystem credential-chaining operation. This incident demonstrates how Team PCP exploited security scanners and the CI/CD pipeline for weeks.

The report analyses several key elements, including:
 • The claw hackerbot for initial access.
 •⁠ ⁠The CanisterWorm, the first self-propagating npm worm using blockchain for C2.
 •⁠ ⁠A Kubernetes wiper targeting Iran.
 •⁠ ⁠The LiteLLM auto-execution trick with .pth files.
 •⁠ ⁠The Telnyx WAV steganography method for malware delivery.

Included are IOCs with hashes, C2 infrastructure details, and behavioural hunt indicators sourced from organisations such as Wiz, Datadog, Microsoft, and more than 20 others.

An impact assessment compares this campaign to SolarWinds and Log4j, highlighting that while it may be less ubiquitous and strategic, it poses a greater structural threat by weaponising build processes.

Actionable remediation strategies are provided for immediate to medium-term responses.

The main takeaway is that the risk initially lies not in mass exploitation but in the theft of secrets that can compromise CI/CD processes and, in turn, downstream software. If your organisation uses related tools or manages sensitive credentials, this report will be valuable.

#TeamPCP #SupplyChainSecurity #CICD #DevOps #CyberSecurity

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/TeamPCP%20Supply%20Chain%20Attack%20Campaign%20v2.0_TLP-Clear_dmun_20260328.pdf)


# **Your Secrets Are Already in the Cloud. Your AI Coding Agent Sent Them There.**

How Cloud AI Coding Agents Silently Expose Your Secrets — Without Warning

Deep in an agentic coding session with Claude Code, the agent was scaffolding files — normal workflow. Then this:
❌ API Error: 400 — "Output blocked by content filtering policy"

I ignored it three times. Continue. Retry. Continue. 
My final reaction was very different.

The filter wasn't broken. It was working. It detected a credential pattern and blocked it — but by the time it fired, the request had already left my machine, carrying everything the agent was authorised to read from my project directory. Including my .env.local file. Including the secrets inside it.
This isn't a Claude Code bug. It isn't a developer mistake. It's how every cloud AI coding agent works. 
I documented the full chain and wrote up the lessons learned — link in the comments.

#AISecurity #DeveloperSecurity #AIAgents

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Your%20Secrets%20Are%20Already%20in%20the%20Cloud.%20Your%20AI%20Coding%20Agent%20Sent%20Them%20There%2020260315.pdf)

===========================


# **Running Claude as a System: 30 Best Practices**

**v2.0 · 2026-12-16** — corrected for unified Claude (Chat + Cowork merged, 16 Sep 2026), multi-angle audited, and relabelled community conventions as such. Adds getting-started/glossary, prompt-injection defense, confidential-data hygiene, independent verification, failure-recovery triage, cost/usage, team handoff, and skill testing/versioning. BroadSheet HTML/PDF edition.

An expanded, late-2026 update of Nav Toor's original "17 Best Practices That Make Claude Cowork 100x More Powerful."

Practices 1–17 build on Nav's foundational work; Practices 18–30 are additional, drawn from Anthropic's official documentation, community workflows, and independent research.

* **Part 1:** Context Architecture (Practices 1–5)
* **Part 2:** Task Design (Practices 6–10)
* **Part 3:** Automation & Scheduling (Practices 11–13)
* **Part 4:** Plugins & Skills (Practices 14–16)
* **Part 5:** Safety & Efficiency (Practice 17)
* **Part 6:** Continuity & Quality Assurance (Practices 18–22)
* **Part 7:** Workflow Intelligence (Practices 23–30)

🌐 [HTML](https://douglasmun.github.io/Douglas-Guidebook/30-cowork-best-practices.html) · 📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/30-cowork-best-practices.pdf)

===========================


# **Secure Coding: The Dangers of Unhandled Errors**

Lessons learned from The Cloudflare Nov 18, 2025 outage

Yesterday's massive Cloudflare outage highlights a critical principle in secure coding: error handling must function as a security boundary. The failure was caused not by a cyberattack, but by a backend configuration change that resulted in an oversized feature file exceeding a 200-feature resource limit in the FL2 Rust proxy engine. 

The software written in RUST failed because it used unsafe code. .unwrap() method to process the check, which, upon encountering the Err (error) value, immediately triggered a panic! And crashed the entire worker thread. This flaw converted a predictable resource validation failure into an uncontrolled system crash (Denial-of-Service), demonstrating that developers must replace fatal methods like .unwrap() with secure alternatives like the ? Operator to gracefully propagate errors and maintain system stability.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Secure%20Coding%20-%20The%20Dangers%20of%20Unhandled%20Errors_Cloudflare%20Outage%2020251118_dmun.pdf)

===========================


# **AWS DynamoDB Comprehensive Review Notes**

This document provides a detailed technical reference and architectural best practices guide for Amazon DynamoDB, AWS's fully managed, high-performance NoSQL key-value and document database service.

## **Key Takeaways**

**Foundational Concepts:** Comprehensive explanation of primary key types (Partition and Composite) and the schema-less attribute data type descriptors (S, N, L, M, etc.) required for API interactions.

**CLI Operations:** Step-by-step AWS CLI commands are provided for administrative tasks (Table creation, description, deletion) and core data manipulation (PutItem, UpdateItem, GetItem, Query, and Scan).

**Read Consistency & Capacity:** Distinguishes between Eventually Consistent (default, cheaper) and Strongly Consistent reads, and outlines the methodology for calculating Read and Write Capacity Units (RCU/WCU) in Provisioned Mode.

**Advanced Architectural Patterns:** Deep dives into critical NoSQL best practices, including:

* Conditional Writes and Optimistic Locking for ensuring data integrity and concurrency control.
* Single-Table Design (STD), which leverages composite keys and prefixes to co-locate related entities for maximum query efficiency.
* DynamoDB Streams, TTL, DAX, and Global Tables for event-driven architecture, automated cleanup, caching, and multi-region high availability.

The notes serve as an essential resource for developers and architects seeking to optimize performance, manage cost, and ensure data integrity in DynamoDB environments.

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/AWS%20DynamoDB%20Comprehensive%20Notes_dmun_20251020.md)

===========================


# **Edge Appliances: The New Tier-0 Battlefield**

### **The Problem:**
Recent cyber breaches underline the importance of edge appliances in cybersecurity. These devices form the first line of defense against external threats. If compromised, they can allow attackers to infiltrate networks, steal data, and deploy ransomware.

### **The Solution:**
Treat internet-facing edges as Tier-0 infrastructure: inherently hostile, isolated from internal management, patched immediately, and equipped with independent telemetry.

Learn more about the three phrases:
1. **Prevent**: Fortify the Edge Before It’s Tested
2. **Detect**: Assume the Box Can Lie
3. **Response**: The 72-Hour Containment Cycle

Modern defense hinges on treating the perimeter as an adversarial zone, shifting the engagement terms in your favor.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Edge%20Appliances%20-%20The%20New%20Tier-0%20Battlefield%2020251018_dmun.pdf)

===========================


# **CVE-2025-24257 iOS Integer Underflow Vulnerability: Educational Lab**

## Overview
This lab demonstrates CVE-2025-24257, an integer underflow vulnerability in Apple's IOGPUFamily kernel driver. We'll reproduce the core issue in safe userland C code, then learn to detect it through fuzzing.

**Learning Objectives:**
- Understand integer underflow vulnerabilities
- Learn safe input validation patterns
- Practice coverage-guided fuzzing with AFL++
- Apply secure coding principles

This lab takes technical reference from an article titled "Depicting an iOS Vulnerability" by Tomi Tokics, @tomitokics, from Dataflow Forensics & Ben Sparkes, @iBSparkes, from Dataflow Security. Credits to them. 
https://blog.dfsec.com/ios/2025/10/14/Depicting-an-iOS-Vulnerability/

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/CVE-2025-24257%20iOS%20Integer%20Underflow%20Vulnerability%20Edu%20Lab_dmun.md)

===========================


# **Git & GitHub Automation: From Zero to CI/CD in 2 Hours**

### **The Problem:**
Companies lose $1.2 trillion annually to poor software quality, with 23% of production bugs preventable through automated testing. A startup lost $10,000 in one night because untested code reached production—a 15-line automation workflow would have prevented it entirely.

### **The Solution:**
A comprehensive but intensive 2-hour course with 70% hands-on practice hope to transforms beginners into competent DevOps practitioners. Students build a real, working CI/CD pipeline that automatically tests code, prevents bugs, and enables confident deployment. 

* **Module 1:** Git Essentials for Automation (25 min)
* **Module 2:** GitHub Actions Fundamentals (40 min)
* **Module 3:** Build Your First CI Pipeline (30 min)
* **Module 4:** Troubleshooting & Debugging (10 min)
* **Module 5:** Next Steps & Resources (5 min)

### **Target Audience:**
* The course serves individual developers, corporate training programs, and educational institutions globally. With unlimited scalability (digital, self-paced), it democratizes access to career-transforming DevOps knowledge.

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Git_GitHub_Automation_Textbook_v4.md)

===========================


# **C Secure Coding & Fuzzing Lecture Lab: Samsung QuramSoft CVE-2025-21043 (DNG Parser Bug)**

**CVE-2025-21043** was a critical vulnerability discovered in Samsung's closed-source library `libimagecodec.quram.so`. It affected the **DNG (Digital Negative)** image parser, which handles "opcode lists" inside raw images. The vulnerability allowed **remote code execution**: just receiving a malicious DNG image could compromise a device.

This lab demonstrates how small input-validation mistakes in C lead to memory corruption and remote code execution in real products. Using a compact, educational "look-alike" of Samsung's QuramSoft DNG opcode parser, students practice building, fuzzing, and triaging a heap out-of-bounds write. A fixed version models proper defenses. This lab integrates forensic-level analysis of the actual vulnerability, production detection strategies, and real-world attack campaign context.

This lab takes technical reference from reseachers listed below. Credits to them:
- **@__suto (qriousec)**: Vulnerability analysis and decompilation
- **Matt Suiche**: ELEGANTBOUNCER detection framework and forensic research

📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/C_Secure%20Coding_%26_Fuzzing%20Lab_Samsung_CVE-2025-21043_%28DNG_Parser_Bug%29.md)

===========================


# **The Kubernetes Guidebook: Mastering Cloud-Native Orchestration From Fundamentals to Production** 

## **A Practical Journey from Core Concepts to Production Excellence**

This guidebook is designed not just to explain what Kubernetes is, but why it works the way it does, how to effectively apply it in real-world scenarios, and how to troubleshoot when things inevitably go wrong. We focus on building a strong mental model, emphasizing practical hands-on experience, and adhering to best practices for a resilient, production-ready environment.

### **Target Audience:**
* **Developers:** Who need to deploy, scale, and troubleshoot their applications on Kubernetes.  
* **DevOps Engineers:** Responsible for building and maintaining Kubernetes infrastructure and CI/CD pipelines.  
* **System Administrators:** Transitioning to cloud-native environments and managing Kubernetes clusters.  
* **Solution Architects:** Designing robust and scalable containerized solutions.

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/The%20Kubernetes%20Guidebook%20-%20Mastering%20Cloud-Native%20Orchestration%20From%20Fundamentals%20to%20Production.pdf) · 📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/The%20Kubernetes%20Guidebook%20-%20Mastering%20Cloud-Native%20Orchestration%20From%20Fundamentals%20to%20Production.md)

===========================


# **Technical Paper: Cloud Observability Stack with Agentic AI**

## **Today's cloud applications are complex, and traditional monitoring methods can't keep up. This leads to fragmented data, alert overload, and lost productivity for teams. we need more than just a dashboard, we need true observability to understand system behavior and fix problems fast.** 

This guidebook is designed not just to explain what a unified observability platform is, one that's a scalable and cost-effective alternative to expensive proprietary tools. It integrates metrics, logs, and traces into a single control plane using leading open-source technologies like Grafana, Loki, Tempo, and Mimir.

But what will truly sets us apart is Agentic AI. It's not a basic chatbot; it's an intelligent co-pilot that can reason through telemetry data, create investigative plans, and provide synthesized root cause analysis with clear remediation recommendations.

For Site Reliability Engineering (SRE), DevOps, and platform teams, this means:

i. Natural Language Queries: Simply ask, "Why is the checkout service slow?" and get a detailed answer, not just raw data.
ii. Proactive Operations: Agentic AI detects anomalies and anticipates outages before they happen.
iii. Faster Recovery: Our platform dramatically reduces Mean Time to Recovery (MTTR), freeing your teams from endless operational burdens.

Observability has become a strategic advantage, transforming IT team from reactive to proactive and paving the way for autonomous, self-healing systems.

### **Target Audience:** 
* **Site Reliability Engineering (SRE), DevOps, and platform teams.**

📄 [PDF](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Cloud%20Observability%20Stack%20with%20Agentic%20AI%20Technical%20Paper%20v1.0_20250805_dmun.pdf) · 📝 [Markdown](https://github.com/douglasmun/Douglas-Guidebook/blob/main/Cloud%20Observability%20Stack%20with%20Agentic%20AI%20Technical%20Paper.md)


