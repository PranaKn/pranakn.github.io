---
title: "Cybersecurity Newsfeed - 30/12/26"
date: 2026-12-29 09:00:00 -0300
categories: [News]
permalink: /posts/news-30-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-30.png
  alt: Cybersecurity Newsfeed - 30/12/26
---

# Cybersecurity Newsfeed

## 📅 30/12/26

## 🛡️ Vulnerabilities

  - **PaperCut Patches Seven Zero-Day Flaws**: PaperCut released emergency updates (versions 26.0.8 and 25.0.15) for NG and MF print management software to fix seven vulnerabilities, including critical Java deserialization RCE (CVE-2026-160619) and privilege escalation (CVE-2026-160620). Attackers chained up to four bugs in AI-assisted attacks against internet-exposed servers. Admins must patch immediately, restrict inbound access, and check for compromise indicators. [More info](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)

  - **CISA Adds Four Flaws to KEV Catalog**: CISA added four actively exploited vulnerabilities to its Known Exploited Vulnerabilities catalog: Teclib GLPI path traversal (CVE-2020-15175), GLPI GenericObject plugin code generation (CVE-2026-52728), CAREL boss Supervisors weak credentials (CVE-2026-149358), and Nu.Validator improper code generation control (CVE-2026-161211). Under BOD 26-04, federal agencies must prioritize rapid remediation of these high-risk flaws on exposed assets. [More info](https://www.cisa.gov/news-events/alerts/2026/12/29/cisa-adds-four-known-exploited-vulnerabilities-catalog)

  - **Critical ByteDance UI-TARS AI Agent RCE (CVE-2026-81735)**: Threat actors are actively exploiting an authentication-free RCE vulnerability in ByteDance's archived open-source UI-TARS AI agent. When launched in HTTP mode, MCP servers inadvertently bind to all network interfaces, allowing arbitrary shell command execution. ByteDance patched GitHub source code but never updated the vulnerable npm package (v1.2.4), leaving a secondary DNS rebinding flaw (GHSA-h392-jwjc-v348) unaddressed. [More info](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/)

  - **QEMU VM Escape Flaw Forces VPS Power Cycles (CVE-2026-137688)**: A high-severity use-after-free bug in QEMU's vhost-net accelerated networking allows privileged VM guests to execute code on the underlying host. Hosting providers like netcup and Proxmox warned users that internal OS reboots are insufficient; virtual servers must undergo full power cycles after host-level patches are applied to terminate legacy QEMU processes. [More info](https://thehackernews.com/2026/12/qemu-vm-escape-flaw-forces-vps-power.html)

  - **"BunkerBuster" Linux Kernel IPv6 Firewall Bypass (CVE-2026-157642)**: Researchers disclosed a Linux kernel flaw in IPv6 fragment reassembly that lets external traffic bypass host firewall rules to reach blocked services like SSH. Separate from a recent IPv6 fix, BunkerBuster miscalculates destination port offsets when optional headers precede fragment data. Fixed in mainline 6.6.166, 6.12.123, 6.18.69, and 7.3.10; major distros remain pending. [More info](https://thehackernews.com/2026/12/new-bunkerbuster-linux-kernel-flaw-lets.html)

  - **Laravel Livewire Unauthenticated RCE (GHSA-cj62-77f8-5j8p)**: Livewire patched a critical reflection-based deserialization flaw affecting versions 4.3.2 through 4.4.13. Unauthenticated attackers can manipulate server-signed type information on components using the `WithPagination` trait to instantiate arbitrary classes, leak the `APP_KEY`, read databases, and execute PHP code. Developers must upgrade to version 4.4.14 and rotate exposed secrets. [More info](https://thehackernews.com/2026/12/laravel-livewire-patches-critical-flaw.html)

  - **Vim Terminal Command Execution Flaw (CVE-2026-160591)**: A high-severity vulnerability in terminal-based Vim prior to version 9.2.1608 allows attackers to execute arbitrary OS commands when victims open crafted text files. Malicious modelines override terminal key codes, turning automatic cursor-position responses into simulated keystrokes despite `modelinestrict` protections. Users should upgrade to Vim 9.2.1611, which resolves this alongside five related sandbox bugs. [More info](https://securityaffairs.com/206785/security/vim-flaw-allows-command-execution-when-opening-text-files.html)

  - **CISA Confirms Active SonicWall Auth Bypass Exploitation (CVE-2026-152654)**: CISA added an authentication bypass flaw in the SonicWall SMA1000 management console REST API to its KEV catalog following confirmed wild exploitation. Unauthenticated attackers can hijack the underlying OS if SSH is reachable. Federal agencies must patch to version 12.4.3-03670 or isolate management interfaces by December 31 under BOD 26-04. [More info](https://www.bleepingcomputer.com/news/security/cisa-confirms-sonicwall-auth-bypass-now-exploited-in-attacks/)

  - **mailcow Warns of Active SOGo Mailbox Exposure Flaw**: The mailcow project released critical update 2026-12b to patch an actively exploited path traversal flaw in SOGo webmail (image `sogo:5.12.14-2`). Unauthenticated attackers can read container files containing internal Dovecot master credentials, granting full access to every hosted mailbox. Admins must update immediately, rotate manual `DOVECOT_MASTER_PASS` values, or apply temporary Nginx blocking rules. [More info](https://thehackernews.com/2026/12/mailcow-warns-of-attacks-targeting-sogo.html)

## 🎯 Adversaries

  - **Wyoming Declares State of Emergency After Cyberattacks**: Wyoming Governor Mark Gordon declared a state of emergency and mobilized the National Guard following December cyberattacks, including an AI-assisted Christmas Day intrusion that stole citizen and employee personal data. Over 30 state agencies and portals were taken offline for clean infrastructure rebuilds alongside CISA and CrowdStrike, while residents were warned against phishing. [More info](https://www.bleepingcomputer.com/news/security/wyoming-declares-state-of-emergency-after-flood-of-cyberattacks/)

## 📈 Trends

  - **Agentic Defense Baseline Framework Mitigates AI Attacks**: As autonomous offensive frameworks like ARTEX and CyberStrikeAI breach networks within minutes, CTM360 introduced the Agentic Defense Baseline (ADB). The free framework provides eight behavioral edge rules for CDNs, WAFs, and web servers—targeting burst error enumeration, credential stuffing, and custom decoy paths—paired with continuous external attack surface reduction to buy time. [More info](https://thehackernews.com/2026/12/a-defensive-framework-to-mitigate.html)

## 💥 Breaches & Leaks

  - **Google Confirms Gemini 4 AI Model Code Theft**: In an SEC Form 8-K filing, Alphabet disclosed a December 24–25 breach in which attackers used compromised employee credentials to access a standalone cloud testing environment and steal code for Gemini 4 Hydrogen and Carbon models. Google revoked access and confirmed no customer data, training datasets, or unreleased models were compromised. [More info](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/)

  - **Lantern VPN Breach Exposes Signing Keys and User Metadata**: A December intrusion into anti-censorship tool Lantern VPN compromised an employee machine, exposing user metadata and signing keys for Android, Linux, and Spark modules. While Linux and Google Play keys were rotated, direct-download Android APKs still rely on the leaked certificate to preserve update continuity, prompting warnings against third-party APK sources. [More info](https://thehackernews.com/2026/12/lantern-vpn-breach-exposed-android-and.html)

  - **Japan Suspends Online Services After My Number Portal Breach**: Japan's Digital Agency suspended passport, pension, driver's license, and corporate registration portals following unauthorized external access discovered December 19. The breach potentially exposed names and addresses of 300,000 individuals, along with national ID and bank details for roughly 9,000 people, with service restoration targeted for next month. [More info](https://www.bleepingcomputer.com/news/security/japan-suspends-some-online-services-after-my-number-portal-breach/)

## 📚 Others

  - **iOS 27 Connectivity Assist Bypasses Microsoft Defender Web Blocks**: Microsoft warned IT admins that Apple's new iOS 27 Connectivity Assist feature bypasses Microsoft Defender for Endpoint Web Protection by automatically failing over blocked Wi-Fi requests to cellular data. Until a platform fix arrives, organizations must instruct iPhone users to manually disable Connectivity Assist globally and per Wi-Fi network. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-defender-fails-to-block-malicious-sites-on-iphones/)

  - **Chainsaw 2.18.3 Hunts Windows Event Logs with Sigma Rules**: Darknet highlighted Chainsaw 2.18.3, a fast Rust-based forensic triage utility for hunting threats across Windows Event Logs using Sigma rules and built-in detection logic. The guide demonstrates installation and query execution while warning responders that outdated field mapping files can silently prevent loaded Sigma rules from triggering alerts. [More info](https://www.darknet.org.uk/2026/12/chainsaw-windows-event-log-sigma-hunting/)

-----

[⬅ Back to Archive](https://pranakn.github.io)
