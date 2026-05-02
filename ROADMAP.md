# NullAI Lab — Project Roadmap

> **67 Cybersecurity Projects** | Beginner → Advanced | Hands-On Security Engineering
>
> Status legend: `[ ]` Not started · `[~]` In progress · `[x]` Complete

---

## Table of Contents

- [Phase 1 — Beginner (Projects 1–23)](#phase-1--beginner-projects-123)
- [Phase 2 — Intermediate (Projects 24–46)](#phase-2--intermediate-projects-2446)
- [Phase 3 — Advanced (Projects 47–67)](#phase-3--advanced-projects-4767)
- [Milestone Summary](#milestone-summary)
- [Learning Tracks](#learning-tracks)

---

## Phase 1 — Beginner (Projects 1–23)

> Goal: Build foundational security tools, understand core protocols and concepts.
> Time per project: 2–14 hours.

| # | Status | Project | Tech | Est. Time | Key Topics |
|---|--------|---------|------|-----------|------------|
| 01 | `[x]` | [Simple Port Scanner](projects/01-simple-port-scanner/) | C++ | 4–5h | TCP sockets, async I/O, service detection |
| 02 | `[x]` | [Keylogger](projects/02-keylogger/) | Python | 4–5h | Event handling, file I/O, forensics ethics |
| 03 | `[x]` | [Caesar Cipher](projects/03-caesar-cipher/) | Python | 4–5h | Classical crypto, brute force, CLI design |
| 04 | `[x]` | [DNS Lookup CLI Tool](projects/04-dns-lookup-cli/) | Python | 6–7h | DNS protocol, WHOIS, reverse DNS |
| 05 | `[x]` | [Simple Vulnerability Scanner](projects/05-simple-vuln-scanner/) | Go | 12–14h | CVE databases, dependency scanning |
| 06 | `[x]` | [Metadata Scrubber Tool](projects/06-metadata-scrubber/) | Python | 10–12h | EXIF data, privacy protection, batch processing |
| 07 | `[x]` | [Network Traffic Analyzer](projects/07-network-traffic-analyzer/) | Python/C++ | 10–12h | Packet capture, protocol analysis, pcap |
| 08 | `[x]` | [Hash Cracker](projects/08-hash-cracker/) | C++ | 5–6h | Hash algorithms, dictionary attacks |
| 09 | `[x]` | [Steganography Multi-Tool](projects/09-steganography-multi-tool/) | Python | 8–10h | LSB encoding, QR, audio, PDF, unicode |
| 10 | `[x]` | [Ghost on the Wire](projects/10-ghost-on-the-wire/) | Python | 6–8h | ARP spoofing, MAC attacks, MITM detection |
| 11 | `[x]` | [Canary Token Generator](projects/11-canary-token-generator/) | Go | 8–10h | Honeytokens, deception defense, webhooks |
| 12 | `[x]` | [Security News Scraper](projects/12-security-news-scraper/) | Python | 10–14h | Web scraping, CVE parsing, DB storage |
| 13 | `[x]` | [Phishing Domain Generator & Quishing Scanner](projects/13-phishing-domain-quishing/) | Python | 6–8h | Typosquatting, homoglyphs, QR phishing |
| 14 | `[x]` | [SSH Brute Force Detector](projects/14-ssh-bruteforce-detector/) | Python | 2–4h | Log parsing, attack detection, iptables |
| 15 | `[x]` | [Simple C2 Beacon](projects/15-simple-c2-beacon/) | Python/React/Docker | 10–12h | C2 architecture, MITRE ATT&CK, WebSocket |
| 16 | `[x]` | [Base64 Encoder/Decoder](projects/16-base64-encoder-decoder/) | Python | 2h | Encoding formats, auto-detection, CLI |
| 17 | `[x]` | [Linux CIS Hardening Auditor](projects/17-linux-cis-hardening-auditor/) | Bash | 6–8h | CIS benchmarks, compliance scoring |
| 18 | `[x]` | [Systemd Persistence Scanner](projects/18-systemd-persistence-scanner/) | Go | 6–8h | Persistence mechanisms, systemd, cron |
| 19 | `[x]` | [Linux eBPF Security Tracer](projects/19-linux-ebpf-security-tracer/) | Python/C | 10–12h | eBPF, syscall tracing, BCC framework |
| 20 | `[x]` | [Trojan Application Builder](projects/20-trojan-app-builder/) | Python | 8–10h | Trojan anatomy, exfiltration, encryption |
| 21 | `[x]` | [DNS Sinkhole](projects/21-dns-sinkhole/) | Go | 10–12h | DNS protocol, blocklist management |
| 22 | `[x]` | [Firewall Rule Engine](projects/22-firewall-rule-engine/) | Python | 6–8h | iptables parsing, shadow detection, audit |
| 23 | `[x]` | [LLM Prompt Injection Firewall](projects/23-llm-prompt-injection-firewall/) | Python | 8–10h | AI security, prompt injection, three-layer detection |

**Phase 1 Progress:** 23 / 23 complete ✓

---

## Phase 2 — Intermediate (Projects 24–46)

> Goal: Build production-grade security tools, full-stack dashboards, and red team utilities.
> Time per project: 1–5 days.

| # | Status | Project | Tech | Est. Time | Key Topics |
|---|--------|---------|------|-----------|------------|
| 24 | `[x]` | [Payload Obfuscation Engine](projects/24-payload-obfuscation-engine/) | Go | 3–5 days | XOR, Caesar, Base64, zlib, UUID-array, pipeline |
| 25 | `[x]` | [SIEM Dashboard](projects/25-siem-dashboard/) | Python/Flask | 3–5 days | Log ingestion, correlation rules, REST API |
| 26 | `[x]` | [Token Abuse Playground](projects/26-token-abuse-playground/) | FastAPI/Python | 3–5 days | JWT exploitation, OAuth attacks, sessions |
| 27 | `[x]` | [Supply Chain Attack Simulator](projects/27-supply-chain-attack-simulator/) | Python | 2–4 days | Dependency confusion, PyPI security |
| 28 | `[x]` | [DDoS Mitigation Tool](projects/28-ddos-mitigation-tool/) | Go | 2–4 days | DDoS detection, rate limiting, anomalies |
| 29 | `[x]` | [Secrets Scanner](projects/29-secrets-scanner/) | Go | 1–2 days | Secret detection, entropy analysis, HIBP |
| 30 | `[x]` | [API Security Scanner](projects/30-api-security-scanner/) | FastAPI/Python | 3–5 days | OWASP API Top 10, GraphQL, ML fuzzing |
| 31 | `[x]` | [Wireless Deauth Detector](projects/31-wireless-deauth-detector/) | Rust | 2–4 days | WiFi security, packet sniffing, 802.11 |
| 32 | `[x]` | [Credential Enumeration](projects/32-credential-enumeration/) | Nim | 2–4 days | Post-exploitation, browser forensics |
| 33 | `[x]` | [Binary Analysis Tool](projects/33-binary-analysis-tool/) | Python | 3–5 days | Disassembly, string extraction, malware |
| 34 | `[x]` | [Chaos Engineering Security Tool](projects/34-chaos-engineering-security/) | Go | 3–5 days | Resilience testing, credential spraying |
| 35 | `[x]` | [Credential Rotation Enforcer](projects/35-credential-rotation-enforcer/) | Python | 2–4 days | Secret rotation, compliance dashboards |
| 36 | `[x]` | [Race Condition Exploiter](projects/36-race-condition-exploiter/) | Python/FastAPI | 3–5 days | TOCTOU attacks, double-spend bugs |
| 37 | `[x]` | [Self-Hosted Shodan Clone](projects/37-self-hosted-shodan-clone/) | Go | 3–5 days | Service fingerprinting, OSINT, scanning |
| 38 | `[x]` | [JA3/JA4 TLS Fingerprinting](projects/38-ja3-ja4-tls-fingerprinting/) | Rust | 2–4 days | TLS handshake analysis, bot detection |
| 39 | `[x]` | [Mobile App Security Analyzer](projects/39-mobile-app-security-analyzer/) | Python | 3–5 days | APK/IPA analysis, OWASP Mobile Top 10 |
| 40 | `[x]` | [DLP Scanner](projects/40-dlp-scanner/) | Python | 2–4 days | PII detection, GDPR/HIPAA compliance |
| 41 | `[ ]` | [Lua/Nginx Edge Backend](projects/41-lua-nginx-edge-backend/) | Lua/Nginx | 3–5 days | Edge computing, OpenResty, WAF |
| 42 | `[ ]` | [Privesc Playground](projects/42-privesc-playground/) | Python | 3–5 days | 20+ privesc techniques, SUID, sudo abuse |
| 43 | `[ ]` | [SBOM Generator & Vulnerability Matcher](projects/43-sbom-generator/) | Go | 2–4 days | SPDX, CycloneDX, CVE matching |
| 44 | `[ ]` | [Subdomain Takeover Scanner](projects/44-subdomain-takeover-scanner/) | Go | 2–4 days | DNS enumeration, CNAME analysis |
| 45 | `[ ]` | [GraphQL Security Tester](projects/45-graphql-security-tester/) | Python | 2–4 days | Introspection attacks, query depth DoS |
| 46 | `[ ]` | [Docker Security Audit](projects/46-docker-security-audit/) | Go/Docker | 1–2 days | CIS Docker benchmarks, container security |

**Phase 2 Progress:** 17 / 23 complete

---

## Phase 3 — Advanced (Projects 47–67)

> Goal: Build enterprise-grade platforms, ML-powered tools, and cutting-edge security research.
> Time per project: 1–4 weeks.

| # | Status | Project | Tech | Est. Time | Key Topics |
|---|--------|---------|------|-----------|------------|
| 47 | `[ ]` | [API Rate Limiter](projects/47-api-rate-limiter/) | Python/Redis | 1 week | Token bucket, distributed systems, Redis |
| 48 | `[ ]` | [Encrypted Chat Application](projects/48-encrypted-chat-app/) | FastAPI/SolidJS/PostgreSQL | 1–2 weeks | Signal Protocol, Double Ratchet, WebAuthn |
| 49 | `[ ]` | [Exploit Development Framework](projects/49-exploit-dev-framework/) | C++ | 3–4 weeks | Exploit dev, payload generation, plugins |
| 50 | `[ ]` | [AI Threat Detection](projects/50-ai-threat-detection/) | FastAPI/React/PyTorch | 3–4 weeks | ML ensemble (AE+RF+IF), ONNX, real-time |
| 51 | `[ ]` | [Bug Bounty Platform](projects/51-bug-bounty-platform/) | FastAPI/React/PostgreSQL | 2–3 weeks | VDP workflow, CVSS scoring, full-stack |
| 52 | `[ ]` | [Cloud Security Compliance Dashboard](projects/52-cloud-security-compliance-dashboard/) | Go/React/AWS | 2–3 weeks | CIS, SOC2, HIPAA, drift detection |
| 53 | `[ ]` | [Malware Analysis Platform](projects/53-malware-analysis-platform/) | Rust/Docker | 2–3 weeks | Sandboxing, YARA rules, IOC extraction |
| 54 | `[ ]` | [Quantum Resistant Encryption](projects/54-quantum-resistant-encryption/) | Python | 3–4 weeks | Post-quantum crypto, Kyber, Dilithium |
| 55 | `[ ]` | [Zero Day Vulnerability Scanner](projects/55-zero-day-vuln-scanner/) | Rust/C | 2–3 weeks | Coverage-guided fuzzing, crash triage |
| 56 | `[ ]` | [Distributed Password Cracker](projects/56-distributed-password-cracker/) | C++/CUDA | 3–4 weeks | GPU acceleration, distributed systems |
| 57 | `[ ]` | [Kernel Rootkit Detection](projects/57-kernel-rootkit-detection/) | Rust | 2–3 weeks | Kernel internals, memory forensics |
| 58 | `[ ]` | [Blockchain Smart Contract Auditor](projects/58-blockchain-smart-contract-auditor/) | Python/Solidity | 3–4 weeks | Solidity static analysis, reentrancy |
| 59 | `[ ]` | [Adversarial ML Attacker](projects/59-adversarial-ml-attacker/) | Python/TensorFlow | 3–4 weeks | FGSM, DeepFool, model robustness |
| 60 | `[ ]` | [Advanced Persistent Threat Simulator](projects/60-apt-simulator/) | Go | 3–4 weeks | Multi-stage APT, lateral movement, C2 |
| 61 | `[ ]` | [Hardware Security Module Emulator](projects/61-hsm-emulator/) | C | 2–3 weeks | HSM, PKCS#11, cryptographic operations |
| 62 | `[ ]` | [Network Covert Channel](projects/62-network-covert-channel/) | Rust | 3–4 weeks | Covert channels, exfiltration techniques |
| 63 | `[ ]` | [Automated Penetration Testing](projects/63-automated-pentest/) | Python | 3–4 weeks | Full pentest pipeline, recon to report |
| 64 | `[ ]` | [Haskell Reverse Proxy](projects/64-haskell-reverse-proxy/) | Haskell | 2–3 weeks | Functional programming, WAF middleware |
| 65 | `[ ]` | [Monitor the Situation Dashboard](projects/65-monitor-the-situation-dashboard/) | Python/React | 3–4 weeks | Threat intel, MITRE ATT&CK, OSINT feeds |
| 66 | `[ ]` | [Honeypot Network](projects/66-honeypot-network/) | Go/React/Docker | 2–3 weeks | Honeypot deployment, attacker behavior |
| 67 | `[ ]` | [Supply Chain Security Analyzer](projects/67-supply-chain-security-analyzer/) | Go | 2–3 weeks | Dependency analysis, malicious packages |

**Phase 3 Progress:** 0 / 21 complete

---

## Milestone Summary

| Phase | Projects | Status | Priority |
|-------|----------|--------|----------|
| Phase 1 — Beginner | 1–23 | `[x]` 23/23 ✓ | **COMPLETE** |
| Phase 2 — Intermediate | 24–46 | `[~]` 16/23 | **In progress** |
| Phase 3 — Advanced | 47–67 | `[ ]` 0/21 | After Phase 2 |
| **Total** | **67** | **39/67** | |

---

## Learning Tracks

Pick a track to guide which projects to prioritize:

### Track A — SOC Analyst / Blue Team
> Focus: Detection, monitoring, incident response
Projects: `07` `12` `14` `17` `25` `29` `35` `40` `50` `52` `53` `57` `65` `66`

### Track B — Penetration Tester / Red Team
> Focus: Offensive tools, exploit dev, post-exploitation
Projects: `01` `02` `08` `10` `13` `15` `20` `24` `27` `32` `36` `42` `49` `60` `62` `63`

### Track C — Security Engineer / AppSec
> Focus: Secure systems, APIs, cryptography
Projects: `03` `06` `09` `11` `22` `23` `26` `30` `41` `43` `47` `48` `54` `58` `61` `64`

### Track D — Security Researcher / Malware Analyst
> Focus: Reverse engineering, binary analysis, research
Projects: `19` `20` `31` `33` `38` `39` `53` `55` `56` `57` `59`

### Track E — Cloud & DevSecOps
> Focus: Cloud security, containers, supply chain
Projects: `05` `18` `21` `27` `28` `34` `43` `44` `46` `51` `52` `66` `67`

---

*Last updated: 2026-04-28 | NullAI Lab*
