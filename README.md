# Cybersecurity-Task-2-OpenVAS
# OpenVAS Vulnerability Assessment — Task 2

## Target & Tools
- Target: 127.0.0.1 / Metasploitable Lab
- Tools: Nmap, Greenbone / OpenVAS (Kali Linux)

## Nmap Findings
- Open Port: 5432/tcp (postgresql — PostgreSQL DB)
- Checked Ports: 21/tcp, 22/tcp, 80/tcp (closed on localhost)

## OpenVAS Findings
- Scan Status: Done
- Report exported and reviewed from Greenbone Web UI

## Remediation
- Restrict database port (5432) access only to authorized local services.
- Keep OS, PostgreSQL, and security patches updated.
