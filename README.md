# Email-Bounty v4.0
![email-bounty preview](email-bounty.jpg)

<p align="center">
  <strong>Professional Email Intelligence Platform – Cyberpunk Neon Edition</strong><br>
  <em>"Uncover the digital footprint behind every email." – Mr.X</em>
</p>

## Introduction
Email-Bounty v4.0 is an advanced email intelligence and OSINT platform designed for security researchers, penetration testers, and digital forensics professionals. It aggregates data from **50+ free and public sources**—including DNS, WHOIS, SSL, Shodan, GitHub, Gravatar, HaveIBeenPwned, LeakCheck, DeHashed, Hunter.io, EmailRep, and 50+ social platforms—to produce a comprehensive risk report for any email address. The tool features an enhanced **No-API mode** that works without any registration, plus full API integration for maximum depth. With its cyberpunk neon interface, Email-Bounty runs smoothly on **Termux (Android)**, Linux, Windows, and Kali Linux—**no root required**.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Email-bounty.git
$ cd Email-bounty
$ python3 install.py
```

## Run manually
```bash
$ python3 email-bounty.py
```

## Features
- **50+ Data Sources** – DNS, WHOIS, SSL, Shodan, HIBP, LeakCheck, DeHashed, Hunter, EmailRep, Firefox Monitor, Gravatar, GitHub, GitLab, Bitbucket, and 50+ platforms.
- **Enhanced No-API Mode** – Full scan using 30+ free/public sources without any API keys.
- **Breach & Paste Search** – HaveIBeenPwned, LeakCheck, DeHashed, Firefox Monitor, and pastes.
- **DNS Intelligence** – MX, A, AAAA, NS, TXT, SPF, DKIM, DMARC, DNSSEC, BIMI.
- **Domain Reputation** – TLD analysis, domain age, disposable detection, security flags.
- **IP & ASN Intel** – Geolocation, reverse DNS, abuse score via AbuseIPDB.
- **Shodan Integration** – Open ports, CVEs, banners on mail server.
- **EmailRep & Hunter** – Reputation score and verification.
- **Gravatar & GitHub** – Profile, avatar, linked accounts, repos, orgs, languages.
- **Platform Footprint** – 50+ social media & developer platforms with username correlation.
- **Risk Scoring** – Automated threat assessment with weighted flags.
- **Bulk Scanning** – Scan multiple emails from a file.
- **Export Reports** – Save results as JSON or CSV.
- **Cyberpunk UI** – Neon colors, progress bars, and Rich-powered tables.
- **Termux Optimized** – Works flawlessly on Android without root.

## Menu Options
| #  | Option | Description |
|----|--------|-------------|
| 1  | Start Email Scan | Full OSINT scan on a single email address |
| 2  | Bulk Scan | Scan multiple emails from a file (one per line) |
| 3  | API Key Setup | Configure API keys for enhanced scanning power |
| 4  | Scan Without API Key [ENHANCED] | Full scan using 30+ free/public sources – no API needed! |
| 5  | About / Help | Learn about features and usage |
| 6  | Reset API Keys | Delete all saved API keys permanently |
| 7  | Quick Email Reputation | Fast email check via Disify (format, disposable, DNS) |
| 8  | Exit | Quit the program |

## Command-Line Usage
```bash
# Interactive mode
python3 email-bounty.py

# Scan a single email
python3 email-bounty.py -e target@example.com

# Bulk scan
python3 email-bounty.py --bulk emails.txt

# No-API enhanced scan
python3 email-bounty.py --no-api -e target@example.com

# Export results as JSON or CSV
python3 email-bounty.py -e target@example.com --export json
python3 email-bounty.py --bulk emails.txt --export csv
```

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 email-bounty.py` to start the interactive menu.
3. **For a single scan** – choose option 1, enter the target email, and optionally skip platform scan for speed.
4. **For bulk scanning** – choose option 2 and provide a file path containing one email per line.
5. **No-API mode** – choose option 4 for an enhanced scan that requires no API keys.
6. **API keys** (optional) – use option 3 to configure keys for HIBP, Shodan, LeakCheck, AbuseIPDB, DeHashed, and Hunter. Keys are saved securely in `~/.email-bounty/apikeys.json`.
7. **Review the report** – a detailed report with risk score, breaches, profiles, and platform footprints is displayed.
8. **Export results** – select JSON or CSV when prompted, or use the `--export` flag in CLI mode.

## Observation
This tool is intended for **educational and authorized security research purposes only**. Always obtain proper authorization before scanning any email address or domain. The author is not responsible for any misuse, damage, or legal consequences arising from the use of this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-User%20Bounty-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>