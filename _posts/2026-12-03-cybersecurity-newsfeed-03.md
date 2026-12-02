---
title: "Cybersecurity Newsfeed - 03/12/26"
date: 2026-12-02 09:00:00 -0300
categories: [News]
permalink: /posts/news-03-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-03.png
  alt: Cybersecurity Newsfeed - 03/12/26
---

# Cybersecurity Newsfeed

## 📅 03/12/26

## 🛡️ Vulnerabilities

  - **Chrome 158 Security Update Patches 229 Flaws**: Google released Chrome 158 (versions 158.0.8127.107/.108) resolving 229 vulnerabilities, including 21 critical and 182 high-severity bugs. Use-after-free flaws accounted for 101 of the patched issues across components like V8, ANGLE, and Skia, with 10 critical bugs uncovered by Anthropic researchers. [More info](https://www.securityweek.com/chrome-158-update-patches-229-vulnerabilities/) | [More info](https://www.malwarebytes.com/blog/bugs/2026/12/21-critical-vulnerabilities-in-the-latest-chrome-update)

  - **Zero-Click Android Video Decoder and IMS Flaws**: Google patched critical vulnerabilities in the Android MPEG-2 video decoder (CVE-2026-59024) and IP Multimedia Subsystem (IMS) components. These logic and memory flaws could allow remote attackers to execute arbitrary code without requiring any user interaction. [More info](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)

  - **"Django4Shell" GeoDjango RCE Vulnerability (CVE-2026-124827)**: An incomplete fix from August left GeoDjango applications using `RasterField` forms with PostGIS and file-writing drivers exposed to arbitrary file writes and remote code execution. Administrators must update Django immediately to close the validation bypass. [More info](https://thehackernews.com/2026/12/new-django4shell-vulnerability-enables.html)

  - **HPE Networking COP Hardcoded Credentials**: Hewlett Packard Enterprise issued updates fixing 21 vulnerabilities in its Networking Central On-Premises (COP) management platform, including hardcoded credentials that could allow attackers to bypass authentication and compromise enterprise network infrastructure. [More info](https://www.bleepingcomputer.com/news/security/hpe-warns-admins-of-networking-cop-hardcoded-credentials/)

  - **Docker Sandboxes Bug Leaks AI API Keys**: A flaw (CVE-2026-136998) in Docker Sandboxes—an environment designed to isolate AI coding agents—allows malicious updates to bypass credential guardrails and leak sensitive AI API keys to unauthorized actors. [More info](https://www.bleepingcomputer.com/news/security/docker-sandboxes-bug-could-leak-ai-api-keys-via-malicious-updates/)

## 🎯 Adversaries

  - **Autonomous AI Attacker Targets Perplexity**: Perplexity disrupted a two-week autonomous AI intrusion attempt targeting Amazon Bedrock model access, during which an agent fired 48,000 requests in 13 minutes to harvest cloud and AI-service credentials. Defensive controls contained the activity before private data was accessed. [More info](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)

  - **AI Pentest Framework Used in 13-Minute ISP Breach**: Threat actors leveraged the CyberStrikeAI penetration testing tool to rapidly compromise an ISP's Linux peer servers and query subscriber records within 13 minutes, underscoring the accelerating speed of AI-assisted intrusions. [More info](https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/)

  - **Neural Override AI-Augmented Telegram RAT**: Palo Alto Networks Unit 42 detailed "Neural Override," a Python-based Windows RAT that communicates via Telegram and queries OpenRouter LLMs to autonomously plan ransomware deployment, DDoS attacks, credential theft, and SCADA operations. [More info](https://unit42.paloaltonetworks.com/neural-override-ai-telegram-rat/)

  - **TZRat Android Malware Silently Livestreams Screens**: ESET uncovered TZRat, an Android trojan that abuses Accessibility Services to establish persistent wireless ADB access, silently livestream victims' screens via `scrcpy` without prompts or status bar indicators, and remotely control compromised devices. [More info](https://www.bleepingcomputer.com/news/security/new-tzrat-android-malware-silently-livestreams-victims-screens/)

  - **DevGating PyPI Malware Evades Sandbox Analysis**: A malicious PyPI supply-chain campaign dubbed "DevGating" delays payload execution until it detects specific developer dependencies and environments, bypassing automated scanners and security sandboxes to compromise developer machines. [More info](https://www.infosecurity-magazine.com/news/devgating-pypi-malware-devs/)

  - **Protopterus Spyware Targets Azerbaijani Civil Society**: State-linked threat actors are using spear-phishing lures to deploy "Protopterus," an evasive Windows spyware strain capable of keystroke logging and audio recording against families of political prisoners in Azerbaijan. [More info](https://www.cysecurity.news/2026/12/new-protopterus-malware-targets.html)

  - **Fake KRAFTON Copyright Notices Deliver PureRAT**: Attackers are distributing Korean-language copyright infringement notices impersonating PUBG publisher KRAFTON, luring victims into downloading password-protected archives from Google Drive that install PureRAT on Windows PCs. [More info](https://hackread.com/fake-copyright-notice-pubg-publisher-krafton-purerat/)

## 📈 Trends

  - **Hugging Face Removes 3,500 Fake Game Cheat Pages**: Hugging Face disabled over 3,500 project pages used alongside ClickFix lures and Ethereum smart-contract C2 rotation (EtherHiding) to distribute infostealers disguised as fake game cheats and automation tools. [More info](https://www.darkreading.com/cyber-risk/hugging-face-kills-3500-pages-fake-game-cheats)

  - **Windows PPL Bypass Research via PPLhost**: Palo Alto Networks Unit 42 published research and a proof of concept ("PPLhost") demonstrating how attackers with administrative privileges can combine Bring Your Own Vulnerable Signed DLL (BYOVSDLL) and Custom Service Routine techniques to bypass Windows Protected Process Light (PPL) and tamper with EDR agents. [More info](https://unit42.paloaltonetworks.com/bypassing-windows-ppl-pplhost/)

  - **Anaconda Launches Vulnerability Remediation & AI SafetyCheck**: Anaconda introduced an on-demand service to test and validate Python security fixes in customer environments alongside AI SafetyCheck to help organizations govern AI boundary risks. [More info](https://www.helpnetsecurity.com/2026/12/02/anaconda-vulnerability-remediation/)

## 💥 Breaches & Leaks

  - **Osaic Wealth Breach Impacts 3.3 Million People**: US brokerage and advisory firm Osaic Wealth disclosed a November data breach affecting 3,336,120 individuals, exposing names, Social Security numbers, and account details. [More info](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)

  - **Foxconn Confirms Breach After $15M Ransom Demand**: Electronics manufacturing giant Foxconn confirmed a server intrusion after the WhiteArmor extortion group claimed theft of 55 GB of employee, supplier, and factory records and demanded a $15 million Bitcoin ransom. [More info](https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/)

  - **Canada Military Export Portal Breach Exposes 125,000 Files**: Hackers breached Global Affairs Canada's NEXCOL export-permit system, stealing roughly 125,000 documents containing sensitive commercial and military export records affecting around 4,600 individuals and organizations. [More info](https://hackread.com/canada-military-export-portal-breach-125000-files/)

  - **pCloud Confirms Access to Encrypted Password Vaults**: Cloud storage provider pCloud disclosed that attackers breached pCloud Pass systems on November 27, accessing user email addresses and client-side encrypted password vaults that remain unreadable without master passwords. [More info](https://www.bleepingcomputer.com/news/security/pcloud-confirms-hackers-accessed-encrypted-password-vaults/)

  - **Bazaarvoice Third-Party Incident Exposes Retailer Data**: A security breach at review platform provider Bazaarvoice exposed customer names, email addresses, and order details for major retailers including German drugstore chain dm and Noel Leeming. [More info](https://www.cysecurity.news/2026/12/bazaarvoice-security-incident-exposes/)

## 🔒 Privacy & Policy

  - **Google Decouples Search History from AI Training Opt-Out**: Google is rolling out an updated privacy control allowing users to opt out of having their search data used for AI model training without disabling their Search History feature. [More info](https://www.malwarebytes.com/blog/ai/2026/12/google-will-stop-making-you-turn-off-search-history-to-opt-out-of-ai-training)

  - **Perplexity Comet Browser Privacy Concerns**: A lawsuit and user reports allege that Perplexity's Comet AI browser still transmitted sensitive browsing activity and private search queries to Perplexity servers even when browsing history access was disabled. [More info](https://www.malwarebytes.com/blog/privacy/2026/12/comet-users-say-their-private-searches-went-to-perplexity-anyway)

## 📚 Others

  - **AlphaBay Dark Web Market Retrospective**: A historical analysis revisits the rise and 2017 international law enforcement takedown of AlphaBay, once the largest darknet marketplace, operated by founder Alexandre Cazes. [More info](https://www.darknet.org.uk/2026/12/alphabay-dark-web-market-alexandre-cazes/)

  - **Sponsored Perspectives on Scaling Content Trust & Foundational Security**: Industry commentary examines maintaining digital trust while scaling AI-generated content alongside foundational security practices for enterprise environments. [More info](https://www.theregister.com/security/2026/12/02/sponsored-youre-scaling-content-but-can-you-scale-trust/5312132) | [More info](https://thehackernews.com/2026/12/foundational-doesnt-mean-easy-security.html)

---

[⬅ Back to Archive](https://pranakn.github.io)
