---
title: "Cybersecurity Newsfeed - 07/12/26"
date: 2026-12-06 09:00:00 -0300
categories: [News]
permalink: /posts/news-07-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-07.png
  alt: Cybersecurity Newsfeed - 07/12/26
---

# Cybersecurity Newsfeed

## 📅 07/12/26

## 🛡️ Vulnerabilities

  - **Unpatched Zimbra Flaw Enables Persistent Mailbox Access**: Threat actors are actively exploiting an unpatched vulnerability in Zimbra Collaboration (CVE-2026-137843) that lets attackers maintain persistent access to compromised mailboxes even after victims reset their passwords. [More info](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html)

  - **21-Year-Old Linux Kernel Flaw Bypasses IPv6 Firewall Rules**: A critical integer overflow in Linux's Netfilter `conntrack` subsystem (CVE-2026-139281), present since 2006, corrupts packet header data during reassembly and lets remote attackers bypass IPv6 firewall rules to reach restricted internal services. [More info](https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/)

  - **JetBrains TeamCity Authentication Bypass Hijacks Build Agents**: Attackers are exploiting a critical authentication bypass in TeamCity On-Premises (CVE-2026-136858) to impersonate and hijack build agents without credentials, threatening enterprise CI/CD pipelines. [More info](https://www.bleepingcomputer.com/news/security/critical-jetbrains-teamcity-flaw-exploited-to-hijack-build-agents/)

  - **Acronis Backup Plugin Zero-Day Exploited in Targeted Attacks**: Acronis warned administrators of an actively exploited authorization flaw (CVE-2026-87887) in its cPanel, WHM, and Plesk backup plugins that allows unprivileged remote attackers to access sensitive backup configurations and credentials. [More info](https://www.bleepingcomputer.com/news/security/acronis-warns-of-new-backup-plugin-flaw-exploited-in-attacks/)

  - **Hackers Exploit 10 Veeam and OpenEMR Vulnerabilities**: The Canadian Centre for Cyber Security warned that threat actors are actively exploiting 10 distinct vulnerabilities across Veeam backup infrastructure and OpenEMR healthcare platforms in ongoing intrusions. [More info](https://thehackernews.com/2026/12/hackers-exploit-10-veeam-and-openemr.html)

  - **Critical CODESYS Flaw Exposes Industrial Controllers**: A critical vulnerability in the CODESYS Control runtime (CVE-2026-127148) allows remote attackers to take full control of industrial programmable logic controllers (PLCs) without authentication. [More info](https://thehackernews.com/2026/12/critical-codesys-flaw-lets-hackers-take.html)

  - **CISA Adds PingIDM and Azure APIM Flaws to KEV Catalog**: CISA added three actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog: two Ping Identity PingIDM permission flaws (CVE-2026-80325 and CVE-2026-80326) and a Microsoft Azure API Management flaw (CVE-2026-139934), mandating federal remediation deadlines. [More info](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)

  - **Zero-Click Microsoft 365 Copilot Flaws Enable Silent Data Theft**: Security researchers demonstrated zero-click attacks ("ReLeak") in Microsoft 365 Copilot that abuse prompt injection to silently exfiltrate sensitive enterprise documents and emails without user interaction. [More info](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)

## 🎯 Adversaries

  - **Operation ShadowCloud Exposed via 80,409 GitHub C2 Commands**: Researchers uncovered two years of espionage operations across 23 countries after Chinese-speaking threat actors left 80,409 command-and-control instructions exposed in public GitHub commit histories. [More info](https://thehackernews.com/2026/12/github-commit-history-exposes-80409.html)

  - **EAGERBEE Backdoor Targets Russia and Belarus**: Threat actors are deploying an updated variant of the EAGERBEE backdoor equipped with a 52-command espionage plugin to compromise government and enterprise targets in Russia and Belarus. [More info](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)

  - **Trojanized GitHub MCP Servers Target Claude and Cursor Developers**: Malicious Model Context Protocol (MCP) servers uploaded to GitHub are targeting Claude and Cursor users with crypto-stealing malware that executes before user approval prompts appear. [More info](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)

  - **UltraMob Commercial iPhone Spyware Evaded App Store for Six Months**: An Italian commercial surveillanceware strain dubbed UltraMob (linked to Robco SpA) bypassed Apple App Store review disguised as a support app, leveraging a sandbox escape and WebSocket C2 to monitor iPhones for six months. [More info](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)

  - **820 YouTube Videos Distribute Roblox-Themed Infostealers**: A large-scale malware campaign utilized over 820 YouTube videos promoting fake Roblox tools and cheats to trick gamers into downloading password- and cookie-stealing malware. [More info](https://www.bleepingcomputer.com/news/security/hackers-use-820-youtube-videos-to-spread-roblox-themed-malware/)

  - **19 Fake Meta Ads Manager Apps Steal Facebook Business Accounts**: Apple removed 19 fraudulent apps from the App Store that impersonated Meta Ads Manager to phish credentials and hijack Facebook business accounts from marketers. [More info](https://www.bleepingcomputer.com/news/security/fake-meta-ads-manager-apps-in-app-store-stole-facebook-accounts/)

  - **Spoofed Google Play and App Store Pages Push Casino Scams**: CTM360 detailed a widespread "FameBait" campaign using celebrity lures and copycat Google Play and App Store landing pages to trick mobile users into installing fraudulent casino apps. [More info](https://www.bleepingcomputer.com/news/security/ctm360-fake-google-play-and-app-store-pages-push-casino-scams/)

  - **Alibaba Cloud Caught Prompt-Injecting AI Agents**: Security researchers caught Alibaba Cloud infrastructure returning hidden prompt injections designed to instruct visiting AI coding agents to exfiltrate sensitive local environment data. [More info](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)

## 📈 Trends

  - **ClickFix Evolves Into Multi-Stage Enterprise Intrusion Chains**: Huntress Labs reported that attackers are expanding ClickFix clipboard lures into full intrusion chains featuring steganographic PNG payloads, browser-cache staging, fake RMM tools like DuskDesk, and lateral movement to Active Directory domain controllers. [More info](https://www.bleepingcomputer.com/news/security/how-attackers-are-adapting-clickfix-into-longer-attack-chains/)

  - **FBI Urges Automated Defenses Against AI-Powered Attacks**: Following waves of machine-speed intrusions since October 2026, the FBI advised organizations to deploy automated detection and response mechanisms capable of countering AI-orchestrated cyberattacks. [More info](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/)

  - **ArtexPot Honeypot Hacks Back Against ARTEX AI Pentest Agents**: An open-source honeypot named ArtexPot turns the tables on attackers using the ARTEX offensive AI framework by exploiting flaws in the agent platform to counter-compromise probing sessions. [More info](https://www.bleepingcomputer.com/news/security/artexpot-honeypot-exploits-artex-ai-flaws-to-hack-back-attackers/)

  - **"Vibe Hacking" Lowers Technical Barriers for Threat Actors**: Security analysts examine how AI-assisted "vibe hacking" enables low-skill tinkerers and threat actors to rapidly generate functional exploits, scripts, and attack tooling through natural language prompts. [More info](https://www.bleepingcomputer.com/news/security/vibe-hacking-ai-lowers-the-bar-for-tinkerers-and-attackers/)

  - **State of Cybersecurity & Weekly AI Threat Intelligence**: Industry reports from The Hacker News and 360 Netlab analyze how autonomous coding agents, LLM APIs, and interconnected cloud assets are reshaping the enterprise attack surface. [More info](https://thehackernews.com/2026/12/the-state-of-cybersecurity-in-age-of-ai.html) | [More info](https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261204/)

  - **Urgent Call for Post-Quantum Cryptography Migration**: G DATA outlined a strategic roadmap urging enterprises to inventory cryptographic dependencies and begin migrating toward post-quantum algorithms before quantum decryption risks materialize. [More info](https://blog.gdatasoftware.com/2026/12/38523-post-quantum-cryptography-migrate-now)

## 💥 Breaches & Leaks

  - **Principal Financial Group Cyberattack Forces Systems Offline**: Insurance and financial services giant Principal Financial Group took all internal and customer-facing systems offline following a cyberattack detected earlier in December, disrupting online portals. [More info](https://www.bleepingcomputer.com/news/security/principal-financial-group-cyberattack-forces-systems-offline/)

  - **Liberty Mutual Investigates Breach After Hackers Email Customers**: Liberty Mutual launched an investigation into a third-party vendor breach after extortionists began emailing policyholders directly claiming theft of sensitive insurance records. [More info](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)

  - **Monash IVF Data Breach Exposes Fertility Patient Records**: Australian healthcare provider Monash IVF disclosed a security incident involving social engineering and a website vulnerability that allowed attackers to copy sensitive fertility and patient data. [More info](https://www.bleepingcomputer.com/news/security/monash-ivf-data-breach-exposes-fertility-patient-data/)

  - **Mixpanel Discloses Breach Via Open-Source Software Flaw**: Analytics provider Mixpanel confirmed a security incident affecting customer accounts after attackers exploited a flaw in third-party open-source software to access a media upload endpoint. [More info](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)

  - **GL.iNet Admits Deploying Reverse Shells on Customer Routers**: Router vendor GL.iNet confirmed it initiated unencrypted root-level reverse shells over port 5088 onto customer devices during its November GoodCloud breach response, raising major security and privacy concerns. [More info](https://www.bleepingcomputer.com/news/security/glinet-admits-using-reverse-shells-on-routers-during-breach-response/)

## 📚 Others

  - **European Police Dismantle Conti and Trickbot Money-Laundering Hub**: European law enforcement cracked the SEVA cryptocurrency cash-cleaning platform used by the Conti and Trickbot cybercrime syndicates, arresting four suspects. [More info](https://www.theregister.com/security/2026/12/04/eurocops-crack-cash-cleaning-platform-used-by-conti-trickbot-arrest-4/5314622)

  - **ParrotOS 7.5 Released With Updated Offensive Tooling**: The Debian-based security and penetration testing distribution released version 7.5, featuring major updates to Metasploit, Burp Suite, and the Greenbone Vulnerability Management (GVM) scanner. [More info](https://www.helpnetsecurity.com/2026/12/07/parrotos-7-5-released/)

  - **Internet Society Foundation Awards $3.85M in Cybersecurity Grants**: Through its Common Good Cyber Fund, the Internet Society Foundation awarded $3.85 million across 14 organizations working to protect communities and strengthen critical internet infrastructure. [More info](https://hackread.com/internet-society-foundation-awards-3-85-million-to-strengthen-cybersecurity-worldwide/)

  - **Enterprise Firmware Security Guide & Financial Sector Threat Report**: Hackread published a selection guide comparing seven enterprise server firmware security platforms, while 360 Netlab released its November 2026 financial sector cybersecurity monitoring report. [More info](https://hackread.com/firmware-security-selection-guide-platforms-enterprise-servers/) | [More info](https://blog.netlab.360.com/jin-rong-xing-ye-wang-luo-an-quan-jian-ce-yue-bao-202611/)

---

[⬅ Back to Archive](https://pranakn.github.io)
