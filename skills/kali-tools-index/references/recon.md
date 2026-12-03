# Tools by Category — Reconnaissance, Vulnerability, Web, Database

## Contents
- Information Gathering / Reconnaissance
- Vulnerability Analysis
- Web Application Analysis
- Database Assessment
- Password Attacks

All package names verified against the Kali `kali-rolling` archive at time of writing.

## Information Gathering / Reconnaissance

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Nmap | `nmap` | Port/service/host discovery | `sudo apt install nmap` | `nmap -sV -sC -p- 10.0.0.0/24` |
| Masscan | `masscan` | Internet-scale port scan | `sudo apt install masscan` | `masscan -p1-65535 10.0.0.0/24 --rate 1000` |
| theHarvester | `theharvester` | Email/subdomain harvesting | `sudo apt install theharvester` | `theHarvester -d example.com -b bing` |
| Amass | `amass` | In-scope asset mapping | `sudo apt install amass` | `amass enum -d example.com` |
| Recon-ng | `recon-ng` | Modular recon framework | `sudo apt install recon-ng` | `recon-ng -w workspace` |
| Maltego | `maltego` | Link analysis (GUI) | `sudo apt install maltego` | GUI |
| Dmitry | `dmitry` | Host enumeration | `sudo apt install dmitry` | `dmitry -winsep example.com` |
| DNSRecon | `dnsrecon` | DNS enumeration | `sudo apt install dnsrecon` | `dnsrecon -d example.com` |
| Subfinder | `subfinder` | Passive subdomain discovery | `sudo apt install subfinder` | `subfinder -d example.com` |
| WhatWeb | `whatweb` | Web technology fingerprint | `sudo apt install whatweb` | `whatweb https://example.com` |
| SNMP Check | `snmpcheck` | SNMP enumeration | `sudo apt install snmpcheck` | `snmp-check 10.0.0.5` |
| Enum4linux-ng | `enum4linux-ng` | SMB/NetBIOS enumeration | `sudo apt install enum4linux-ng` | `enum4linux-ng -A 10.0.0.5` |

Official docs: <https://www.kali.org/tools/nmap/>,
<https://www.kali.org/tools/masscan/>, <https://www.kali.org/tools/recon-ng/>

## Vulnerability Analysis

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Nikto | `nikto` | Web server scanner | `sudo apt install nikto` | `nikto -h https://example.com` |
| Nuclei | `nuclei` | Template-based scanner | `sudo apt install nuclei` | `nuclei -u https://example.com` |
| WPScan | `wpscan` | WordPress scanner | `sudo apt install wpscan` | `wpscan --url https://example.com` |
| OpenVAS / GVM | `gvm` | Full vulnerability scanner | `sudo apt install gvm` | `gvm-setup` then `gvm-start` |
| Lynis | `lynis` | Host hardening audit | `sudo apt install lynis` | `sudo lynis audit system` |
| PEASS | `peass` | Privilege escalation scripts | `sudo apt install peass` | `./linpeas.sh` / `./winPEASx64.exe` |
| Nmap NSE | `nmap` | Script-based vuln checks | `sudo apt install nmap` | `nmap --script vuln 10.0.0.5` |
| Skipfish | `skipfish` | Web app scanner | `sudo apt install skipfish` | `skipfish -o out http://example.com` |
| Wapiti | `wapiti` | Web app scanner | `sudo apt install wapiti` | `wapiti -u http://example.com` |

Official docs: <https://www.kali.org/tools/nikto/>,
<https://www.kali.org/tools/nuclei/>, <https://www.kali.org/tools/gvm/>

## Web Application Analysis

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Burp Suite | `burpsuite` | Web proxy/attack platform | `sudo apt install burpsuite` | GUI |
| OWASP ZAP | `zaproxy` | Web proxy/scanner | `sudo apt install zaproxy` | GUI or `zap.sh -cmd -quickurl ...` |
| Gobuster | `gobuster` | Content discovery | `sudo apt install gobuster` | `gobuster dir -u http://example.com -w /usr/share/wordlists/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt` |
| FFuF | `ffuf` | Fast web fuzzer | `sudo apt install ffuf` | `ffuf -u http://example.com/FUZZ -w wordlist` |
| SQLMap | `sqlmap` | SQL injection | `sudo apt install sqlmap` | `sqlmap -u "http://example.com/?id=1" --batch` |
| Wfuzz | `wfuzz` | Web fuzzer | `sudo apt install wfuzz` | `wfuzz -c -w wordlist http://example.com/FUZZ` |
| Dirsearch | `dirsearch` | Directory brute force | `sudo apt install dirsearch` | `dirsearch -u http://example.com` |
| Caido | `caido-cli` | Web proxy (CLI) | `sudo apt install caido-cli` | CLI |
| Commix | `commix` | Command injection | `sudo apt install commix` | `commix -u "http://example.com/?cmd=1"` |
| Wpscan | `wpscan` | WordPress | `sudo apt install wpscan` | `wpscan --url ...` |

Official docs: <https://www.kali.org/tools/burpsuite/>,
<https://www.kali.org/tools/sqlmap/>, <https://www.kali.org/tools/gobuster/>

## Database Assessment

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| SQLMap | `sqlmap` | SQL injection / DB takeover | `sudo apt install sqlmap` | `sqlmap -u URL --dbs` |
| SQLNinja | `sqlninja` | SQL injection to shell | `sudo apt install sqlninja` | `sqlninja -m test` |
| OSCanner | `oscanner` | Oracle assessment | `sudo apt install oscanner` | `oscanner -s host` |
| SQLite Browser | `sqlitebrowser` | SQLite inspection | `sudo apt install sqlitebrowser` | GUI |
| MySQL client | `mysql-client` | Direct DB access | `sudo apt install mysql-client` | `mysql -h host -u user -p` |
| MSSQL client | `impacket-scripts` | MS SQL via Impacket | `sudo apt install impacket-scripts` | `impacket-mssqlclient user:pass@host` |
| tnscmd10g | `tnscmd10g` | Oracle TNS probe | `sudo apt install tnscmd10g` | `tnscmd10g -h host` |

Official docs: <https://www.kali.org/tools/sqlmap/>,
<https://www.kali.org/tools/sqlninja/>

## Password Attacks

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| John the Ripper | `john` | Hash cracking (CPU) | `sudo apt install john` | `john --wordlist=rockyou.txt hash.txt` |
| Hashcat | `hashcat` | Hash cracking (GPU) | `sudo apt install hashcat` | `hashcat -m 0 -a 0 hash.txt wordlist` |
| Hydra | `hydra` | Network login brute force | `sudo apt install hydra` | `hydra -l user -P pass.txt ssh://host` |
| Medusa | `medusa` | Parallel login brute force | `sudo apt install medusa` | `medusa -h host -u user -P pass.txt -M ssh` |
| Ncrack | `ncrack` | Network auth cracking | `sudo apt install ncrack` | `ncrack -u user -P pass.txt host:22` |
| Crunch | `crunch` | Wordlist generation | `sudo apt install crunch` | `crunch 4 6 0123456789 -o list.txt` |
| CeWL | `cewl` | Site-specific wordlist | `sudo apt install cewl` | `cewl -w words.txt https://example.com` |
| HashID | `hashid` | Hash type identification | `sudo apt install hashid` | `hashid '$1$abc$...'` |
| SecLists | `seclists` | Wordlist collection | `sudo apt install seclists` | `/usr/share/seclists/` |
| Wordlists | `wordlists` | Base wordlist set | `sudo apt install wordlists` | `/usr/share/wordlists/` |
| Hashcat-utils | `hashcat-utils` | Hash helpers | `sudo apt install hashcat-utils` | `cap2hccapx.bin ...` |

Official docs: <https://www.kali.org/tools/john/>,
<https://www.kali.org/tools/hashcat/>, <https://www.kali.org/tools/hydra/>

Safety: brute-force and cracking only against credentials and systems you are
authorized to test.