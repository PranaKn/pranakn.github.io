---
title: "Cybersecurity Newsfeed - 10/12/26"
date: 2026-12-09 21:00:00 -0300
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

  - **Microsoft NemesIIS Flaw (CVE-2026-142748) Actively Exploited**: Unit 42 and Qualys warn that attackers are actively exploiting a critical (CVSS 9.8) unauthenticated remote code execution flaw in Microsoft .NET Framework affecting ASP.NET on IIS servers. Following public proof-of-concept availability, a single crafted HTTP GET request enables arbitrary code execution. Organizations must immediately apply Microsoft's December 2026 patches, restart affected servers, and hunt for compromise. [More info](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/) | [More info](https://www.darkreading.com/vulnerabilities-threats/critical-microsoft-nemesiis-flaw-active-exploitation) | [More info](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now)

  - **CISA Adds Six Exploited Flaws to KEV Catalog**: CISA added six actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog: CVE-2026-142748 (Microsoft .NET Framework code injection), CVE-2026-23871 (Meta WhatsApp improper input validation), CVE-2026-52910 (Linux Kernel BPF reuseport race condition), CVE-2026-144435 (F5 AI Guardrails and Red Team SSRF), CVE-2026-145717 (F5 BIG-IP APM eval injection), and CVE-2026-131530. Federal agencies must remediate by CISA deadlines. [More info](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog)

  - **Windows IIS2Bleed Flaw Leaks ASP.NET Keys (CVE-2026-145705)**: A vulnerability in Windows `http.sys` allows unauthenticated remote attackers to send crafted HTTP/2 or HTTP/3 requests to read past cached files. On IIS servers, this leaks `web.config` files, exposing ASP.NET `machineKey` secrets and database credentials that enable remote code execution or trigger system crashes. [More info](https://www.bleepingcomputer.com/news/security/windows-iis2bleed-flaw-lets-hackers-steal-aspnet-keys-gain-rce/)

  - **Ivanti Patches Max-Severity ITSM RCE Flaw**: Ivanti released urgent patches for a maximum-severity remote code execution vulnerability impacting on-premises IT Service Management (ITSM) versions 2025.3 through 2026.2. While cloud instances were already updated, researchers observed attackers scanning honeypots for the flaw within one day of disclosure, making immediate patching critical for self-hosted deployments. [More info](https://www.bleepingcomputer.com/news/security/ivanti-warns-of-max-severity-itsm-remote-code-execution-flaw/)

  - **SAP Fixes Critical Commerce Cloud and API Gateway Bugs**: SAP's December security update patches 24 flaws, including two CVSS 10.0 vulnerabilities: CVE-2026-120171 in SAP Commerce Cloud and CVE-2026-120164 in Kyma API Gateway. Both allow unauthenticated attackers to bypass authorization controls, access internal components, and modify sensitive backend records without user interaction. [More info](https://www.bleepingcomputer.com/news/security/sap-patches-max-severity-flaws-in-commerce-cloud-api-gateway/)

  - **Google Chrome Update Fixes Six Critical Flaws**: Google released Chrome 159.0.8154.58/.59 across desktop and Android platforms, resolving 273 security issues. Six critical memory-safety vulnerabilities were patched—including buffer overflows and use-after-free bugs in ANGLE, Dawn, WebAudio, and ShapeDetection—which could allow remote code execution via malicious webpages. [More info](https://www.malwarebytes.com/blog/bugs/2026/12/chrome-update-fixes-six-critical-vulnerabilities)

  - **PHP2Shell Exposure Persists Across Enterprise Vendors**: Panorays research reveals that 94% of enterprises still have third-party vendors exposed to the PHP2Shell vulnerability one month after public disclosure. This widespread lack of remediation leaves corporate supply chains vulnerable to unauthenticated remote takeover and lateral movement. [More info](https://hackread.com/php2shell-exposure-persists-vendors-panorays-data/)

## 🎯 Adversaries

  - **ClickFix Campaign Abuses OpenCode AI Agent**: Threat actors targeting cryptocurrency users are utilizing fake CAPTCHA lures to trick Windows victims into running PowerShell commands that install the legitimate OpenCode AI coding agent. Attackers steer the agent with remote natural-language prompts to harvest browser cookies, system data, and wallet credentials while maintaining hourly scheduled-task persistence. [More info](https://www.bleepingcomputer.com/news/security/clickfix-attacks-install-opencode-ai-agent-to-steal-victims-data/)

  - **TURNTAG Malware Alters Rockwell PLC Safety Settings**: A newly detailed malware tool dubbed TURNTAG targets internet-exposed Rockwell Automation MicroLogix programmable logic controllers. Operating via automated scripts, the threat records existing tag states and overwrites alarm and safety configurations, posing severe operational disruption risks to industrial control systems. [More info](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html)

  - **Emperador Ransomware Deploys SystemKiller BYOVD Tool**: The emerging Emperador ransomware operation is utilizing a custom, Microsoft-signed Bring Your Own Vulnerable Driver (BYOVD) utility named SystemKiller to terminate endpoint security agents from 30 vendors. Once defenses are blinded, attackers deploy a Rust-based encryptor across compromised corporate networks. [More info](https://www.bleepingcomputer.com/news/security/emperador-ransomware-uses-new-systemkiller-tool-to-disable-security/)

  - **Hackers Poison WordPress Plugin Notification Feeds**: Attackers compromised vendor-controlled notification APIs used by eight ExtendThemes WordPress plugins, including Kubio AI Page Builder. By injecting malicious JavaScript into dashboard notices, the supply chain attack executes inside administrator sessions to create hidden rogue admin accounts and persistent must-use plugin backdoors. [More info](https://thehackernews.com/2026/12/hackers-poison-wordpress-plugin.html)

  - **Stockpiled GitHub Accounts Flood Platform with Mops Stealer**: Threat actors aged over 350 GitHub accounts for months before launching a 22-hour burst of 3,500 repositories offering fake game cheats and cracked software. The campaign distributes Mops Stealer to harvest gaming logins, crypto wallets, and local configuration folders for AI coding assistants like Claude and Gemini. [More info](https://www.helpnetsecurity.com/2026/12/09/github-infostealer-campaign-mops-stealer/)

  - **Fake Chrome Updates Target US Businesses via WordPress**: Compromised WordPress sites are serving deceptive Chrome browser update lures to US technology, telecom, and financial firms. The campaign abuses legitimate remote management tools like MeshAgent to bypass defenses, disable Microsoft Defender, and deploy HijackLoader alongside DeerStealer malware. [More info](https://hackread.com/new-fake-chrome-update-rusted-software-businesses/)

  - **Fake Halkbank Statements Deliver VIP Keylogger**: A Turkish-language phishing campaign impersonates state-owned lender Halkbank using fraudulent account statements. Opening the attached Windows script installs VIP Keylogger, enabling attackers to capture keystrokes, browser passwords, and session cookies from compromised endpoints. [More info](https://hackread.com/scammers-fake-halkbank-statements-windows-vip-keylogger/)

  - **China-Linked Service Sells Cheap Bot-Check Bypasses**: CloudSEK researchers uncovered a China-linked cybercrime service selling 1,000 automated CAPTCHA and bot-check bypasses for as little as $1. The platform targets 17 major security protections across 94 organizations, lowering the barrier for large-scale credential stuffing and automated fraud. [More info](https://hackread.com/china-cybercrime-service-1000-bot-check-bypasses/)

## 💥 Breaches & Leaks

  - **HashiCorp Confirms HCP Terraform Cloud Breach**: IBM subsidiary HashiCorp suspended its HCP Terraform cloud services after detecting unauthorized threat actor access within the environment. The company is conducting an active forensic investigation to determine the scope of exposure and secure customer infrastructure-as-code workflows. [More info](https://www.bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services/)

  - **Latitude.sh Breach Leads to Customer Server Hacks**: Cloud infrastructure provider Latitude.sh confirmed that attackers breached a back-office database and compromised its management platform. The intrusion enabled hackers to access customer bare-metal servers and virtual machines, prompting urgent guidance for users to rotate root passwords, SSH keys, and secrets. [More info](https://www.bleepingcomputer.com/news/security/bare-metal-host-latitudesh-breach-led-to-customer-server-hacks/)

  - **Nestlé Investigates Breach Claimed by Two Hacking Groups**: Food and beverage giant Nestlé is investigating a cyberattack after both Emperador ransomware and The Cabal claimed to have stolen nearly 988,000 Microsoft Entra ID employee and guest records. Emperador is demanding an $80 million ransom under a 20-day leak countdown. [More info](https://www.helpnetsecurity.com/2026/12/09/nestle-cyberattack-breach-claims/)

## 📈 Trends

  - **2026 Social Engineering Shifts to Identity Impersonation**: Analysis of 2026 intrusions highlights how threat actors increasingly bypass technical controls by impersonating IT support over voice and collaboration tools. Attackers target onboarding and account recovery workflows to steal SSO credentials and enroll rogue MFA devices. [More info](https://www.bleepingcomputer.com/news/security/what-social-engineering-attacks-in-2026-taught-us-about-identity-security/)

  - **Anthropic Limits Claude Cryptographic Attack Capabilities**: Following advances in AI-assisted cryptanalysis, Anthropic implemented new guardrails restricting Claude from discovering or developing novel weaknesses in widely used encryption standards. The move aims to prevent misuse while organizations prepare for post-quantum cryptography transitions. [More info](https://securityaffairs.com/205087/hacking/anthropic-limits-claudes-ability-to-find-new-weaknesses-in-encryption.html)

  - **Anthropic Introduces Workload Authorization Grant for AI Agents**: Anthropic launched beta support for Workload Authorization Grant (WAG), an OAuth-based IETF draft specification co-authored with OpenAI, Okta, and Ping Identity. WAG replaces shared API keys with short-lived, agent-specific credentials to enforce least-privilege access and granular auditing across MCP servers. [More info](https://www.helpnetsecurity.com/2026/12/09/anthropic-workload-authorization-grant-ai-agents/)

  - **Red Hat AI 3.6 Adds Agent Sandboxes and Access Controls**: Red Hat released Red Hat AI 3.6, embedding isolated execution sandboxes, strict identity delegation, and automated adversarial red-team evaluations directly into enterprise infrastructure. The update enables security teams to govern autonomous AI agents across hybrid clusters. [More info](https://www.helpnetsecurity.com/2026/12/09/red-hat-ai-3-6/)

## 📚 Others

  - **Microsoft Fixes Windows Update SQL Server and Boot Bugs**: Microsoft resolved two known issues caused by Windows updates released since October 2026. The December cumulative updates fix performance degradation from lingering SQL Server linked connections and resolve Windows 11 startup boot loops affecting systems with outdated `PxHlpa64.sys` drivers. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-resolves-sql-server-issues-caused-by-windows-updates/) | [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-boot-issues-caused-by-recent-windows-updates/)

  - **Practical Real-World Use Cases for Cryptocurrencies**: An overview highlights how major digital assets extend beyond simple digital cash, examining Ethereum smart contracts, Render's decentralized GPU computing network, BNB Chain gas utility, XRP cross-border institutional settlements, and Dogecoin micro-tipping. [More info](https://hackread.com/beyond-digital-cash-cryptocurrencies-real-world/)

  - **Comparing VPN Free Trials and Money-Back Guarantees**: A consumer privacy guide contrasts short-term, no-payment VPN free trials against longer 14-to-45-day money-back guarantees, outlining best practices for testing connection speeds and avoiding unwanted auto-renewal charges. [More info](https://hackread.com/committed-buyer-vs-cautious-tester-vpn-trial/)

---

[⬅ Back to Archive](https://pranakn.github.io)
