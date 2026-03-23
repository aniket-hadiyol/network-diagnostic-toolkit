# 🌐 Network Diagnostic Toolkit

> A command-line toolkit for real-world network troubleshooting — ping sweeps, DNS resolution, port scanning, traceroute, and full connectivity health reports.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python)
![Bash](https://img.shields.io/badge/Bash-Scripts-4EAA25?style=flat-square&logo=gnubash)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

## 📌 Overview
Automates the network diagnostic steps an IT Support technician performs during triage — reducing a 20-minute manual process to a single command.

## ✨ Features
| Tool | What It Does |
|---|---|
| `ping_sweep.py` | Sweeps a subnet and reports live hosts |
| `dns_lookup.py` | Forward and reverse DNS resolution |
| `port_scanner.py` | Checks common IT ports (22, 80, 443, 3389, 445) |
| `traceroute.py` | Maps route to destination with latency per hop |
| `connectivity_check.py` | Full health report: DNS + gateway + internet |

## 🚀 Quick Start
```bash
git clone https://github.com/aniket-hadiyol/network-diagnostic-toolkit.git
cd network-diagnostic-toolkit
pip install -r requirements.txt
python tools/connectivity_check.py --target 8.8.8.8
python tools/dns_lookup.py --host google.com
python tools/port_scanner.py --host 192.168.1.1 --ports 22,80,443,3389
```

## 📋 Sample Output
```
========================================
  NETWORK DIAGNOSTIC REPORT
  Target: 192.168.1.1
========================================
[✓] Gateway Ping        8.3ms     PASS
[✓] DNS Resolution      google.com → 142.250.80.46   PASS
[✓] Internet Reachable  8.8.8.8   PASS
[✓] Port 443 (HTTPS)    OPEN
[✓] Port 3389 (RDP)     OPEN
[✗] Port 22 (SSH)       CLOSED
OVERALL STATUS: HEALTHY (5/6 checks passed)
========================================
```

## 💼 Resume Impact
- Demonstrates TCP/IP, DNS, and port knowledge
- Shows ability to automate repetitive diagnostic tasks
- Mirrors real Tier 1 / Tier 2 troubleshooting procedures

*Built by [Aniket Hadiyol](https://github.com/aniket-hadiyol) · Toronto, ON*
