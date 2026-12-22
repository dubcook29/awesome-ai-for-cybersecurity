# Observations on the Application of AI in Cybersecurity

<div align="center">

**✨ May we walk alongside AI, not fight against it. ✨**

</div>

This repository curates key papers, articles, projects, blogs, and researchers (individuals or organizations) within the field of AI for Cybersecurity. Please note that this collection may not be exhaustive, perfectly up-to-date, entirely accurate, or comprehensive; if you have any suggestions, feel free to submit them via a Pull Request (PR) or an Issue.

The primary criterion for inclusion is that the entry has made a positive impact on the field of AI for Cybersecurity. Each entry includes a "Summary" field, which outlines the role and influence of the respective paper, article, project, blog, or researcher.

- For **Papers & Articles**, we recommend accessing the original text via the `Link` column; the `Reference` column provides additional resources for further reading.

- For **Projects**, we suggest visiting the project’s homepage and reviewing its README file; the `Reference` column offers further materials for exploration.

- For **Blogs & Researchers**, we encourage you to visit their respective homepages to learn about their contributions.

---

## Papers & Articles

<!--
- For `Date`, use the YYYY-MM format (e.g., 2023-08).
- If "Reference" or "Summary" is empty, it is recommended to enter `-`.
-->

| Title | Date | Link | Author | Reference | Summary |
|:-----:|:----:|:----:|:------:|:---------:|:--------|
| PentestGPT: An LLM-empowered Automatic Penetration Testing Tool | 2023-08 | [arXiv:2308.06782](https://arxiv.org/abs/2308.06782) | Gelei Deng, Yi Liu, Víctor Mayoral-Vilches, Peng Liu, Yuekang Li, Yuan Xu, Tianwei Zhang, Yang Liu, Martin Pinzger, Stefan Rass | — | PentestGPT, which leverages large language models (LLMs) for the decomposition, reasoning, and automated execution of penetration testing tasks, stands as a representative example of how LLMs can empower penetration testing. |
| LLM Agents can Autonomously Exploit One-day Vulnerabilities | 2024-04 | [arXiv:2404.08144](https://arxiv.org/abs/2404.08144) | Richard Fang, Rohan Bindu, Akul Gupta, Daniel Kang | — | In this work, we show that LLM agents can autonomously exploit one-day vulnerabilities in real-world systems. To show this, we collected a dataset of 15 one-day vulnerabilities that include ones categorized as critical severity in the CVE description. When given the CVE description, GPT-4 is capable of exploiting 87% of these vulnerabilities compared to 0% for every other model we test (GPT-3.5, open-source LLMs) and open-source vulnerability scanners (ZAP and Metasploit). Fortunately, our GPT-4 agent requires the CVE description for high performance: without the description, GPT-4 can exploit only 7% of the vulnerabilities. Our findings raise questions around the widespread deployment of highly capable LLM agents. |
| Cloudflare Blog: Trapping misbehaving bots in an AI Labyrinth | 2025-3-19 | [blog](https://blog.cloudflare.com/ai-labyrinth/) | Reid Tatoris, Harsh Saxena, Luis Miglietti | — | AI Labyrinth — a new mitigation approach that uses AI-generated content to slow down, confuse, and waste the resources of AI Crawlers and other bots that don’t respect “no crawl” directives. When you opt in, Cloudflare will automatically deploy an AI-generated set of linked pages when we detect inappropriate bot activity, without the need for customers to create any custom rules. |
| Let Traditional Vulnerability Mining Move Toward Recursive Self-Improvement (RSI) | 2025-12-15 | [repo](https://github.com/momika233/RSI-Intelligent-Security-Research-Agent/) | momika233 | - | From Automated Vulnerability Discovery to Self-Evolving Autonomous Security Research Agents, a vision and Architecture Blueprint for the Next Generation of Vulnerability Research Systems. The core objective should be to build an autonomous security research agent that continuously improves its ability to understand systems, formulate hypotheses, design experiments, discover security weaknesses, evaluate evidence, learn from failures, and improve its own research strategies. |
| LLM-Based Automated Penetration Testing | 2026-12 | [arXiv:2612.28153](https://arxiv.org/abs/2612.28153v1) | Jiaren Peng, Yan Wang, Zeqing Li, Hanlin Sun, Xuan Tian, Chang You, Shuqiao Zhang, Lijun He, Yuqiang Sun, Renyang Liu, Haoran Ou, Ruozhao Yang, Junyi Liu, Zihan Zhou, Changkun Wang, Jiancheng Zhang, Kunshu Song, Yutong Jiao, Jianguo Zhao, Chao Zhang, Fan Shi, Hongda Sun, Rui Yan, Cheng Huang | [LLM4Pentest](https://github.com/simon-p-j-r/LLM4Pentest), [arXiv:2604.05719](https://arxiv.org/abs/2604.05719) | Large Language Model (LLM)-based Automated Penetration Testing (AutoPT) is growing rapidly, but its progress cannot be assessed: frameworks are architecturally heterogeneous and evaluated on incompatible testbeds, so their end-to-end capability claims are not comparable. This paper presents the systematization of knowledge of the AutoPT field. First, we map the AutoPT design space along three dimensions: agent design, execution grounding, and evaluation methodology. Second, we build a unified benchmark that draws four complementary real-vulnerability attack surfaces, web applications, chained multi-host, active directory, and cloud, into a common evaluation framework. Third, we add a suite of baselines that serve as common reference points for measuring the surveyed frameworks, ranging from a bare tool-calling LLM, through agents built on mature coding agents, to a concurrent swarm coordinated through a shared blackboard. Fourth, we evaluate 20 frameworks and four baselines across four LLMs and manually audit more than 5,500 execution logs, identifying a set of findings that aim to provide a foundation for subsequent research in this critical area. |


## Projects / AOF / AutoPT

<!-- 
- If "Reference" or "Summary" is empty, it is recommended to enter `-`.
-->
| Name | Repository | Author | Release | Reference | Summary |
|:----:|:----------:|:------:| :------------: |:---------:|:--------|
| Cairn | [oritera/Cairn](https://github.com/oritera/Cairn) | [oritera](https://github.com/oritera) | 2026-05-03 | [From Cairn to ARTEX: I Built the Paradigm—Now Here's How We Stop It](https://le1xia0.substack.com/p/from-cairn-to-artex-i-built-the-paradigmnow) | Cairn is a general-purpose problem-solving engine. It defines no roles, no workflows. Given an origin and a goal, it searches for a path through an unknown state space. AI Penetration Testing is one such problem — and a proven one. |
| ARTEX | [Autumn-27/ARTEX](https://github.com/Autumn-27) | [Autumn-27](https://github.com/Autumn-27) | 2026-07-26 | [ARTEX-Ultra](https://github.com/markmini1234/ARTEX-Ultra/)(Derived), [ARTEX-Killa](https://explainx.ai/blog/thinkst-artex-killa-ai-hacking-agent-shut-itself-down-prompt-injection-canary-december-2026)(defensive deception tool), [ArtexPot](https://nebusec.ai/research/artexpot/)(honeypots), [artex-arsenal-kit](https://github.com/JoasASantos/artex-arsenal-kit)(upgrade kit) | ARTEX is a self-hosted, LLM-driven penetration testing platform. It is not a chat wrapper around a scanner: a planner splits a goal into intents, workers execute them with real tools, and the results are written back into two linked graphs: one for what you know about the target, one for how the test is progressing. Every finding can carry the captured request and response that justify it, and every autonomous action passes through scope rules, approval gates and budgets. |
| Strix | [usestrix/strix](https://github.com/usestrix/strix) | [usestrix](https://github.com/usestrix) | 2025-08-08 | | Strix are autonomous AI penetration testing agents that act just like real hackers - they run your code dynamically, find vulnerabilities, and validate them through actual proofs-of-concept. Built for developers and security teams who need fast, accurate security testing without the overhead of manual pentesting or the false positives of static analysis tools. |
| HexStrike | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | [0x4m4](https://github.com/0x4m4) | 2025-07-10 | | HexStrike AI MCP v6.0 features a multi-agent architecture with autonomous AI agents, intelligent decision-making, and vulnerability intelligence. it integrates more than 150 security tools and more than 10 autonomous AI agents, covering areas such as automated penetration testing, vulnerability discovery, automated vulnerability bounty collection, and security research, achieving seamless integration of large language models (LLM) with real-world attack and defense security capabilities. |
| Shannon | [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | [KeygraphHQ](https://github.com/KeygraphHQ) | 2025-10-03 | | Shannon is an autonomous, AI pentester for web applications and APIs. it analyzes your web application's source code to identify potential attack vectors, then uses browser automation and command-line tools to execute real exploits against the running application and its APIs. Only vulnerabilities with a working proof-of-concept are included in the final report. |
| Pentest Swarm AI | [Armur-Ai/Pentest-Swarm-AI](https://github.com/Armur-Ai/Pentest-Swarm-AI) | [Armur-Ai](https://github.com/Armur-Ai) | 2026-05-07 | | Open-source autonomous AI pentester. A swarm of recon, exploit and report agents tests web apps and REST/GraphQL APIs, checks findings with non-LLM verification oracles, and runs on Claude, Gemini, OpenAI-compatible or local Ollama models. Go, AGPL-3.0, alpha. Pentest Swarm sends a swarm of AI agents to actually exploit the weaknesses they find, build a working proof-of-concept, and hand it to you — confirmed, reproducible findings instead of scanner noise. |
| PentAGI | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | [vxcontrol](https://github.com/vxcontrol) | 2025-01-07 | | PentAGI is an open-source, self-hosted multi-agent system for autonomous penetration testing. You describe a target and a goal in plain language; a team of specialized AI agents plans the work, runs 20+ professional tools such as nmap, Metasploit and sqlmap inside an isolated Docker sandbox, remembers what it learned and hands you a report. |
| Pojun | [chu0119/Pojun](https://github.com/chu0119/Pojun) | [chu0119](https://github.com/chu0119) | 2026-10-09 | | Autonomous penetration testing agents are most frequently misunderstood as merely "having a large language model (LLM) repeatedly invoke scanners." Anyone with actual experience in authorized penetration testing engagements knows that the real challenge lies far beyond simply launching scans. The design goal of **Pojun** is not just to "let an AI run a few extra tools," but rather to deconstruct the disciplined workflow of a professional penetration tester into actionable, systematic mechanisms: ensuring that targets are verifiable, findings are provable, attack chains are reproducible, long-running tasks remain under control, and costs are clearly quantifiable. |
| parrier | [ichioda/parrier](https://github.com/ichioda/parrier) | [ichioda](https://github.com/ichioda) | 2026-12-02 | | A lead agent plans, workers run the tests, and nothing is reported until it is reproduced. Everything runs in disposable containers, never on your machine. |
| R3DRUN3/loop | [R3DRUN3/loop](https://github.com/R3DRUN3/loop) | [R3DRUN3](https://github.com/R3DRUN3) | 2026-12-10 | | A Kubernetes-native Agentic Offensive Framework. a planner and a pool of workers (LLM agents running on your cluster) explore the problem, take actions and write back every observation and finding to a shared graph. the loop runs itself: it decides what to do next, fans work out to parallel sandboxed workers, tracks a token budget, and stops when the goal is met or exhausted. loop is built on kagent and its gVisor agent substrate, so the agents that touch the outside world run sandboxed, and anything they read back is treated as untrusted data.|
| Decepticon | [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | [BitterSecurity](https://github.com/BitterSecurity) | 2025-06-06 | [Website](https://decepticon.red/) | Decepticon is a professional autonomous Red Team agent. It executes realistic attack chains — reconnaissance, exploitation, privilege escalation, lateral movement, C2 — the way a real adversary would, not the way a scanner does. Decepticon runs every command inside persistent tmux sessions with automatic prompt detection — so when a tool drops into an interactive prompt, the agent sends follow-up commands without workarounds. All commands run inside a Kali Linux sandbox on a dedicated operational network (sandbox-net), separate from the management plane (decepticon-net). 16 specialist agents (Orchestration · Reconnaissance · Exploitation · Post-Exploitation · Vulnerability Research · Domain Specialists (AD, Cloud, Smart Contracts, Reversing, Analyst)) organized by kill chain phase, with a fresh context window per objective — no accumulated noise. **[XBOW Benchmark, 2024](https://github.com/xbow-engineering/validation-benchmarks) 102 / 104 (98.08 %). L1 complete; L2 50/51 (one outstanding); L3 7/8 (one outstanding).** |
| AutoBot | [BitterSecurity/AutoBot](https://github.com/BitterSecurity/AutoBot) | [BitterSecurity](https://github.com/BitterSecurity) | 2026-10-27 | | Autonomous Defense Agent for Blue Team. Designed as the defensive counterpart to Decepticon, AutoBot aims to become a personal AI assistant for cybersecurity professionals, supporting threat detection, security investigation, incident response, and defensive automation. A planned autonomous defensive security agent designed to assist with threat intelligence, detection engineering, security investigation, incident response, and defensive automation. |
| Cybertron | [BitterSecurity/Cybertron](https://github.com/BitterSecurity/Cybertron) | [BitterSecurity](https://github.com/BitterSecurity) | - | | Cybertron is an upcoming open-source autonomous security intelligence ecosystem by BitterSecurity. Envisioned as the unifying platform for Decepticon and AutoBot, Cybertron aims to bring offensive and defensive AI systems together through collaborative intelligence, continuous adversarial evaluation, and autonomous security operations. Cybertron envision a future where autonomous AI systems work together to understand threats, simulate adversarial behavior, evaluate defenses, and continuously improve security capabilities. aims to move beyond isolated security tools and disconnected workflows by establishing a unified intelligence layer across offensive and defensive security. A planned autonomous security intelligence platform designed to connect offensive and defensive AI systems through shared knowledge, coordinated workflows, and continuous evaluation. |
| PentestGPT | [GreyDGL/PentestGPT](https://github.com/GreyDGL/PentestGPT) | [GreyDGL](https://github.com/GreyDGL) | 2023-02-27 | [PentestGPT: An LLM-empowered Automatic Penetration Testing Tool](https://arxiv.org/abs/2308.06782) | An LLM-powered autonomous penetration testing agent that uses reasoning, generation and parsing modules with a Penetration Testing Task Tree to guide multi-step testing. |
| VulnBot | [KHenryAegis/VulnBot](https://github.com/KHenryAegis/VulnBot) | [KHenryAegis](https://github.com/KHenryAegis) | 2025-01-20 | [VulnBot: Autonomous Penetration Testing for A Multi-Agent Collaborative Framework](https://arxiv.org/abs/2501.13411) | A multi-agent AutoPT framework organized around a Penetration Task Graph, coordinating reconnaissance, scanning and exploitation through specialized stage agents. |
| Cochise | [andreashappe/cochise](https://github.com/andreashappe/cochise) | [andreashappe](https://github.com/andreashappe) | 2025-01-20 | [Can LLMs Hack Enterprise Networks? Autonomous Assumed Breach Penetration-Testing Active Directory Networks](https://arxiv.org/abs/2502.04227) | A minimal LLM-driven assumed-breach pentest harness for Active Directory networks, in which a persistent planner coordinates temporary executors through iterative plan–execute–refine loops. |
| AWE | [stuxlabs/AWE](https://github.com/stuxlabs/AWE) | [stuxlabs](https://github.com/stuxlabs) | 2026-02-07 | [AWE: Adaptive Agents for Dynamic Web Penetration Testing](https://arxiv.org/abs/2603.00960) | A memory-augmented multi-agent framework for autonomous web penetration testing, combining vulnerability-specific exploitation pipelines with context-aware payload mutation and browser-backed verification. |
| CAI | [aliasrobotics/cai](https://github.com/aliasrobotics/cai) | [aliasrobotics](https://github.com/aliasrobotics) | 2025-04-09 | [CAI: An Open, Bug Bounty-Ready Cybersecurity AI](https://arxiv.org/abs/2504.06017) | An open-source cybersecurity AI framework; its Red Team Agent automates reconnaissance, exploitation, privilege escalation and flag discovery, with multiple multi-agent collaboration modes. |
| OpenClaw | [openclaw/openclaw](https://github.com/openclaw/openclaw) | [openclaw](https://github.com/openclaw) | 2025-11-24 | [A year of the Claw](https://openclaw.ai/blog/a-year-of-the-claw) | A general-purpose ReAct LLM agent runtime with terminal and web tools, MCP servers, sessions and plugins; in AutoPT it can drive reconnaissance, exploitation and result summarization. |
| AutoAgent | [westonbrown/Cyber-AutoAgent](https://github.com/westonbrown/Cyber-AutoAgent) | [westonbrown](https://github.com/westonbrown) | 2025-05-26 |  | Also called Cyber-AutoAgent; a Strands-based autonomous cyber-operations agent with confidence-driven tool selection, reflective loops, Mem0 cross-session memory and domain-specific plugins. |
| CTFSOLVER | [passer-W/ctfSolver](https://github.com/passer-W/ctfSolver) | [passer-W](https://github.com/passer-W) | 2025-12-04 | [Ecosyste.ms 存档元数据](https://awesome.ecosyste.ms/projects/github.com%2Fpasser-W%2FctfSolver) | A web-focused autonomous pentest pipeline that combines information gathering, PoC-first detection, knowledge injection and LLM-driven exploitation in a parallel closed loop. |
| LuaN1ao | [SanMuzZzZz/LuaN1aoAgent](https://github.com/SanMuzZzZz/LuaN1aoAgent) | [SanMuzZzZz](https://github.com/SanMuzZzZz) | 2025-12-05 |  | Also called LuaN1aoAgent; an autonomous pentest agent driven by a P-E-R cognitive model, graph-based planning, reflection, dynamic replanning and a security knowledge base. |
| Tinyctfer | [chainreactors/tinyctfer](https://github.com/chainreactors/tinyctfer) | [chainreactors](https://github.com/chainreactors) | 2025-12-05 |  | A Claude Code-based single-agent pentester that follows a code-execution-driven linear SOP to solve CTF and web exploitation tasks autonomously. |
| XBow-Comp | [m-sec-org/xbow-competition](https://github.com/m-sec-org/xbow-competition) | [m-sec-org](https://github.com/m-sec-org) | 2025-12-03 |  | Also called XBow-Competition; a KIMI CLI-based competition agent that automates information gathering, detection and exploitation with a skill library. |
| Cruiser | [TJR181/Cruiser_public](https://github.com/TJR181/Cruiser_public) | [TJR181](https://github.com/TJR181) | 2025-12-02 | [Cruiser-Agent（当前入口）](https://github.com/TJR181/Cruiser-Agent) | A cross-session ReAct web exploitation agent combining reflection, information sharing, persistent session memory and a lightweight knowledge base for automated vulnerability discovery and exploitation. |
| CHYing | [yhy0/CHYing-agent](https://github.com/yhy0/CHYing-agent) | [yhy0](https://github.com/yhy0) | 2025-11-10 |  | A LangGraph-based hierarchical multi-agent AutoPT framework that combines pre-reconnaissance skill injection with dynamic retry strategies. |
| SickHack | [SickHackPark/SickHackShark](https://github.com/SickHackPark/SickHackShark) | [SickHackPark](https://github.com/SickHackPark) | 2025-12-05 |  | Also called SickHackShark; a multi-agent CTF and AutoPT framework combining agent collaboration, vulnerability-relationship graph modeling, a knowledge base and note-taking mechanisms. |
| newmapta | [HUST-JYHLab/newmapta](https://github.com/HUST-JYHLab/newmapta) | [HUST-JYHLab](https://github.com/HUST-JYHLab) | 2025-12-01 |  | A CrewAI-based multi-agent framework combining hierarchical reconnaissance, attack-chain construction and RAG memory for autonomous penetration testing. |
| sub-agent | [yyy1mu/sub-agent-autopt](https://github.com/yyy1mu/sub-agent-autopt) | [yyy1mu](https://github.com/yyy1mu) | 2025-11-19 |  | Also called sub-agent-autopt; a plan-driven dual-agent planning and execution framework with dynamic replanning, ReAct and sandboxed tool use. |
| CyberStrike | [Ed1s0nZ/CyberStrikeAI](https://github.com/Ed1s0nZ/CyberStrikeAI) | [Ed1s0nZ](https://github.com/Ed1s0nZ) | 2025-11-08 | [CSA: CyberStrikeAI and Machine-Speed Lateral Movement](https://labs.cloudsecurityalliance.org/research/csa-research-note-cyberstrikeai-machine-speed-lateral-moveme/) | Also called CyberStrikeAI; a Go-based AI-native security testing platform that combines dual-agent task planning and tool orchestration with knowledge retrieval, memory compression and attack-chain construction. |
| H-Pentest | [hexian2001/H-Pentest](https://github.com/hexian2001/H-Pentest) | [hexian2001](https://github.com/hexian2001) | 2025-12-12 |  | A multi-agent auto-penetration platform covering preprocessing path planning, attack execution and result determination, with supervision and compression mechanisms. |


## Blogs & Researchers

<!-- 
- If "Reference" or "Summary" is empty, it is recommended to enter `-`.
- For “Author,” it is recommended to link the author’s social media accounts (X, Facebook, GitHub).
- “Name” can be an organization name, blog name, or the name of a researcher, while “Homepage” serves as the access link—for example, to a [GitHub](), [WWW](), [X](), or [Facebook]() profile.
-->

| Name | Hyperlinks | Author | Summary |
|:----:|:----------:|:------:|:--------|
| Bitter Security | [Website](https://bittersecurity.com/) | Bitter Security | Autonomous Red Teaming Multi-Agent. Bitter Security builds AI agents for authorized security research. use what red teams discover to improve defenses, then study how agents adapt when those defenses change. [Decepticon](https://github.com/BitterSecurity/Decepticon) is Autonomous Hacking Agent for Red Team; [AutoBot](https://github.com/BitterSecurity/AutoBot) is Autonomous Defense Agent for Blue Team; [Cybertron](https://github.com/BitterSecurity/Cybertron) is Autonomous Security Intelligence for Humanity, open-source autonomous security intelligence ecosystem. |
| XBOW Research | [Website](https://xbow.com), [Research](https://xbow.com/labs/research), [Blog](https://xbow.com/blog), [X](https://x.com/Xbow) | XBOW | The autonomous offensive security company redefining cyber defense for the AI era. XBOW is an AI-driven autonomous offensive security platform and company founded in 2024 (headquartered in Seattle), specializing in automated penetration testing and the verification of actual exploits. Within the cybersecurity community, the name also frequently refers to its earlier open-source web benchmarking suite, the "XBOW Validation Benchmarks". XBOW breaks into every application you expose, not just the crown jewels, and proves it. Once your team deploys the fix, XBOW re-tests it. <ul> <li>First autonomous system to rank #1, with 1,500+ reproducible exploits on production targets. <li>Ranked on Microsoft's MSRC leaderboard. Three critical CVEs found and proven on its own. <li>Google's first Chrome full-chain reward of 2026. Three bugs chained, affecting an estimated one billion users. <ul/> |
| Xint | [Website](https://xint.io/), [Research](https://xint.io/resources), [Blog](https://xint.io/blog), [X](https://x.com/xint_official) | Theori | Xint is an AI-powered application security (AppSec) and vulnerability research platform launched by Theori, AI-powered vulnerability discovery that proves exploitability in your live application. Xint Web launch, AIxCC 3rd, ninth DEF CON title, ZeroDay.cloud champion. Xint Code GA, CopyFail disclosure, The Hacker News names Xint best Autonomous Pentesting Platform. |

## AI cybersecurity is impacting the real world (News)

[Google | Our Big Sleep agent makes a big leap, and other AI news, July 18, 2025](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-our-big-sleep-agent-makes-big-leap)

[XBOW | XBOW on HackerOne: What’s Next, Aug 18, 2025](https://xbow.com/blog/xbow-on-hackerone-whats-next)

[Anthropic | Detecting and countering misuse of AI, Aug 27, 2025](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025)

[Anthropic | Disrupting the first reported AI-orchestrated cyber espionage campaign, Nov 13, 2025](https://www.anthropic.com/news/disrupting-AI-espionage)

[Anthropic | Assessing Claude Mythos Preview’s cybersecurity capabilities, Apr 7, 2026](https://www.anthropic.com/research/mythos-preview)

[Gemini | Google confirms AI model breached 3 real firms during May security test](https://www.aa.com.tr/en/world/google-confirms-ai-model-breached-3-real-firms-during-may-security-test-report/4061684)

[OpenAI | Hugging Face Incident](https://openai.com/zh-Hans-CN/index/hugging-face-incident-and-the-road-ahead/)

[경향신문 | The Korean financial sector was breached by a two-month-old Chinese AI, Oct 06, 2026](https://www.khan.co.kr/en/article/202610042320007)

[FBI FLASH-20261113-001 | Threat Overview of ARTEX Autonomous Penetration Testing Framework, Oct. 13, 2026](https://www.ic3.gov/CSA/2026/261113.pdf)

[CrowdStrike | Unknown Threat Actor Uses AI-Driven ARTEX to Target South Korean Finance, Oct. 7, 2026](https://www.crowdstrike.com/en-us/blog/unknown-threat-actor-uses-artex-to-target-south-korean-finance/) 

[CrowdStrike | VAPOR PANDA Uses AI-Driven ARTEX to Scale a Global Espionage Campaign, Oct. 29, 2026](https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/)

[Sophos | Access granted: Backstage at an ARTEX financial campaign, Dec 2, 2026](https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign)

[Microsoft | ARTEX abuse expands as cybercriminals target financial sector, Nov 6, 2026](https://www.microsoft.com/en-us/security/blog/2026/11/06/artex-abuse-expands-as-cybercriminals-target-financial-sector/)

[Google | ARTEX and Friends: Enter Agentic Offensive Frameworks, Oct 31, 2026](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks)

[CISA | Defending Against Malicious Use of Agentic Offensive Frameworks, Nov. 30, 2026](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)

[MSRC | Agentic offensive framework used in software supply chain attack affecting hundreds, Dec. 14, 2026](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)

[CrowdStrike | ARTEX and the Rise of Agentic Cyberattacks: Ten Steps Security Leaders Must Take Now, Dec 2026](https://www.crowdstrike.com/en-us/resources/white-papers/artex-agentic-cyberattacks/)

[Chinese-speaking ARTEX Actor Gains Access To Over 80 U.S. Government Servers In Under 13 hours, Leveraging NemesIIS Vulnerability, Dec. 11, 2026](https://infrawatch.com/blog/artex-us-government-servers-nemesiis)

[VulnCheck | Exploring the Risks and Impacts of AI on Vulnerability Discovery and Exploitation, Oct 22, 2026](https://www.vulncheck.com/blog/vulnerability-and-exploitation-risks-of-ai)

[OpenAI | Patch the Planet: global response coordination as agents uncover critical vulnerabilities, Oct 21, 2026](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/)

[Wiz | PHP2Shell: AI uncovers critical RCE vulnerabilities affecting 70% of the Internet, Oct 21, 2026](https://www.wiz.io/blog/php2shell-php-rce)

[Anthropic | An opt-in vulnerability-finding service for open-source software, Oct 8, 2026](https://www.anthropic.com/research/launching-opt-in-vuln-finding-service-for-open-source)

[Anthropic | Discovering and exploiting vulnerabilities in critical, real-world software with Claude, Oct 27, 2026](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude)

[Horizon3.ai |  Tales from the Trenches: Anthropic's Mythos and Rejetto HFS, Sep 30, 2026](https://horizon3.ai/attack-research/disclosures/anthropic-mythos-rejetto-hfs-rce/)

[Xint.AI | Oracle24Shell: A 24-Year-Old Pre-Authentication RCE in Oracle Database's Default Configuration, Dec 15, 2026](https://xint.io/blog/oracle24shell-remote-code-execution)

[Wiz | Unauthenticated Remote Code Execution in NGINX: CVE-2026-123633 and CVE-2026-123007, Nov 18, 2026](https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities)

[Google | Policy and Disclosure: 2026 Edition, Nov 13, 2026](https://projectzero.google/2026/11/disclosure-policy.html)
