# Tools by Category — Forensics, Reporting, Social Engineering, Hardware

## Contents
- Forensics
- Reporting Tools
- Social Engineering
- Hardware, RFID, and SDR

All package names verified against the Kali `kali-rolling` archive at time of writing.

## Forensics

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| Autopsy | `autopsy` | Digital forensics GUI | `sudo apt install autopsy` | GUI or `autopsy` |
| Sleuth Kit | `sleuthkit` | Disk/FS analysis CLI | `sudo apt install sleuthkit` | `fls image.dd`, `mmls image.dd` |
| Binwalk | `binwalk` | Firmware extraction | `sudo apt install binwalk` | `binwalk -Me firmware.bin` |
| Foremost | `foremost` | File carving | `sudo apt install foremost` | `foremost -i image.dd -o out` |
| TestDisk | `testdisk` | Partition recovery | `sudo apt install testdisk` | `testdisk image.dd` |
| PhotoRec | `testdisk` | File recovery | `sudo apt install testdisk` | `photorec image.dd` |
| Volatility3 | `volatility3` | Memory forensics | `sudo apt install volatility3` | `vol -f mem.dmp windows.pslist` |
| Yara | `yara` | Pattern matching | `sudo apt install yara` | `yara rules.yar file` |
| Rkhunter | `rkhunter` | Rootkit detection | `sudo apt install rkhunter` | `sudo rkhunter --check` |
| Chkrootkit | `chkrootkit` | Rootkit detection | `sudo apt install chkrootkit` | `sudo chkrootkit` |
| Guymager | `guymager` | Forensic imaging GUI | `sudo apt install guymager` | GUI |
| dc3dd | `dc3dd` | Forensics-grade dd | `sudo apt install dc3dd` | `sudo dc3dd if=/dev/sda of=image.dd` |
| Bulk Extractor | `bulk-extractor` | Bulk data carving | `sudo apt install bulk-extractor` | `bulk_extractor image.dd -o out` |
| Reglookup | `reglookup` | Windows registry | `sudo apt install reglookup` | `reglookup NTUSER.DAT` |
| Hashdeep | `hashdeep` | Recursive hashing | `sudo apt install hashdeep` | `hashdeep -r dir` |

Official docs: <https://www.kali.org/tools/autopsy/>,
<https://www.kali.org/tools/sleuthkit/>, <https://www.kali.org/tools/volatility3/>

## Reporting Tools

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| CherryTree | `cherrytree` | Hierarchical notes | `sudo apt install cherrytree` | GUI |
| Maltego | `maltego` | Link analysis | `sudo apt install maltego` | GUI |
| EyeWitness | `eyewitness` | Screenshot evidence | `sudo apt install eyewitness` | `eyewitness -f targets.txt` |
| Pipal | `pipal` | Password analysis | `sudo apt install pipal` | `pipal --wordlist file` |
| Dradis | `dradis` | Collaboration platform | `sudo apt install dradis` | `dradis-start` |
| Faraday | `faraday` | Pentest aggregation | `sudo apt install faraday` | `faraday-start` |
| RedEye | `redeye` | Pentest reporting | `sudo apt install redeye` | `redeye-start` |
| WitnessMe | `witnessme` | Web evidence capture | `sudo apt install witnessme` | `witnessme -f targets.txt` |
| Obsidian | `obsidian` | Markdown knowledge base | `sudo apt install obsidian` | GUI |

Official docs: <https://www.kali.org/tools/cherrytree/>,
<https://www.kali.org/tools/eyewitness/>, <https://www.kali.org/tools/maltego/>

## Social Engineering

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| SET | `set` | Social engineering toolkit | `sudo apt install set` | `sudo setoolkit` |
| Gophish | `gophish` | Phishing campaign | `sudo apt install gophish` | `gophish-start` |
| King Phisher | `king-phisher` (not in archive) | Phishing toolkit | not packaged; build from source | `king-phisher` |
| Wifiphisher | `wifiphisher` | Wi-Fi phishing | `sudo apt install wifiphisher` | `sudo wifiphisher` |
| Beef-XSS | `beef-xss` | Browser exploitation | `sudo apt install beef-xss` | `beef-xss-start` |

Legal note: phishing simulations require written authorization and must follow
the scope agreed with the client.

Official docs: <https://www.kali.org/tools/set/>,
<https://www.kali.org/tools/gophish/>

## Hardware / RFID / SDR

| Tool | Package | Purpose | Install | Core syntax |
| --- | --- | --- | --- | --- |
| HackRF tools | `hackrf` | SDR transmit/receive | `sudo apt install hackrf` | `hackrf_transfer -r out.bin` |
| GNU Radio | `gnuradio` | SDR framework | `sudo apt install gnuradio` | `gnuradio-companion` |
| URH | `urh` (not in archive) | Universal Radio Hacker | `pip install urh` | GUI |
| GQRX | `gqrx-sdr` | SDR receiver GUI | `sudo apt install gqrx-sdr` | GUI |
| Proxmark3 | `proxmark3` | RFID/NFC research | `sudo apt install proxmark3` | `pm3` |
| MFOC | `mfoc` | MIFARE Classic cracking | `sudo apt install mfoc` | `mfoc -P 500 -O dump.mfd` |
| MFCUK | `mfcuk` | MIFARE key recovery | `sudo apt install mfcuk` | `mfcuk -C -R -O dump.mfd` |
| Chameleon | `chameleon` (not in archive) | RFID emulator | not packaged; build from source | `chameleon` |
| Flipper tools | `qflipper` | Flipper Zero CLI | `sudo apt install qflipper` | `flipper` |
| nRF utilities | `nrfutil` (not in archive) | nRF firmware | `pip install nrfutil` | `nrfutil` |

Official docs: <https://www.kali.org/tools/hackrf/>,
<https://www.kali.org/tools/proxmark3/>, <https://www.kali.org/tools/urh/>

Hardware attacks require physical access to the target device and, for USB HID
payloads, the NetHunter full edition or external hardware such as a Teensy or
Flipper Zero.