# Nmap Local Network Scan (Lab Environment)

## Objective
Perform a TCP SYN scan on a local network range to identify live hosts and open ports.

## Tools Used
- Kali Linux
- Nmap
- Metasploitable2 (intentionally vulnerable VM)

## Methodology

### 1. Identify Network Range
Used:
ip a

Network range identified: 192.168.100.0/24

### 2. Host Discovery
nmap -sn 192.168.100.0/24

### 3. TCP SYN Scan
sudo nmap -sS 192.168.100.10

### 4. Service Version Detection
sudo nmap -sS -sV 192.168.100.10

### 5. Save Results
sudo nmap -sS -sV 192.168.100.10 -oN service_scan.txt
nmap -sn 192.168.100.0/24 -oN host_discovery.txt

## Findings
- Port 21 – FTP
- Port 22 – SSH
- Port 80 – HTTP
- Port 3306 – MySQL
(Multiple additional services detected)

## Risk Analysis
- FTP may allow anonymous access
- SSH exposed to brute-force attacks
- Web services may contain outdated vulnerabilities
- Database service exposed internally

## Disclaimer
All scans were performed in a self-created isolated virtual lab environment using intentionally vulnerable systems. No unauthorized networks were scanned.
