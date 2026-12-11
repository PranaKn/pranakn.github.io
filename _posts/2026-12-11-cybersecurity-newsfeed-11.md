---
title: "Cybersecurity Newsfeed - 10/12/26"
date: 2026-12-10 21:18:00 -0300
categories: [News]
permalink: /posts/news-10-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-10.png
  alt: Cybersecurity Newsfeed - 10/12/26
---

# Cybersecurity Newsfeed

## 📅 10/12/26

## 🛡️ Vulnerabilities

  - **CISA Adds Four Flaws to KEV Catalog**: CISA added four actively exploited flaws to its Known Exploited Vulnerabilities catalog: Palo Alto PAN-OS improper cryptographic signature verification (CVE-2026-0342), Microsoft Windows IIS path equivalence bypass (CVE-2026-105519), JetBrains TeamCity authorization bypass (CVE-2026-136858), and Fortinet FortiManager/FortiAnalyzer improper authentication (CVE-2026-147577). Federal agencies must remediate all four by mandated deadlines. [More info](https://www.cisa.gov/news-events/alerts/2026/12/10/cisa-adds-four-known-exploited-vulnerabilities-catalog)

  - **CISA Urges Immediate Patching for Critical ASP.NET Flaw (CVE-2026-142748)**: CISA issued an emergency alert urging organizations to immediately patch CVE-2026-142748 ("NemesIIS"), a critical unauthenticated code-injection flaw in ASP.NET on .NET Framework hosted on IIS. Organizations must apply Microsoft's December 8 updates, rotate ASP.NET machine keys, and monitor logs for exploitation. [More info](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching)

  - **Microsoft Emergency Patch for IIS Zero-Day (CVE-2026-105519)**: Microsoft released out-of-band security updates for CVE-2026-105519, an actively exploited path-equivalence vulnerability in Windows IIS. Affecting applications using ASP.NET Forms authentication and configuration-based access restrictions, the bug enables unauthenticated access bypass, information disclosure, or remote code execution, requiring an immediate patch and system reboot. [More info](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)

  - **Critical Microsoft "NemesIIS" Flaw Widely Exploited (CVE-2026-142748)**: Threat actors are broadly exploiting CVE-2026-142748 ("NemesIIS"), a CVSS 9.8 unauthenticated remote code execution vulnerability in ASP.NET's dynamic compilation pipeline. Discovered with AI assistance, the flaw allows remote attackers to execute arbitrary commands via crafted HTTP requests, prompting active deployment of webshells and credential harvesters. [More info](https://hackread.com/hackers-exploit-nemesiis-flaw-breach-microsoft-iis-servers/) | [More info](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html) | [More info](https://www.bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks/) | [More info](https://thehackernews.com/2026/12/critical-microsoft-aspnet-flaw-enables.html)

  - **IIS2Bleed Chains Windows Memory Leak into RCE (CVE-2026-145705)**: Security researchers demonstrated "IIS2Bleed," chaining a 7.5-rated Windows HTTP.sys heap memory disclosure flaw (CVE-2026-145705) into unauthenticated remote code execution. Under default IIS configurations, attackers can extract sensitive ASP.NET `machineKey` values from leaked memory in under a second to achieve full server compromise. [More info](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)

  - **Palo Alto Networks PAN-OS SAML Flaw Actively Targeted (CVE-2026-0342)**: Palo Alto Networks warned that attackers are actively targeting CVE-2026-0342, a CVSS 8.3 SAML cryptographic signature verification flaw in PAN-OS. Unauthenticated remote attackers can send crafted SAML responses to force firewalls into maintenance mode (DoS) or issue unauthorized internal requests; administrators should apply hotfixes immediately. [More info](https://www.bleepingcomputer.com/news/security/new-palo-alto-networks-pan-os-flaw-actively-targeted-in-attacks/)

  - **Attackers Target Ivanti ITSM One Day After Patch (CVE-2026-126124)**: Threat actors began scanning and exploiting CVE-2026-126124, a maximum-severity (CVSS 10.0) insecure deserialization flaw in Ivanti IT Service Management (ITSM), just 24 hours after patch release. On-premises deployments running versions 2025.3 through 2026.2 require the newly released security patch to prevent unauthenticated remote code execution. [More info](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)

  - **Apache Patches Critical HTTP/2 RCE Flaw (CVE-2026-137827)**: The Apache Software Foundation released HTTP Server 2.4.72 to remediate 14 vulnerabilities, including CVE-2026-137827, a critical memory corruption bug in `mod_http2`. Affecting versions 2.4.17 through 2.4.71 when both HTTP/2 and reverse DNS lookups are enabled, the flaw can trigger process crashes or remote code execution. [More info](https://thehackernews.com/2026/12/apache-patches-critical-http2-flaw-that.html)

  - **Unpatched Code Execution Flaws in `orjson` Python Library**: Researchers disclosed multiple unpatched memory corruption and key-substitution flaws (including CVE-2026-111182, CVE-2026-111186, and CVE-2026-111189) in `orjson`, a Python JSON library averaging 238 million monthly downloads. Affecting versions through 3.13.0, the bugs risk remote code execution when parsing untrusted data, requiring developers to migrate to alternative libraries. [More info](https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html)

  - **Microsoft Patches Record 1,329 Security Flaws**: Microsoft's December 2026 Patch Tuesday addressed a record-breaking 1,329 CVEs in a single month, surpassing its previous full-year record. The release remediates critical vulnerabilities across Windows, Exchange Server (CVE-2026-145693), Entra Connect Sync (CVE-2026-20961), and .NET Framework alongside actively exploited zero-days. [More info](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html)

## 🎯 Adversaries

  - **TurnTag ICS Malware Targets U.S. Water Utilities**: A newly discovered industrial control systems (ICS) malware dubbed "TurnTag" has been deployed in cyberattacks against U.S. water utilities. The malware directly interacts with and alters operational settings and values inside Rockwell Automation CompactLogix and ControlLogix programmable logic controllers, posing physical disruption risks to critical water infrastructure. [More info](https://www.bleepingcomputer.com/news/security/new-turntag-ics-malware-changed-settings-in-attacks-on-water-utilities/)

  - **Russia-Linked "Caspian Raven" Targets 36 Entities**: Check Point Research exposed "Caspian Raven," a Russian state-aligned threat actor active since October 2026 conducting cyber espionage against 36 energy, defense, government, and aviation organizations across Central Asia and the Caucasus. The group maintains persistent access using reverse SSH tunnels, Windows Cloudflare Tunnels, and internal SMB scanning. [More info](https://thehackernews.com/2026/12/russia-linked-caspian-raven-hackers.html)

  - **Hackers Weaponize OpenCode AI Coding Agent via Fake CAPTCHAs**: Attackers are flooding GitHub with over 200 fake repositories impersonating popular Windows software to lure users onto malicious pages featuring fake CAPTCHAs. Victims are tricked into executing PowerShell commands disguised as emergency system backups, deploying the legitimate OpenCode AI coding agent as an automated data-theft tool. [More info](https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html)

  - **Fake Customer Complaints Deliver PureHVNC Malware**: Threat actors are targeting businesses with phishing emails disguised as urgent customer complaints containing fraudulent Google Drive links. Executing the downloaded payload installs the PureHVNC remote access trojan, granting attackers covert hidden-desktop control over compromised Windows endpoints to steal credentials and deploy secondary payloads. [More info](https://hackread.com/hackers-pose-customers-emails-purehvnc-malware/)

  - **ThreatsDay Roundup: NVIDIA QuantumRift RCE & AI Malware**: Weekly intelligence highlights include "QuantumRift," a patched zero-click RCE flaw in NVIDIA CUDA-Quantum; the return of the Mélofée Linux backdoor; StormStealer hiding payloads via MP4 steganography; Emperador using a signed SystemKiller BYOVD driver to disable EDR; and Neural Override, a Python RAT featuring an AI-powered attack autopilot. [More info](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html)

## 💥 Breaches & Leaks

  - **Exposed Ransomware Server Reveals 238 Compromised FortiGate Firewalls**: Security researchers discovered an exposed ransomware staging server containing data from 238 compromised Fortinet FortiGate firewalls across 27 countries. Threat actors leveraged the breached perimeter appliances to harvest credentials and establish initial access into corporate networks for downstream ransomware deployment. [More info](https://www.bleepingcomputer.com/news/security/exposed-ransomware-server-reveals-238-compromised-fortigate-firewalls/)

  - **ShinyHunters FBI Breach Exposes Data of Over 100,000 People**: The FBI notified Congress that a September cyberattack by the ShinyHunters extortion group compromised the personal data of at least 100,000 individuals, including judges and White House staff, warning the true total is likely significantly higher. Lawmakers have demanded an official investigation and testimony from the FBI director. [More info](https://www.bleepingcomputer.com/news/security/shinyhunters-fbi-breach-exposed-sensitive-data-of-at-least-100-000-people/)

  - **Nestlé Confirms Cyberattack Impacting Customer and Partner Data**: Food and beverage giant Nestlé confirmed a security breach following ransom demands from extortion groups Emperador and The CABAL, who claimed to have stolen 51 GB of data and nearly one million Entra ID records. Nestlé confirmed data theft affecting employees, consumers, and partners, urging vigilance against targeted phishing. [More info](https://www.bleepingcomputer.com/news/security/nestl-confirms-cyberattack-impacting-customer-partner-data/)

## 📈 Trends

  - **ARTEX Agentic Frameworks Shift Defense to Response Velocity**: Palo Alto Networks Unit 42 warns that autonomous, agentic offensive frameworks like ARTEX execute credential theft, lateral movement, and data exfiltration at machine speed. Because AI eliminates human labor bottlenecks and makes every organization a viable target, defenders must replace manual patching with automated, velocity-driven remediation and behavioral detection. [More info](https://www.paloaltonetworks.com/blog/2026/12/the-artex-wake-up-call-why-response-speed-is-cybersecuritys-new-metric/)

  - **Anthropic Restricts Cryptanalysis as Microsoft Urges AI Regulation**: Anthropic updated Claude's usage policies to prohibit using the AI model to discover novel methods for breaking widely used encryption. Simultaneously, Microsoft urged Congress to mandate government safety testing and international incident-response frameworks for frontier AI models to prevent accelerated cryptographic and critical infrastructure threats. [More info](https://www.malwarebytes.com/blog/ai/2026/12/anthropic-reins-in-claude-as-microsoft-urges-congress-to-head-off-ai-doomsday)

  - **Living-Off-The-Land Binaries Appear in 84% of Attacks**: Bitdefender and Cyentia Institute research analyzing 700,000 incidents reveals that attackers abuse legitimate built-in utilities like PowerShell in 84% of intrusions. Security teams must rely on behavioral context rather than static blocking to distinguish malicious living-off-the-land execution from routine IT administration without disrupting operations. [More info](https://thehackernews.com/2026/12/the-hackers-toolkit-is-already-on-your.html)

  - **Proactive Threat Hunting with Wazuh Counteracts Stealth**: As attackers increasingly bypass signature detection using stolen cloud credentials and legitimate tools, open-source XDR/SIEM platform Wazuh highlights hypothesis- and anomaly-driven threat hunting. Correlating endpoint and cloud telemetry enables defenders to uncover compromised AWS access keys, unauthorized Linux eBPF programs, and Windows persistence techniques. [More info](https://www.bleepingcomputer.com/news/security/threat-hunting-with-wazuh-finding-threats-that-evade-detection/)

  - **Insignary Launches Clarity RX for Runtime Exposure**: Insignary introduced Clarity RX, an add-on module for its binary software composition analysis platform supporting Linux and Windows servers. The tool identifies vulnerable software components actively running in production and correlates internet reachability with CISA KEV status and EPSS scores to prioritize high-risk remediation. [More info](https://hackread.com/insignary-launches-clarity-rx-to-show-which-vulnerable-software-is-running-and-exposed/)

## 📚 Others

  - **OpenWrt Shrinks Security Support Window**: OpenWrt, the open-source Linux firmware project for wireless routers, announced a reduction in its official security support window, citing resource constraints among its small, part-time maintainer team. The project is exploring a long-term support model similar to Debian LTS to sustainably manage ongoing vulnerability patching. [More info](https://www.theregister.com/security/2026/12/09/openwrt-shrinks-security-support-window-citing-its-small-and-part-time-team/5315472)

  - **Microsoft Fixes Windows Update Printing and Boot Issues**: Microsoft released emergency fixes resolving printing failures, SQL Server performance degradation, and Windows 11 boot loops triggered by recent October and November 2026 cumulative security updates. Administrators experiencing device instability after applying recent monthly patches are advised to deploy the corrective updates. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-printing-issues-caused-by-november-windows-security-updates/)

  - **ChatGPT Web and Codex Experience Elevated Outages**: OpenAI reported widespread service disruptions affecting ChatGPT web conversations, Projects, GPTs, file downloads, and Codex Web. The company identified the root cause of the elevated error rates across six ChatGPT components and began rolling out a mitigation fix to restore normal service. [More info](https://www.bleepingcomputer.com/news/artificial-intelligence/chatgpt-web-and-codex-are-experiencing-outages-openai-is-rolling-out-a-fix/)

  - **Best Practices for Protecting Investment Accounts from Cyber Theft**: Security guidance outlines critical defenses for brokerage and cryptocurrency accounts against phishing and SIM-swapping attacks. Recommendations include bookmarking official URLs, replacing SMS two-factor authentication with hardware passkeys or authenticator apps, enabling carrier port-out PINs, and storing cryptocurrency recovery phrases offline in cold wallets. [More info](https://hackread.com/how-to-protect-investment-accounts-cyber-theft/)

  - **Motion Design as the Baseline for Modern Brand Storytelling**: Editorial analysis highlights how purposeful motion design has replaced static imagery as the standard for digital brand storytelling. Integrated creative workflows enable lean marketing teams to produce cohesive animated assets across web and social channels without heavy post-production bottlenecks. [More info](https://hackread.com/motion-baseline-language-modern-brand-storytelling/)

---

[⬅ Back to Archive](https://pranakn.github.io)
