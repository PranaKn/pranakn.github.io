---
title: "Cybersecurity Newsfeed - 17/12/26"
date: 2026-12-16 19:19:00 -0300
categories: [News]
permalink: /posts/news-17-12-26/
tags: [cybersecurity, vulnerabilities, threat-intelligence, breaches, malware]
pin: false
toc: true
comments: true
description: "Daily cybersecurity news covering vulnerabilities, adversaries, trends, breaches, and other notable security developments."
image:
  path: assets/img/posts/newsfeed-2026-12-17.png
  alt: Cybersecurity Newsfeed - 17/12/26
---

# Cybersecurity Newsfeed

## 📅 17/12/26

## 🛡️ Vulnerabilities

  - **CISA Adds 22 Actively Exploited Flaws to KEV Catalog**: CISA added 22 vulnerabilities to its Known Exploited Vulnerabilities catalog under BOD 26-04, covering critical network appliances, enterprise software, and operating systems. Highlights include Cisco ASA/FTD (`CVE-2026-131524`), Fortinet FortiWeb (`CVE-2026-142383`), SAP NetWeaver (`CVE-2026-120017`), Veeam Service Provider Console (`CVE-2026-58072`, `CVE-2026-58073`), F5 BIG-IP (`CVE-2026-41225`), Vercel Next.js (`CVE-2025-29927`), Grafana (`CVE-2025-4123`), Adobe Experience Manager (`CVE-2025-54249`), Microsoft Windows (`CVE-2026-145705`), and older Zyxel, Apple, Apache, Chromium, Argo CD, Liferay, ADOdb, and FileMaker flaws. [More info](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog)

  - **Critical FortiWeb Auth Bypass Exploited for Rogue Admins**: Threat actors are actively exploiting `CVE-2026-142383` (CVSS 9.8), a path traversal flaw in Fortinet FortiWeb's management GUI patched on December 9, to bypass authentication and create persistent backdoor administrator accounts. Lava Security observed attackers logging in via SSH to steal configuration backups containing password hashes and TLS private keys, and modifying WAF rules to expose internal applications. [More info](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/)

  - **Maximum-Severity SAP NetWeaver Flaw Actively Exploited**: Onapsis reported active exploitation of `CVE-2026-120017` (CVSS 10.0), a missing signature verification flaw in the SAML 2.0 Service Provider of SAP NetWeaver AS ABAP and ABAP Platform patched in November. Attackers developed custom automated tooling to send unsigned, forged SAML responses to the Assertion Consumer Service endpoint, impersonating privileged accounts like `DDIC` and `SAP*` for full system takeover. [More info](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-sap-netweaver.html)

  - **CISA Warns of Exploited VMware vCenter and ONLYOFFICE Flaws**: CISA added critical authentication bypass vulnerabilities in Broadcom VMware vCenter Server (`CVE-2026-123903`, CVSS 9.8) and ONLYOFFICE Workspace (`CVE-2026-142119`) to its KEV catalog with a December 18 federal patching deadline. An AI-assisted threat actor exploited the vCenter `vmdir` flaw to create a rogue `svcmon` SSO administrator account and dump SAML and Kerberos keys, while attackers abused disabled ASP.NET ViewState verification in ONLYOFFICE to deploy web shells. [More info](https://www.bleepingcomputer.com/news/security/cisa-warns-of-critical-vmware-vcenter-server-flaw-exploited-in-attacks/)

  - **24-Year-Old "Oracle24Shell" Flaw Allows Pre-Auth RCE**: Researchers disclosed "Oracle24Shell" (`CVE-2026-127507`, CVSS 9.8), a critical remote code execution bug hidden in Oracle Database's default configuration since version 9.2.0.1 in 2002. Residing in Oracle XML DB over TCP ports 8080 or 1521, malformed HTTP Authorization headers trigger an integer underflow and out-of-bounds memory write, allowing unauthenticated attackers to execute OS commands as the `oracle` service account. [More info](https://www.bleepingcomputer.com/news/security/24-year-old-oracle24shell-database-flaw-lets-remote-hackers-run-commands/)

  - **Linux Kernel "Dirty Wrap" Flaw Enables Root & Container Escape**: Security researcher Juan Agustin Niccolini disclosed "Dirty Wrap" (`CVE-2026-145930`), a Linux kernel `kTLS` vulnerability dating back to 2018 that allows unprivileged local users to overwrite the in-memory page cache of read-only binaries like `/bin/su` without altering files on disk. Exploitable across major distributions and capable of escaping default Docker containers when `kTLS` is loaded, the bug is patched in stable kernels `6.1.195`, `6.6.165`, `6.12.122`, `6.18.68`, and `7.3.9`. [More info](https://thehackernews.com/2026/12/new-linux-dirty-wrap-exploit-lets.html)

  - **GitLab Patches Critical ExifTool RCE Vulnerability**: GitLab released security updates (`19.6.4`, `19.5.11`, and `19.4.13`) to remediate `CVE-2026-151084`, a critical flaw in the bundled `Image::ExifTool` library affecting versions `13.20` through `13.67`. Specially crafted JSON objects embedded inside uploaded image metadata can trigger arbitrary Perl code execution during metadata tag-copying operations; administrators are advised to upgrade immediately and audit Workhorse logs for Perl runtime errors. [More info](https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html)

  - **Two More Acronis Backup cPanel Plugin Flaws Exploited**: Acronis warned that threat actors are actively exploiting two newly patched vulnerabilities—tracked internally as `SEC-12765` and `SEC-12778`—in targeted attacks against the Acronis Backup plugin for cPanel & WHM. Following earlier December exploitation of `CVE-2026-87887`, Acronis released hotfix build `1.9.3.1036`, advised version `1.9.4` users to downgrade temporarily, and urged admins to audit protection plans and rotate API credentials. [More info](https://www.helpnetsecurity.com/2026/12/16/acronis-backup-plugin-cpanel-vulnerabilities-exploited/)

## 🎯 Adversaries

  - **Redis Engineers' GitHub Accounts Hijacked in Supply Chain Attack**: Attackers compromised two Redis engineers' GitHub accounts on December 14 after breaching a test-management system the day prior, pushing 26 secret-dumping GitHub Actions workflows across nine repositories to target Linux package-signing keys. While no tampered releases were found, the intruder stole AWS keys, GitHub App private keys, and 8.4 MB of backup data from 26 entry-level customer databases, prompting Redis to disable Actions across 208 repositories. [More info](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)

  - **Julia Language CI Breached via Reused Sealing Key**: Threat actors breached the Julia programming language's continuous integration infrastructure after an ecosystem repository leaked a secret-sealing key previously exposed in May 2026. The attackers exfiltrated four AWS IAM keys, two PyPI tokens, an SSH deploy key, and a Cloudflare R2 key to attempt unauthorized AWS Bedrock inference; Julia confirmed packages remained untampered, revoked old signing keys, and urged upgrades to `1.13.5` or `1.10.14`. [More info](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html)

  - **"Pendlock" Rust Backdoor Requires Operator Approval to Run**: Bitdefender detailed "Pendlock," a modular Rust rewrite of the AuditTeam extortion group's OpsAgent backdoor deployed against UK and Italian organizations. Sideloaded into a suspended `msiexec.exe` process via a domain-keyed loader, the stager profiles the victim host and holds execution in a pending state until the C2 server approves and delivers a payload uniquely encrypted for that machine's computer name. [More info](https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html)

  - **19 Firefox Extensions Steal Banco do Brasil Corporate Logins**: Socket uncovered 19 malicious Firefox add-ons posing as official Banco do Brasil diagnostic tools across 89 versions on Mozilla's add-on store. Paired with vishing calls from fake support agents, the extensions inject fraudulent password screens, bypass Mozilla's Quarantined Domains protections, harvest `HttpOnly` cookies and one-time verification codes across arbitrary websites, and evade remote uninstall commands. [More info](https://hackread.com/19-firefox-extensions-support-tools-steal-bank-passwords/)

## 📈 Trends

  - **Rapid Release Cycles Create Untested Security Blind Spots**: High-cadence software delivery frequently relies on change-based testing that validates modified lines while ignoring unchanged downstream workflows relying on shared middleware like authentication or session handlers. Security and engineering teams can counter test drift and expanding blast radii without slowing releases by mapping regression suites to business-critical dependency graphs, enforcing expiration dates on quarantined tests, and combining canary rollouts with agentic test automation. [More info](https://hackread.com/blind-spot-rapid-releases-leaves-apps-exposed/)

  - **Internal Exposure Mapping Outweighs Raw KEV Deadlines**: With CISA's KEV Catalog surpassing 1,800 entries, RapidFort emphasizes that a security team's primary operational challenge is shrinking the "time to know" whether an exploited vulnerability actually exists in running, reachable production workloads. Relying on periodic scans and bloated container base images causes recurring CVEs, making continuous artifact inventories and stripped-down base images essential for risk-based remediation. [More info](https://www.bleepingcomputer.com/news/security/the-real-challenge-isnt-the-deadline-its-knowing-your-exposure/)

  - **Browser-Based Attacks Bypass Traditional EDR and SSE Controls**: An upcoming BleepingComputer and Nord Security webinar highlights how threat actors increasingly target enterprise web browsers via ClickFix lures, infostealers, session hijacking, OAuth abuse, and device-code phishing to compromise cloud accounts without deploying traditional malware. Closing these blind spots requires pairing traditional endpoint and network defenses with managed enterprise browsers, session protection, and phishing-resistant authentication. [More info](https://www.bleepingcomputer.com/news/security/webinar-how-browser-based-attacks-bypass-traditional-security-defenses/)

  - **Understanding Semiconductor and AI Hardware Supply Chain Dynamics**: A market breakdown of AI infrastructure equities explains how fabless designers like NVIDIA, contract foundries, integrated device manufacturers, and high-bandwidth memory suppliers operate under divergent margin structures and capital cycles. Because AI clusters depend equally on HBM, networking, power, and cooling, bottlenecks in packaging or electricity can constrain hardware deployments even amid surging demand. [More info](https://hackread.com/how-semiconductor-ai-hardware-shares-work/)

## 💥 Breaches & Leaks

  - **Hostelworld Breach Exposes Guest Bookings Used in WhatsApp Scams**: Travel booking platform Hostelworld disclosed a December 10 breach in which attackers exploited an IT vulnerability to access guest names, email addresses, phone numbers, booking dates, and property details. Although passwords and payment cards were not exposed, threat actors have been sending targeted WhatsApp phishing messages since December 12 using stolen reservation details to trick travelers into submitting card info. [More info](https://www.bleepingcomputer.com/news/security/hostelworld-data-breach-exposes-guest-bookings-contact-details/)

  - **Wave of Breaches Hits Major UK Retailers, Hotels, and Brokers**: Multiple prominent UK consumer brands disclosed data breaches in December 2026, including CDS Superstores (The Range, Wilko, Homebase), Sainsbury's Food to Order, Travelodge, Premier Inn, and Tesco delivery partner Stuart, exposing customer contact and order or stay details. Separately, Gumtree confirmed the theft of hashed account passwords, while investment platforms Hargreaves Lansdown and AJ Bell reported unauthorized access to client holdings and National Insurance numbers. [More info](https://hackread.com/uk-brands-range-travelodge-gumtree-sainsburys-breaches/)

  - **Resy Shuts Down Reservation Services After Security Incident**: American Express-owned dining platform Resy took its website, mobile apps, booking widgets, and restaurant-facing ResyOS software offline for over seven hours on December 16 after detecting suspicious system activity. The precautionary outage disrupted reservations across more than 25,000 venues while sister platform Tock remained operational; Resy has not yet confirmed whether customer or restaurant data was compromised. [More info](https://www.bleepingcomputer.com/news/security/resy-dining-reservation-service-taken-offline-after-security-incident/)

## 📚 Others

  - **Microsoft Fixes December Update Bug Breaking Windows Hello**: Microsoft resolved a known regression (`WI1588583`) caused by December 2026 security update `KB5135566` that broke Windows Hello facial recognition, fingerprint, and PIN sign-ins on Intune-managed Windows 11 devices enforcing the `EnableESSwithSupportedPeripherals` policy. IT administrators can restore normal authentication immediately by deploying Microsoft's Known Issue Rollback (KIR) Group Policy. [More info](https://www.bleepingcomputer.com/news/microsoft/microsoft-fixes-windows-hello-issues-caused-by-december-updates/)

  - **Aurascape Raises $55M and Launches Zero Bypass AI Security Platform**: Enterprise AI security startup Aurascape closed a $55 million Series B round—bringing total funding above $100 million—alongside launching its Zero Bypass AI Security Platform. Combining an endpoint agent, inline network proxy, and cloud API integrations under a single policy engine, the platform inspects prompts, responses, and MCP tool calls across shadow AI apps, CLI tools, and autonomous cloud agents. [More info](https://www.helpnetsecurity.com/2026/12/16/aurascape-zero-bypass-ai-security-platform/)

  - **HarborMind Debuts Self-Hosted Attack Path & Data Discovery Platform**: HarborMind launched its self-hosted Private Console and Neural Fleet platform to map identity-based attack paths to sensitive data across AWS, Azure, Microsoft 365, GitHub, Google Workspace, and file servers. Running entirely inside customer cloud environments via ephemeral, memory-only regional scanners and an air-gap-capable appliance VM, the platform correlates 180+ data classifiers with IAM change history without exposing infrastructure maps to a vendor SaaS. [More info](https://www.helpnetsecurity.com/2026/12/16/harbormind-private-console/)

  - **Vendict Expands AI Agents for Enterprise Third-Party Risk Management**: Following recognition from Gartner and IDC MarketScape, TPRM vendor Vendict expanded its AI-driven risk platform with automated Trust Center document collection, SaaS configuration and AI data-exposure monitoring, and plain-language dismissal rules. Powered by over 650 specialized document-auditing agents, the platform evaluates vendor evidence across security, privacy, compliance, legal, financial, and AI domains. [More info](https://hackread.com/vendict-closes-2026-with-gartner-and-idc-marketscape-recognition-and-expanded-ai-for-third-party-risk/)

-----

[⬅ Back to Archive](https://pranakn.github.io)
