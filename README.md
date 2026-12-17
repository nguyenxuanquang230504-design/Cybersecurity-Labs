# Cybersecurity Labs

Hands-on security labs and course reports by **Nguyễn Xuân Quang**, final-year Information Security student at PTIT
(Posts and Telecommunications Institute of Technology), focused on SOC / blue-team work.

## Featured project — SOC-AIsoar-HybridRAG (graduation thesis)

An advisory-only, AI-assisted SOAR platform for SOC L1/L2 analysts:
Wazuh alerts → validation and deduplication → durable PostgreSQL queue → rules + Hybrid RAG
(MITRE ATT&CK, Sigma, NVD/CISA, playbooks; BM25 + ChromaDB + Neo4j) + Google Gemini → recommendation
→ Four-Eyes human approval. Team of 3, Jul–Dec 2026.

Repository: <https://github.com/hallo235/SOC-AIsoar-HybridRAG>

## Labs in this repository

| Lab | Topic | Tools | Report |
|---|---|---|---|
| EDR deployment with Wazuh | Wazuh manager/indexer/dashboard on Ubuntu, Windows 10 agent, PowerShell logging, security events, EICAR test | Wazuh 4.7, Ubuntu Server, Windows 10 | [docx](lab/Nghiên%20cứu%20triển%20khai%20giải%20pháp%20EDR%20(Endpoint%20Detection%20and%20Response)%20sử%20dụng%20wazuh.docx) |
| Web application testing with OWASP ZAP | Juice Shop in Docker, ZAP proxy, custom passive scan script for SQLi / XSS / brute force | OWASP ZAP, Docker, Firefox | [docx](lab/Demo%20với%20owasp.docx) |
| Authorized penetration test (course project, team of 5) | Node.js/Express + MongoDB behind Palo Alto 11: NoSQL injection, SSJI → RCE, privilege escalation, persistence, internal recon (my part: post-exploitation and recon) | Palo Alto NGFW, Nmap/NSE, Linux | [docx](lab/D22N3G10%20-%20Báo%20cáo%20bài%20tập%20lớn%20(1).docx) |
| Client-to-site VPN | OpenVPN server on a cloud Ubuntu host, Windows clients, firewall and NAT | OpenVPN, easy-rsa, UFW, iptables | [docx](lab/TRIỂN%20KHAI%20HỆ%20THỐNG%20VPN%20CLIENT-TO-SITE%20VỚI%20CLOUD%20SERVER%20VÀ%20WINDOWS%20CLIENTS.docx) |
| Firewall overview (Network Security course, group 7) | Firewall types, components, limitations and real-world use | — | [docx](lab/Báo_cáo_ATM_nhóm_7.docx) |

All offensive work was done in isolated lab environments with authorization, and every lab was restored to its
baseline afterwards.

Reports are in Vietnamese.

## Contact

GitHub: [nguyenxuanquang230504-design](https://github.com/nguyenxuanquang230504-design)
