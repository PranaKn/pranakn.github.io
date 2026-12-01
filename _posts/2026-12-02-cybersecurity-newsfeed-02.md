---
title: "Cybersecurity Newsfeed - 02/12/26"
date: 2026-12-01 09:00:00 -0300
categories: [News]
permalink: /posts/news-02-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-02.png
  alt: Cybersecurity Newsfeed - 02/12/26
---

# Cybersecurity Newsfeed

## 📅 02/12/26

## 🛡️ Vulnerabilities

  - **18-Year-Old EDK II UEFI Secure Boot Bypass (CVE-2026-97631)**: Google Gemini and Anthropic Claude models independently uncovered an 18-year-old critical buffer overflow vulnerability (CVSS 9.5) in TianoCore EDK II's PXE network-boot driver. Unauthenticated attackers on the network can send oversized ICMP error messages during boot to execute arbitrary pre-OS code and bypass Secure Boot. While source patches exist, OEM BIOS rollouts remain ongoing. [More info](https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html)

  - **CISA Orders Patching of Rejetto HFS RCE Flaw (CVE-2026-61500)**: CISA added this critical vulnerability in Rejetto HTTP File Server (versions 3.0.0–3.2.0) to its KEV catalog under BOD 26-04, mandating federal remediation by December 3. Because the session-cookie signing key relies on the non-cryptographic `Math.random()` generator, unauthenticated attackers can reconstruct its state, forge administrator cookies, and achieve remote code execution. [More info](https://www.bleepingcomputer.com/news/security/cisa-orders-feds-to-patch-critical-hfs-flaw-exploited-in-attacks-by-thursday/)

  - **Actively Exploited Typo3 CMS Information Disclosure (CVE-2026-125160)**: CISA added an actively exploited medium-severity flaw in Typo3 CMS's FileUpload and ImageUpload forms to its KEV catalog. Failed uploads expose raw error messages containing unguessable storage sub-folders and temporary paths, enabling attackers to locate uploaded HTML files and execute cross-site scripting (XSS) attacks where restrictive Content-Security-Policies are absent. [More info](https://www.securityweek.com/typo3-cms-vulnerability-exploited-in-attacks/)

## 🎯 Adversaries

  - **CISA Warns of Agentic Offensive Frameworks Targeting Critical Infrastructure**: CISA issued an alert warning that threat actors are deploying agentic offensive frameworks—including ARTEX, Cairn, PentAGI, HexStrike, and Cyber Strike AI—to accelerate intrusions across US federal, state, and critical infrastructure networks. By pairing LLMs with automated security testing tools, attackers rapidly discover and exploit internet-facing vulnerabilities, prompting CISA to urge immediate patching, network segmentation, and phishing-resistant MFA. [More info](https://hackread.com/cisa-urges-agencies-patch-ai-agents-speed-up-attacks/) | [More info](https://www.theregister.com/security/2026/12/01/cisa-warns-of-numerous-ai-attacks-on-us-government-critical-infrastructure-systems/5313752) | [More info](https://www.helpnetsecurity.com/2026/12/01/defend-against-agentic-offensive-frameworks/)

  - **Trojanized 2FA and AI Apps on Microsoft Store Deploy Backdoors**: Palo Alto Networks Unit 42 uncovered four malicious Windows apps—2FA Code Engine, Ascalora, Velora Auth, and Vespera Auth—distributed via SEO poisoning and malvertising on the Microsoft Store. Using `runFullTrust` to escape AppContainer sandboxes, the Electron-based malware resolves C2 servers via Telegram, adds Microsoft Defender exclusions, and installs persistent backdoors disguised as GitHub Desktop or Boost Note. [More info](https://www.bleepingcomputer.com/news/security/fake-2fa-and-ai-apps-on-microsoft-store-hide-backdoors/)

  - **TZRat Android Malware Abuses Wireless Debugging for Live Screen Streaming**: ESET researchers detailed TZRat, a financially motivated Android RAT targeting users in Romania and the UAE while masquerading as Chrome. Leveraging Accessibility permissions, it silently enables developer options and pairs the device with itself via wireless ADB to run bundled `scrcpy` binaries, enabling live screen mirroring without consent prompts alongside keylogging and credential theft. [More info](https://www.infosecurity-magazine.com/news/tzrat-android-malware-screen/)

## 📈 Trends

  - **Raspberry Pi Shifts to Daily OS Images to Counter AI-Driven Exploits**: Raspberry Pi announced it is transitioning to daily OS image rebuilds to deliver security patches faster against AI-accelerated vulnerability exploitation. Additionally, standard desktop images will drop preinstalled Chromium and Firefox browsers—letting users install them separately via package managers—to shrink the default attack surface and eliminate stale browser vulnerabilities. [More info](https://www.theregister.com/security/2026/12/01/raspberry-pi-moves-to-daily-os-images-in-the-name-of-security/5313625)

  - **Enterprise Security Shifts Toward Continuous Testing and Posture Hardening**: To counter rapid AI-assisted intrusions and living-off-the-land attacks, vendors are automating defensive posture and offensive validation. Huntress launched Managed ESPM to block unapproved RMM tools and disable Windows' Run dialog against ClickFix lures, while Cobalt introduced Continuous Pentest to pair AI scanning with human expert validation upon infrastructure changes. [More info](https://www.helpnetsecurity.com/2026/12/01/huntress-managed-espm-discovers-remote-access-tools-across-windows-endpoints/) | [More info](https://www.helpnetsecurity.com/2026/12/01/cobalt-continuous-pentest/)

## 💥 Breaches & Leaks

  - **AI-Driven Cyberattack Breaches Canada's Export Permit System**: Global Affairs Canada confirmed that threat actors utilizing AI-enabled tools breached its New Export Controls Online (NEXCOL) permit portal, forcing a multi-day outage between November 25 and 28. The incident mirrors recent AI-assisted intrusions disclosed by the UK and European Commission, with Canadian officials warning that additional public-facing government services may temporarily go offline for security hardening. [More info](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/) | [More info](https://www.theregister.com/security/2026/12/01/canada-joins-uk-european-commission-fesses-up-to-being-pwned-by-ai-enabled-attackers/5313677)

## 📚 Others

  - **Anthropic Lattice Cryptography Disclosure Sparks Misplaced RSA Panic**: Anthropic drew backlash for its disclosure communications after releasing four AI-assisted theoretical papers on lattice cryptography, following days of unaddressed social media rumors claiming Claude had broken RSA-2048 encryption. Both Anthropic and the Cryptography Incident Review Group confirmed the findings pose zero immediate threat to real-world encryption, requiring "galactic" computational resources. [More info](https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic/)

  - **Microsoft Entra ID Rolls Out Risk-Based CAPTCHA for Telephony MFA**: Microsoft began enforcing risk-based Arkose Labs CAPTCHA checks for suspicious SMS and voice MFA attempts in Entra ID to block automated telephony fraud. Administrators must allow outbound HTTPS traffic to `arkoselabs.com` to prevent sign-in failures ahead of Microsoft's scheduled February 2027 retirement of SMS and voice workforce authentication. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-entra-id-gets-mfa-anti-bot-checks-to-block-automated-fraud/)

  - **Google Authenticator v5.2.2 Crash Locks Out iOS 27 Users**: A bug in Google Authenticator version 5.2.2 caused immediate launch crashes on devices running iOS 27, temporarily locking users out of unsynced two-factor authentication tokens. Google halted the broken rollout and released version 5.2.3 on the App Store, confirming that affected users' local 2FA codes remain intact upon updating. [More info](https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/)

---

[⬅ Back to Archive](https://pranakn.github.io)
