---
title: "Cybersecurity Newsfeed - 09/12/26"
date: 2026-12-08 21:30:00 -0300
categories: [News]
permalink: /posts/news-09-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-09.png
  alt: Cybersecurity Newsfeed - 09/12/26
---

# Cybersecurity Newsfeed

## 📅 09/12/26

## 🛡️ Vulnerabilities

  - **Microsoft December 2026 Patch Tuesday**: Microsoft released security updates fixing a record-breaking 1,541 vulnerabilities, including 105 Critical flaws (such as 78 RCEs) and four zero-days—two actively exploited and two publicly disclosed. Organizations must prioritize patching affected Windows, Exchange, Azure, and developer systems immediately to prevent privilege escalation and remote code execution. [More info](https://hackread.com/microsoft-december-2026-patch-tuesday-critical-flaws/)

  - **CISA KEV Adds Microsoft Exchange XSS Flaw (CVE-2026-145693)**: CISA added CVE-2026-145693, a Cross-Site Scripting vulnerability in Microsoft Exchange Server, to its Known Exploited Vulnerabilities catalog following active attacks targeting email accounts. Federal agencies are ordered to apply vendor mitigations by Thursday to prevent unauthorized script execution and potential account compromise. [More info](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-mitigate-exploited-exchange-flaw-by-thursday/) | [More info](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)

  - **CISA Warns of Exploited Azure APIM Flaw (CVE-2026-139934)**: CISA mandated federal remediation for CVE-2026-139934, an actively exploited vulnerability in Microsoft Azure API Management (APIM) Classic instances. Unauthenticated attackers can send crafted network requests to perform administrative actions and steal sensitive API secrets across Developer, Basic, Standard, and Premium tiers. [More info](https://www.bleepingcomputer.com/news/security/cisa-warns-of-microsoft-azure-vulnerability-exploited-in-attacks/)

  - **Nine-Year-Old Linux Kernel TCP Port Hijacking Flaw (CVE-2026-143532)**: Security researchers disclosed CVE-2026-143532, a nine-year-old flaw in the Linux kernel's `SO_REUSEPORT` bind cache affecting versions 4.11 through 7.4-rc3. The bug allows unprivileged local attackers to hijack TCP ports, enabling them to snoop on or intercept network traffic. [More info](https://www.theregister.com/security/2026/12/08/nine-year-old-linux-kernel-bug-could-let-attackers-snoop-hijack-network-traffic/5315371)

  - **SAP December 2026 Security Patch Day**: SAP released 32 new security notes and four updates, addressing critical flaws including missing authorization checks in S4CRM (CVE-2026-109795) and memory corruption bugs in SAP Web Dispatcher (CVE-2026-120161) and NetWeaver. Administrators should apply patches promptly to protect core enterprise resource planning environments. [More info](https://www.securityweek.com/sap-patches-critical-flaws-on-december-2026-patch-day/)

  - **Windows 10 Extended Security Update (KB5134642)**: Microsoft issued KB5134642 for Windows 10 versions 21H2 and 22H2 enrolled in the Extended Security Updates (ESU) program. The release resolves critical OS security vulnerabilities to keep legacy enterprise workstations protected against ongoing threats. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-releases-windows-10-kb5134642-extended-security-update/)

## 🎯 Adversaries

  - **Massive GitHub Mops Stealer Campaign**: Threat actors operated a coordinated campaign across more than 3,500 GitHub repositories distributing Mops Stealer. Attackers artificially inflated stars, forks, and commit histories over several months to manufacture false legitimacy, tricking developers into downloading trojanized projects. [More info](https://www.darkreading.com/application-security/github-infostealer-campaign-faked-legitimacy-months)

  - **Fake Windows Apps on GitHub Push ClickFix Attacks**: Hackers flooded GitHub with repositories impersonating popular utilities and security tools—including Bitdefender, Proton VPN, and Bitwarden—leading victims to GitHub Pages hosting ClickFix lures. Using user-agent filtering, attackers deliver a malicious PowerShell script that disables SmartScreen, excludes `C:` in Defender, and deploys Nexxus/NOX infostealer. [More info](https://www.bleepingcomputer.com/news/security/hackers-flood-github-with-fake-windows-apps-in-clickfix-attacks/)

  - **ClickFix Campaign Targets Crypto Users via AI Coding Agent**: Microsoft Threat Intelligence uncovered a ClickFix social engineering campaign aimed at cryptocurrency users. The attack tricks victims into executing commands that deploy a malicious browser extension while abusing an AI coding agent to facilitate credential and wallet theft. [More info](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)

  - **ExtendThemes WordPress Supply Chain Attack**: A supply chain compromise within the ExtendThemes ecosystem used poisoned notification feeds to inject malicious code into Kubio dashboards. The payload creates rogue WordPress administrator accounts, granting attackers full control over affected websites. [More info](https://www.bleepingcomputer.com/news/security/extendthemes-supply-chain-attack-creates-rogue-wordpress-admins/)

  - **New macOS Malware "LawfulRAT" Uses Virtual Display**: Jamf Threat Labs identified LawfulRAT, a Rust-based macOS infostealer and remote access trojan that masquerades as legitimate system components. The malware creates a hidden virtual display to conceal unauthorized remote control sessions and exfiltrate sensitive user data silently. [More info](https://www.bleepingcomputer.com/news/security/new-macos-malware-hides-remote-access-behind-virtual-display/)

## 📈 Trends

  - **Insecure "Vibe-Coded" MCP Servers Threaten AI Ecosystem**: Security researchers discovered over 100 vulnerabilities across widely deployed Model Context Protocol (MCP) servers created rapidly via AI-assisted "vibe coding". Poor input validation and missing authentication expose connected AI agents and enterprise environments to unauthorized tool execution and data leaks. [More info](https://www.darkreading.com/vulnerabilities-threats/insecure-vibe-coded-mcp-servers-jeopardizing-ai-ecosystem)

  - **Anthropic Blocks AI-Assisted Cryptanalysis Over ECC Fears**: Anthropic implemented strict safeguards blocking AI-assisted cryptanalysis in Claude Opus after identifying potential risks involving Elliptic Curve Cryptography (ECC) weaknesses. While fewer than 0.006% of sessions are affected, the move aims to prevent AI models from discovering novel cryptographic attacks. [More info](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/)

  - **Linux Issues Over 2,300 CVE Notices in Two Weeks**: The Linux kernel CVE Numbering Authority published more than 2,300 CVE advisories between November 24 and December 7, 2026. The surge reflects ongoing efforts to formally catalog kernel bug fixes, requiring downstream maintainers to carefully triage high-impact flaws like CVE-2026-143532. [More info](https://thehackernews.com/2026/12/linux-issues-2300-cve-notices-in-2.html)

  - **AI-Driven Crypto Fraud Outpaces Legacy Compliance**: As cybercriminals leverage AI to execute cryptocurrency scams and laundering at machine speed, financial institutions and exchanges are shifting toward real-time automated detection and adaptive compliance frameworks to counter rapid fund movement. [More info](https://hackread.com/fraud-moves-machine-speed-compliance-learning-match/)

## 💥 Incidents & Disruptions

  - **AGCO Cyberattack Disrupts Manufacturing and Orders**: Agricultural machinery manufacturer AGCO disclosed a cyberattack impacting its PTx precision agriculture division. Incident response containment forced certain facilities offline, disrupting manufacturing operations and delaying customer order fulfillment while forensic investigations continue. [More info](https://www.bleepingcomputer.com/news/security/agco-cyberattack-disrupts-manufacturing-delays-customer-orders/)

  - **South Africa's Transnet Port Terminals Hit by Cyberattack**: State-owned logistics operator Transnet Port Terminals declared force majeure following a cyberattack targeting its operating systems. Operations in Durban are gradually restarting in phases, with terminals currently running at roughly 70% capacity. [More info](https://hackread.com/south-africa-transnet-port-terminals-cyberattack/)

  - **Texas Workforce Commission Offline Amid Account Hijack Reports**: The Texas Workforce Commission kept its unemployment benefits portal offline for multiple days under "emergency maintenance" following widespread reports of claimant account hijacking. Residents are advised to monitor accounts and watch for fraudulent benefit redirection. [More info](https://www.bleepingcomputer.com/news/security/texas-workforce-commission-down-for-days-amid-account-hijack-reports/)

  - **AARP Takes Systems Offline Over AI Security Concerns**: AARP proactively took member account portals, rewards systems, and online renewals offline to reinforce defenses against rapidly evolving AI-driven threats. The organization warned members to beware of phishing scams impersonating support during the outage. [More info](https://www.bleepingcomputer.com/news/security/aarp-takes-systems-offline-over-ai-related-security-concerns/)

## 📚 Others

  - **Tracing and Fixing WordPress Hacks with Durabl**: A technical overview highlights how defenders can investigate compromised WordPress sites by correlating file integrity monitoring, Web Application Firewall (WAF) telemetry, and AI-assisted code auditing to locate root causes and remediate persistent backdoors. [More info](https://hackread.com/tracing-fixing-source-of-wordpress-hacks-durabl/)

---

[⬅ Back to Archive](https://pranakn.github.io)
