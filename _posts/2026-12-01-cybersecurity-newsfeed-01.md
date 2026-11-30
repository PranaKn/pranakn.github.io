---
title: "Cybersecurity Newsfeed - 01/12/26"
date: 2026-11-30 20:30:00 -0300
categories: [News]
permalink: /posts/news-01-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-01.png
  alt: Cybersecurity Newsfeed - 01/12/26
---

# Cybersecurity Newsfeed

## 📅 01/12/26

## 🛡️ Vulnerabilities

  - **CISA Adds Rejetto HFS and TYPO3 CMS Flaws to KEV Catalog**: CISA added two actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog on November 30, 2026: Rejetto HTTP File Server (HFS) Use of Cryptographically Weak PRNG (CVE-2026-61500, CVSS 9.3), which enables unauthenticated authentication bypass and remote code execution, and TYPO3 CMS Form Framework Information Exposure (CVE-2026-125160), where upload errors leak server paths. Federal agencies must remediate both flaws by CISA's deadline, while administrators should urgently patch or restrict access to exposed instances. [More info](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog) | [More info](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?search_api_fulltext=CVE-2026-61500)

  - **Cacti Zero-Day ("4HTTP2SHELL") Actively Exploited in Attacks**: Threat actors are actively exploiting 4HTTP2SHELL (also tracked as 4HTTP2ROOT), a critical vulnerability in the Cacti network monitoring framework with a public proof-of-concept exploit. The attack chains a pre-authentication SQL injection accessible via guest access into full remote code execution using just four HTTP requests, giving intruders privileged access to enterprise network infrastructure. Administrators should immediately disable guest access, restrict web interface exposure, and monitor logs for anomalous SQL payloads. [More info](https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/)

  - **Critical WP Rocket WordPress Flaw Exploited in the Wild (CVE-2026-125812)**: Hackers are actively exploiting CVE-2026-125812, a critical vulnerability affecting versions 3.15 through 3.24.1 of the WP Rocket WordPress caching plugin when specific optimization features are enabled. The flaw allows unauthenticated remote attackers to execute arbitrary PHP code, deploy persistent backdoors, steal database credentials, and hijack site administration. Site owners must immediately upgrade to WP Rocket 3.24.2 or later and audit installations for unauthorized PHP files or admin accounts. [More info](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-wordpress-wp-rocket-flaw-to-breach-sites/)

  - **Critical RabbitMQ OAuth2 Authentication Bypass (GHSA-cfvg-5q96-8mhm)**: RabbitMQ disclosed a critical vulnerability (CVSS 9.1) in an unauthenticated OAuth2 token-endpoint proxy that enables remote attackers with network access to mint privileged administrative tokens without valid credentials. Successful exploitation grants full control over the message broker, permitting data interception, queue manipulation, and distributed application disruption. Although no active exploitation has been observed, administrators are urged to upgrade immediately to RabbitMQ versions 4.4.1 or 4.3.8. [More info](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)

  - **Critical Erlang/OTP TLS Client Flaw Allows MitM Attacks (CVE-2026-124286)**: A critical vulnerability (CVSS 9.1) in the Erlang/OTP TLS client implementation allows on-path attackers to bypass server certificate validation during TLS 1.2 and DTLS handshakes (TLS 1.3 is unaffected). Adversaries can impersonate trusted servers and intercept or alter encrypted traffic across high-availability telecommunications, messaging, and distributed backend systems. Developers and infrastructure teams should apply official Erlang/OTP security patches promptly. [More info](https://thehackernews.com/2026/11/critical-erlangotp-tls-flaw-could-let.html)

## 🎯 Adversaries

  - **Godfather Tech Android Toolkit Targets 182 Banks Using AI**: CloudSEK researchers uncovered Godfather Tech, a Telegram-marketed Android banking and crypto malware toolkit built on the Flying Eagle RAT codebase. It deploys phishing overlays targeting 182 global banking apps and 38 crypto platforms while leveraging AI to parse stolen SMS messages and estimate victims' financial worth. This automated triage lets operators prioritize high-value targets, significantly increasing the efficiency and financial impact of mobile banking trojan campaigns. [More info](https://www.darkreading.com/mobile-security/android-fraud-toolkit-182-banks-crosshairs)

  - **AI-Assisted "React2Keys" Campaign Steals Over 50,000 Credentials**: CloudSEK revealed that the AI-assisted React2Keys threat campaign has compromised over 19,000 victims worldwide by exploiting the critical React2Shell remote code execution flaw. Attackers automated exploitation and secret harvesting at scale to steal more than 50,000 sensitive credentials—including AI API keys, cloud tokens, database passwords, payment credentials, and crypto keys—exposing organizations to supply-chain intrusions and financial theft. Organizations must urgently patch React2Shell and rotate exposed secrets. [More info](https://hackread.com/react2keys-steals-50000-credentials-react2shell-flaw/)

  - **GreedyRat Botnet Hijacks Android TV Boxes for Proxy Traffic**: QiAnXin XLab exposed GreedyRat, a long-running botnet infecting low-cost, uncertified Android TV boxes via malicious firmware and sideloaded apps to monetize residential bandwidth. The malware silently installs legitimate bandwidth-sharing SDKs and proxy software without user consent, routing third-party traffic through hijacked home networks. The operation generates passive revenue for attackers while exposing victims' residential IP addresses to potentially malicious proxy traffic. [More info](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html)

## 📈 Trends

  - **Malware Developers Weaponize Blind LLM Agents Against AI Analysis**: SentinelLabs found 210 malware samples on VirusTotal incorporating Blind LLM Agents (BLA), an open-source obfuscator originally created for IP protection that defeats AI-assisted reverse engineering. BLA injects prompt injections, misleading control flows, and context-exhausting junk code into binaries to confuse security LLMs during static analysis. Researchers note that experienced human analysts and dynamic sandboxing remain effective, underscoring the need for hybrid analysis workflows. [More info](https://www.theregister.com/security/2026/11/30/malware-devs-weaponize-tool-that-hinders-ai-assisted-reverse-engineering/5313478)

  - **"Weight2Shell" Hides Hardware-Triggered Backdoors in AI Models**: CertiK researchers demonstrated Weight2Shell, an AI supply-chain attack exploiting hardware-specific floating-point arithmetic differences to keep backdoors dormant during safety audits. Malicious triggers embedded in model weights activate only under specific GPU architectures or precision environments, forcing LLMs to execute unauthorized agent tool calls in production. Because evaluations often run on different hardware than deployment environments, identical model weights can behave maliciously depending on underlying silicon. [More info](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html)

## 💥 Breaches & Leaks

  - **Turnitin Confirms Student Data Breach Across Core Platforms**: Academic integrity provider Turnitin confirmed unauthorized access to its customer-facing systems between October 1 and November 23, 2026, impacting Similarity, SimCheck, iThenticate, and Turnitin Feedback Studio. The breach exposed student and user names and email addresses, though ExamSoft, Gradescope, student submissions, government IDs, and financial records were unaffected. Forensic firm Kroll is investigating and will provide institution-specific findings by December 14. [More info](https://www.bleepingcomputer.com/news/security/turnitin-confirms-student-data-exposed-in-education-platform-breach/)

  - **German Drugstore Giant dm Discloses Bazaarvoice Vendor Breach**: Retailer dm-drogerie markt disclosed a third-party data breach after attackers compromised its product review and ratings provider, Bazaarvoice. Learned on November 28, the incident exposed online customer order details—and surnames for Austrian customers—without affecting dm's internal infrastructure. The breach highlights persistent supply-chain risks in third-party marketing integrations and puts affected shoppers at heightened risk of targeted social engineering scams. [More info](https://www.bleepingcomputer.com/news/security/german-drugstore-dm-discloses-bazaarvoice-customer-data-breach/)

  - **Pacific Blue Cross Investigates Disruptive Cyberattack**: Canadian health and dental benefits provider Pacific Blue Cross is investigating a major cyberattack that disrupted internal operations and forced its public website offline in late November 2026. The insurer contained affected systems and engaged external cybersecurity specialists to assess whether sensitive member medical or financial records were exfiltrated. Service disruptions remain ongoing while recovery efforts continue, and the company confirmed the incident is unrelated to prior breaches. [More info](https://www.bleepingcomputer.com/news/security/insurance-provider-pacific-blue-cross-investigates-cyberattack/)

## 📚 Others

  - **Russian Post Hacker Ordered to Undergo Psychiatric Treatment**: A Moscow court exempted a programmer accused of hacking Russian Post in 2021 from criminal responsibility, ordering compulsory outpatient psychiatric treatment instead of prison. Judges determined the defendant used malware to steal data without authorization but lacked control over his actions due to a mental disorder, rejecting the defense's appeal. The ruling contrasts sharply with typical Russian cybercrime cases that result in lengthy penal colony sentences. [More info](https://www.theregister.com/security/2026/11/30/russian-post-hacking-defendant-ordered-to-undergo-psychiatric-treatment/5313391)

  - **"The Com" Cybercrime Leader Sentenced to 14.5 Years for Sextortion**: A court sentenced 20-year-old Beau-Jack Mensforth, a leader and recruiter for the decentralized cybercrime collective "The Com," to 14.5 years in prison for blackmailing and sexually exploiting young girls online. Known for extortion, SIM-swapping, and swatting, The Com coerced minors into producing explicit material. The sentence reflects an intensified international law enforcement crackdown against violent online extortion rings targeting teenagers. [More info](https://www.bleepingcomputer.com/news/security/com-group-leader-gets-145-years-for-blackmailing-young-girls/)

---

[⬅ Back to Archive](https://pranakn.github.io)
