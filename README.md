# 🔬 NetSniff — TCP/IP Packet Analyzer

> A real-time network packet capture and analysis tool built with Python & Scapy.  
> **Portfolio Project** for Google Network Operations Residency Program (2026)

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python)
![Scapy](https://img.shields.io/badge/Scapy-2.5+-green?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## 🖥️ Live Demo

👉 **[View Interactive Demo](https://yourusername.github.io/netsniff-packet-analyzer)**  
*(Replace with your GitHub Pages link)*

---

## 📌 What It Does

NetSniff captures and analyzes live network traffic at the protocol level — similar to Wireshark but CLI-driven and scriptable. It parses TCP, UDP, ICMP, and ARP packets in real time, extracts header fields, and exports results to JSON for further analysis.

---

## ⚙️ Features

- ✅ Real-time packet capture using Scapy
- ✅ Protocol parsing — TCP, UDP, ICMP, ARP
- ✅ TCP flag decoding (SYN, ACK, FIN, RST)
- ✅ BPF filter support (same syntax as tcpdump)
- ✅ Per-protocol statistics on exit
- ✅ JSON export for offline analysis
- ✅ Multi-interface support (eth0, wlan0, lo)
- ✅ CLI-driven with argparse

---

## 🧠 Networking Concepts Demonstrated

| Concept | Where Used |
|---|---|
| TCP/IP Stack | Parsing IP, TCP, UDP layers |
| ARP Protocol | Detecting Who-Has / Is-At messages |
| IP Tables & Routing | BPF filter expressions |
| Socket Programming | Scapy raw socket capture |
| Hex Payload Analysis | Raw byte extraction |
| Unix Sysadmin | Requires root/sudo on Linux |

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install scapy
```

### Run
```bash
# Basic capture on eth0
sudo python3 packet_analyzer.py

# Filter by protocol
sudo python3 packet_analyzer.py -i eth0 -f "tcp"

# Capture 100 packets and save to file
sudo python3 packet_analyzer.py -i wlan0 -f "udp" -c 100 -o capture.json

# Monitor specific host
sudo python3 packet_analyzer.py -f "host 192.168.1.1"
```

### Arguments

| Flag | Description | Default |
|---|---|---|
| `-i` | Network interface | `eth0` |
| `-f` | BPF filter expression | *(none)* |
| `-c` | Packet count (0 = infinite) | `0` |
| `-o` | Output JSON file | *(none)* |

---

## 📊 Sample Output

```
    1 14:23:01.042  TCP    192.168.1.5        → 142.250.76.46     1420B  54321 → 443 [SYN]
    2 14:23:01.043  TCP    142.250.76.46      → 192.168.1.5        60B   443 → 54321 [SYN,ACK]
    3 14:23:01.044  ARP    192.168.1.1        → 192.168.1.255      42B   Who has 192.168.1.5?
    4 14:23:01.051  UDP    192.168.1.5        → 8.8.8.8            74B   52341 → 53
    5 14:23:01.060  ICMP   192.168.1.5        → 8.8.8.8            84B   Echo Request
```

---

## 📁 Project Structure

```
netsniff-packet-analyzer/
├── packet_analyzer.py   # Core Python source
├── demo/
│   └── index.html       # Interactive browser demo
├── requirements.txt
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3.8+** — Core language
- **Scapy** — Packet capture & parsing
- **argparse** — CLI interface
- **JSON** — Export format

---

## 📚 Learning Resources

- [Scapy Documentation](https://scapy.readthedocs.io)
- [TCP/IP Guide](http://www.tcpipguide.com)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

---

## 👤 Author

**Sunny Sharma**  
📧 sunnysharma12096@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/sunnysharma3) | [GitHub](https://github.com/SunnySharma33)

---

*Built as part of the Google Network Operations Residency Program portfolio — 2026*
