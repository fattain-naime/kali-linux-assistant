# Tools by Category — Wireless, Reverse Engineering, Exploitation, Sniffing

## Contents
- Wireless Attacks
- Reverse Engineering
- Exploitation Tools
- Sniffing and Spoofing
- Post Exploitation

All package names verified against the Kali `kali-rolling` archive at time of writing.

## Wireless Attacks

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Aircrack-ng | `aircrack-ng` | Wi-Fi suite (monitor, crack) | `sudo apt install aircrack-ng` | `sudo airmon-ng start wlan0` |
| Reaver | `reaver` | WPS PIN attack | `sudo apt install reaver` | `sudo reaver -i wlan0mon -b AP -vv` |
| Wifite | `wifite` | Automated Wi-Fi attack | `sudo apt install wifite` | `sudo wifite` |
| Kismet | `kismet` | Wireless detection/sniffing | `sudo apt install kismet` | `sudo kismet` |
| Bettercap | `bettercap` | Network attack framework | `sudo apt install bettercap` | `sudo bettercap -iface wlan0` |
| Airgeddon | `airgeddon` | Wi-Fi attack menu | `sudo apt install airgeddon` | `sudo airgeddon` |
| Wifiphisher | `wifiphisher` | Evil twin portal | `sudo apt install wifiphisher` | `sudo wifiphisher` |
| Fern | `fern-wifi-cracker` | GUI Wi-Fi cracker | `sudo apt install fern-wifi-cracker` | GUI |
| Pixiewps | `pixiewps` | WPS Pixie Dust attack | `sudo apt install pixiewps` | `pixiewps -a -n -e ...` |
| Cowpatty | `cowpatty` | WPA handshake cracking | `sudo apt install cowpatty` | `cowpatty -f wordlist -r cap -s SSID` |
| MDK3 | `mdk3` | Wi-Fi DoS / deauth | `sudo apt install mdk3` | `mdk3 wlan0mon d` |
| Spooftooph | `spooftooph` | BT address spoofing | `sudo apt install spooftooph` | `spooftooph -i hci0 -a AA:BB:...` |

Requirement: monitor mode and frame injection require a supported chipset and,
on NetHunter, the full custom-kernel edition. Rootless and Lite cannot do Wi-Fi
injection. See the `kali-nethunter-limitations` skill.

Official docs: <https://www.kali.org/tools/aircrack-ng/>,
<https://www.kali.org/tools/reaver/>, <https://www.kali.org/tools/wifite/>

## Reverse Engineering

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Ghidra | `ghidra` | Decompiler / RE suite | `sudo apt install ghidra` | GUI or `analyzeHeadless` |
| Radare2 | `radare2` | RE framework | `sudo apt install radare2` | `r2 -A ./binary` |
| Cutter | `rizin-cutter` | Radare2 GUI | `sudo apt install rizin-cutter` | GUI |
| GDB | `gdb` | Debugger | `sudo apt install gdb` | `gdb ./binary` |
| GDB Multiarch | `gdb-multiarch` | Cross-arch debug | `sudo apt install gdb-multiarch` | `gdb-multiarch ./armbinary` |
| apktool | `apktool` | APK decompile/rebuild | `sudo apt install apktool` | `apktool d app.apk` |
| jadx | `jadx` | Java decompiler | `sudo apt install jadx` | `jadx -d out app.apk` |
| dex2jar | `dex2jar` | Dalvik to JAR | `sudo apt install dex2jar` | `d2j-dex2jar.sh app.apk` |
| Bytecode Viewer | `bytecode-viewer` | Java RE GUI | `sudo apt install bytecode-viewer` | GUI |
| Ltrace | `ltrace` | Library call tracer | `sudo apt install ltrace` | `ltrace ./binary` |
| Strace | `strace` | Syscall tracer | `sudo apt install strace` | `strace -f ./binary` |
| Frida | `frida` (not in archive) | Dynamic instrumentation | `pip install frida-tools` | `frida -U -f com.app` |
| Objection | `objection` (not in archive) | Runtime mobile explore | `pipx install objection` | `objection -g com.app explore` |
| Rizin | `rizin` | RE framework | `sudo apt install rizin` | `rizin -A ./binary` |

Official docs: <https://www.kali.org/tools/ghidra/>,
<https://www.kali.org/tools/radare2/>, <https://www.kali.org/tools/apktool/>

## Exploitation Tools

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Metasploit | `metasploit-framework` | Exploitation framework | `sudo apt install metasploit-framework` | `msfconsole` |
| Armitage | `armitage` | Metasploit GUI | `sudo apt install armitage` | GUI |
| Searchsploit | `exploitdb` | Offline exploit search | `sudo apt install exploitdb` | `searchsploit apache 2.4` |
| Impacket | `impacket-scripts` | Protocol exploits | `sudo apt install impacket-scripts` | `impacket-psexec user:pass@host` |
| SQLMap | `sqlmap` | SQL injection exploitation | `sudo apt install sqlmap` | `sqlmap -u URL --dbs` |
| Commix | `commix` | Command injection | `sudo apt install commix` | `commix -u URL` |
| Routersploit | `routersploit` | Router exploits | `sudo apt install routersploit` | `rsf.py` |
| Webshells | `webshells` | Web shell collection | `sudo apt install webshells` | `/usr/share/webshells/` |
| Powersploit | `powersploit` | PowerShell post-ex | `sudo apt install powersploit` | `Import-Module ...` |
| Nishang | `nishang` | PowerShell scripts | `sudo apt install nishang` | `powershell -ep bypass -File ...` |
| Veil | `veil` (not in archive) | Payload evasion | not packaged; build from source | `veil` |
| Donut | `donut` | Shellcode generator | `sudo apt install donut` | `donut -f payload.exe` |

Official docs: <https://www.kali.org/tools/metasploit-framework/>,
<https://www.kali.org/tools/impacket/>, <https://www.kali.org/tools/exploitdb/>

## Sniffing and Spoofing

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Wireshark | `wireshark` | Packet analyzer (GUI) | `sudo apt install wireshark` | GUI |
| Tcpdump | `tcpdump` | CLI packet capture | `sudo apt install tcpdump` | `sudo tcpdump -i eth0 -w cap.pcap` |
| Dsniff | `dsniff` | Sniffing suite | `sudo apt install dsniff` | `sudo dsniff -i eth0` |
| Ettercap | `ettercap-text-only` | MITM / sniffing | `sudo apt install ettercap-text-only` | `sudo ettercap -T -q -i eth0` |
| Bettercap | `bettercap` | MITM framework | `sudo apt install bettercap` | `sudo bettercap -iface eth0` |
| Arpspoof | `dsniff` | ARP spoofing | `sudo apt install dsniff` | `sudo arpspoof -i eth0 -t target gateway` |
| Macchanger | `macchanger` | MAC spoofing | `sudo apt install macchanger` | `sudo macchanger -r eth0` |
| Netsniff-ng | `netsniff-ng` | Fast sniffer | `sudo apt install netsniff-ng` | `netsniff-ng -i eth0` |
| Tcpflow | `tcpflow` | TCP stream reassembly | `sudo apt install tcpflow` | `tcpflow -i eth0` |
| Scapy | `python3-scapy` | Packet crafting | `sudo apt install python3-scapy` | `scapy` |
| Responder | `responder` | LLMNR/NBT-NS poison | `sudo apt install responder` | `sudo responder -I eth0` |
| Mitmproxy | `mitmproxy` | TLS-intercepting proxy | `sudo apt install mitmproxy` | `mitmproxy` |

Official docs: <https://www.kali.org/tools/wireshark/>,
<https://www.kali.org/tools/tcpdump/>, <https://www.kali.org/tools/bettercap/>

## Post Exploitation

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Mimikatz | `mimikatz` | Windows credential theft | `sudo apt install mimikatz` | `mimikatz # sekurlsa::logonpasswords` |
| NetExec | `netexec` | Network exploitation | `sudo apt install netexec` | `nxc smb host -u user -p pass` |
| CrackMapExec | `crackmapexec` | Network exploitation (legacy) | `sudo apt install crackmapexec` | `crackmapexec smb host -u u -p p` |
| Evil-WinRM | `evil-winrm` | WinRM shell | `sudo apt install evil-winrm` | `evil-winrm -i host -u user -p pass` |
| Impacket | `impacket-scripts` | Protocol toolset | `sudo apt install impacket-scripts` | `impacket-psexec ...` |
| BloodHound | `bloodhound` | AD graph analysis | `sudo apt install bloodhound` | GUI + `bloodhound-python -u u -p p -d dom` |
| Certipy | `certipy-ad` | AD CS abuse | `sudo apt install certipy-ad` | `certipy find -u user@dom -p pass` |
| PEASS | `peass` | Privesc enumeration | `sudo apt install peass` | `./linpeas.sh` |
| Chisel | `chisel` | TCP/UDP tunnel | `sudo apt install chisel` | `chisel server -p 8080` |
| Ligolo-ng | `ligolo-ng` | Reverse tunnel | `sudo apt install ligolo-ng` | `proxy -selfcert` |
| Proxychains4 | `proxychains4` | Proxy pivot | `sudo apt install proxychains4` | `proxychains4 nmap ...` |
| Socat | `socat` | Relay | `sudo apt install socat` | `socat TCP-LISTEN:4444,fork EXEC:/bin/sh` |

Official docs: <https://www.kali.org/tools/mimikatz/>,
<https://www.kali.org/tools/netexec/>, <https://www.kali.org/tools/bloodhound/>

Safety: post-exploitation actions (credential dumping, lateral movement,
persistence) are only lawful on systems you are explicitly authorized to test.