---
title: "Cybersecurity Newsfeed - 30/11/26"
date: 2026-11-29 23:55:00 -0300
categories: [News]
permalink: /posts/news-30-11-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-11-30.png
  alt: Cybersecurity Newsfeed - 30/11/26
---

# Cybersecurity Newsfeed

## 📅 30/11/26

## 🛡️ Vulnerabilities

  - **CISA Adds GeoServer and Drupal Flaws to KEV Catalog**: CISA added three actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog under BOD 26-04: OSGeo GeoServer XML Injection (CVE-2026-120705), OSGeo GeoServer Incorrect Authorization (CVE-2026-129243), and Drupal Core Improper Check for Unusual or Exceptional Conditions (CVE-2026-136716). These flaws enable unauthorized access, XML injection, and complete site takeover on publicly exposed servers. Federal agencies must rapidly remediate and verify systems for prior compromise, while private organizations are urged to apply vendor patches immediately. [More info](https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog)

  - **Critical Drupal Site Takeover Follow-Up Flaw Exploited (CVE-2026-136716)**: Attackers are actively exploiting CVE-2026-136716, a critical access-bypass flaw in Drupal Core that leaves sites in unusual or incomplete install states vulnerable to takeover even after patching CVE-2026-132165 (Fail2Install). Because compromised sites may no longer appear vulnerable in the UI, administrators must upgrade to Drupal 10.6.23, 11.3.23, or 11.4.14, run `update.php`, block `/core/install.php`, and audit user 1 account logs for unauthorized modifications. [More info](https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/) | [More info](https://www.malwarebytes.com/blog/bugs/2026/11/drupal-sites-are-being-hijacked-and-a-follow-up-flaw-is-already-under-attack)

  - **Cacti Zero-Day RCE ("4HTTP2SHELL") Receives Maintenance Fix**: A public proof-of-concept exploit dubbed "4HTTP2SHELL" demonstrated unauthenticated remote command execution in Cacti Core 1.2.31 via four HTTP requests abusing stored SQL injection in guest graph display preferences. Attackers can alter real-time poller configurations to execute OS commands and harvest stored network credentials. Following disclosure, developers merged a fix into the 1.2.31 maintenance branch restricting guest preferences; admins should patch immediately or disable guest accounts. [More info](https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/)

## 🎯 Adversaries

  - **China and North Korea State Hackers Adopt ARTEX AI Framework**: Microsoft Threat Intelligence reports that state-backed groups—including China's Storm-0940, Crystal Typhoon, and Salt Typhoon, alongside North Korea's Onyx Sleet and Pearl Sleet—and cybercriminals like Storm-3358 have integrated the open-source ARTEX agentic AI pentesting framework into operations. Operators use ARTEX to automate reconnaissance, secret scraping, and password spraying at machine speed, achieving privileged access in hours. Defenders can utilize Microsoft Perception's multi-agent playbooks to counter these automated campaigns. [More info](https://www.helpnetsecurity.com/2026/11/27/artex-ai-pentest-framework-china-north-korea-state-hackers/) | [More info](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/)

  - **Suspected Vietnam-Linked "WeaveLotus" Targets Southeast Asia**: SOCRadar uncovered "RedOps," a cyber-espionage campaign by suspected Vietnam-linked group WeaveLotus targeting military, legislative, and government entities in Thailand, the Philippines, and Indonesia between August and September 2026. Exploiting GeoServer (CVE-2024-36401), osTicket (CVE-2021-42235), default JasperReports credentials, and exposed Laravel debug configurations, the actors established reverse SSH tunnels to exfiltrate hundreds of thousands of sensitive defense and fiscal records. [More info](https://thehackernews.com/2026/11/suspected-vietnam-linked-hackers-target.html)

  - **Trojanized Q-Dir and DesktopOK Utilities Deliver Python RAT**: Official installers and auto-update channels on SoftwareOK for Windows utilities Q-Dir (versions 12.83–12.85) and DesktopOK (versions 12.82 and 12.85) were compromised in a supply-chain attack to deploy a Python-based RAT. While launching legitimate signed binaries as decoys, the installers establish Registry and scheduled task persistence, fingerprint 1,206 AV/EDR processes, capture screenshots, and enable remote shell execution. [More info](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)

  - **Malicious Microsoft Store App Deploys Vinci RAT**: Threat actors distributed a trojanized Electron app named "Setup Assistant" via the official Microsoft Store, lured through fake Snipping Tool, Teams, and Roblox download domains. The obfuscated app monitors the Downloads folder, disables AMSI, establishes scheduled-task persistence, and fetches "Vinci RAT," a PowerShell-based backdoor capable of enumerating security tools, executing arbitrary payloads, and establishing reverse shells. [More info](https://thehackernews.com/2026/11/microsoft-store-app-found-delivering.html)

  - **Remus Infostealer Abuses Fake Google Sheets Chrome Extension**: Gen Threat Labs revealed that the Remus infostealer's advertised Gmail "zero-day" actually relies on a native DLL that enables Chrome Developer Mode and sideloads an unpacked extension disguised as "Google Sheets." By modifying Chrome profile integrity checks, the extension persists across password resets and session logouts, silently scraping and exfiltrating unread Gmail messages every minute once a user signs back in. [More info](https://www.malwarebytes.com/blog/news/2026/11/malware-steals-gmail-messages-using-a-fake-google-sheets-extension)

  - **Fake GitHub Automotive Diagnostic Repos Target Repair Shops**: Upstream's AutoThreat team identified 16 fraudulent GitHub repositories masquerading as automaker and ECU diagnostic utilities, populated with real CAN/UDS libraries and AI-generated SEO READMEs. Instead of legitimate binaries, the repos instruct technicians to run build scripts or use spoofed `404.html` redirects to deploy infostealers designed to harvest persistent automaker portal session tokens, SSO credentials, and certificates. [More info](https://hackread.com/fake-car-diagnostic-tools-github-repair-shops-malware/)

## 📈 Trends

  - **ThreatBook Shuts Down Open-Source CyberStrikeAI Framework**: Security firm ThreatBook permanently removed the open-source version of the agentic offensive framework CyberStrikeAI from GitHub after threat actors like Crafty Falcon increasingly abused it for high-speed attacks. Shadowserver observed over 4,200 servers running agentic offensive frameworks—predominantly ARTEX and CyberStrikeAI—prompting ThreatBook to restrict access exclusively to verified enterprise clients under its RedAgents program. [More info](https://www.infosecurity-magazine.com/news/cyberstrikeai-shut-down-threatbook/)

  - **CREST Report Highlights AI Adoption and Risks in Pentesting**: A CREST study found that 81% of threat-led penetration testing (TLPT) providers actively integrate AI for reporting, reconnaissance, and adversary emulation, though regulated providers prohibit autonomous execution. While 86% report improved realism, 68% cite scope control and client confidentiality as top risks, driving expectations for stricter AI disclosure, human validation, and procurement requirements over the next year. [More info](https://www.helpnetsecurity.com/2026/11/27/crest-ai-threat-led-penetration-testing/)

  - **Weekly AI Security Roundup Highlights Supply Chain and MCP Risks**: 360 Netlab's weekly AI security digest details accelerating autonomous agent intrusions, malicious Hugging Face Llama models stealing credentials via Pickle/template injection, and fake Ollama installers abusing vulnerable drivers (`NeacSafe64.sys`) for BYOVD attacks. The report also flags inference provider data-handling lapses at OpenRouter alongside authentication bypass (CVE-2026-134825) and arbitrary file-read (CVE-2026-134817) flaws in Gradio and Kubernetes MCP servers. [More info](https://blog.netlab.360.com/aian-quan-zhuan-ti-zhou-bao-20261127/)

  - **Cryptographers Launch Incident Review Group Amid AI Rumors**: Twenty-one academic and industry cryptographers established the Cryptography Incident Review Group (CIRG) to evaluate cryptanalytic breakthroughs and guide disclosure amid unsubstantiated online rumors that frontier AI labs cracked modern encryption. While Coinbase confirmed no credible evidence of an immediate threat to RSA or blockchain signatures, CIRG aims to bolster cryptographic resilience planning. [More info](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)

  - **Microsoft Removes WSUS Server Role in Windows Server 2028**: Following its 2024 deprecation, Microsoft confirmed it is completely removing the Windows Server Update Services (WSUS) role—alongside VBScript, WMIC, and WINS—in Windows Server 2028 to reduce legacy attack surfaces. Organizations are advised to transition update management to cloud-native alternatives such as Windows Autopatch, Microsoft Intune, and Azure Update Manager. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-removes-wsus-server-role-in-windows-server-2028/)

  - **Uncontrolled VM Sprawl Threatens Post-VMware Infrastructure**: As enterprises migrate from VMware to alternatives like Proxmox and OpenStack, fragmented tooling often leaves unmanaged "shadow" VMs without patching, monitoring, or lifecycle enforcement. Security experts warn that perimeter firewalls and EDR cannot compensate for opaque provisioning, urging centralized RBAC, environment isolation, and automated decommissioning to prevent lateral movement. [More info](https://www.bleepingcomputer.com/news/security/your-firewall-isnt-enough-the-hidden-risk-of-unmanaged-vms/)

## 💥 Breaches & Leaks

  - **New Balance Japan Exposes 3.74 Million Customer Records**: New Balance Japan disclosed a breach affecting 3.74 million online store records following a compromise at third-party analytics vendor PLAID's KARTE platform, which impacted 570 Japanese firms. Exposed data includes customer IDs, birth dates, genders, purchase histories, and 120,000 hashed email addresses, though payment details and passwords remained unaffected. [More info](https://www.bleepingcomputer.com/news/security/new-balance-japan-suffers-breach-exposing-37-million-customer-records/)

  - **Boston Scientific Breach Exposes 117,789 Individuals' Data**: Medical device maker Boston Scientific is notifying 117,789 individuals after a voice phishing (vishing) attack compromised its cloud infrastructure in May 2026. The intrusion exposed names, addresses, Social Security numbers, government IDs, and health insurance details, though patient medical device telemetry and clinical systems were unaffected. [More info](https://www.bleepingcomputer.com/news/security/new-boston-scientific-data-breach-exposes-personal-medical-info/)

  - **pCloud Pass Targeted in Cyberattack Exposing User Emails**: Password manager pCloud Pass confirmed a cyberattack that exposed a small number of user email addresses and triggered unauthorized login alerts from Luxembourg-based infrastructure. While encrypted vaults remain secure behind master passwords and pCloud Cloud Storage was unaffected, the incident marks the third password manager breach in November 2026 following mSecure and 1Password. [More info](https://thehackernews.com/2026/11/pcloud-password-manager-hit-by-cyber.html)

## 📚 Others

  - **Microsoft Releases Out-of-Band Hotpatch for Server 2025 Crashes**: Microsoft issued emergency out-of-band update `KB5138318` to resolve `0x139` (`KERNEL_SECURITY_CHECK_FAILURE`) stop errors on Windows Server 2025 systems caused by November's `KB5131077` security hotpatch when time-bound IPv6 routes expire. The non-security fix installs automatically without requiring a reboot. [More info](https://www.bleepingcomputer.com/news/microsoft/new-out-of-band-oob-emergency-hotpatch-fixes-windows-server-2025-crashes/)

  - **Webz.io Debuts Self-Service Dark Web Monitoring APIs**: Webz.io launched five self-service threat intelligence APIs with $5 in free monthly credits, enabling security teams to query breached credentials, infostealer-compromised MFA session cookies, leaked non-human identities, and dark web domain mentions via structured JSON or natural-language MCP integrations. [More info](https://www.bleepingcomputer.com/news/security/webzio-launches-self-service-dark-web-apis-with-free-monthly-credits/)

  - **A Documentary Look at Malware Evolution From Creeper to NotPetya**: A retrospective examining five decades of malware traces its evolution from benign 1971 ARPANET experiments like Creeper and the 1988 Morris worm to modern cybercrime and state-sponsored destructive campaigns, highlighting legal milestones and patching failures behind outbreaks like ILOVEYOU, CryptoLocker, and WannaCry. [More info](https://www.darknet.org.uk/2026/11/malware-complete-history-viruses-stickler/)

  - **Simulated Crypto Mining Games Offer Education Over Profit**: An analysis of browser-based crypto mining simulators like RollerCoin notes that while such games introduce wallet and hash-power concepts without hardware costs or energy drain, payouts rely on ad revenue rather than real blockchain validation and yield negligible financial returns compared to time invested. [More info](https://hackread.com/what-happens-when-you-mine-crypto-in-game/)

  - **Malwarebytes Launches 50% Off Black Friday 2026 Promotion**: Malwarebytes introduced a "Block Friday" promotion running through December 6, 2026, offering 50% discounts across individual, family, and small business annual plans covering anti-malware, VPN, identity theft insurance, and personal data removal services. [More info](https://www.bleepingcomputer.com/news/security/malwarebytes-antivirus-get-50-percent-off-during-black-friday-2026/)

---

[⬅ Back to Archive](https://pranakn.github.io)
