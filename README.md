<div align="center">

# 🦈 Wireshark Traffic Analysis

**Reading DNS, the TCP handshake and SSH, packet by packet.**

![Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679A7)
![DNS](https://img.shields.io/badge/Protocol-DNS-1565d8)
![TCP](https://img.shields.io/badge/Protocol-TCP-e03131)
![SSH](https://img.shields.io/badge/Protocol-SSH-0c8f55)

![Packet ladders for the three captures](images/overview.svg)

</div>

## 📑 Contents

- [Overview](#-overview)
- [DNS Query and Response](#-dns-query-and-response)
- [TCP 3-Way Handshake](#-tcp-3-way-handshake)
- [SSH Session](#-ssh-session)
- [What Stays Visible](#-what-stays-visible)
- [Reproduce It](#-reproduce-it)

## 🔎 Overview

| Capture | Interface | Packets | Shown here | Display filter |
|---|---|:---:|:---:|---|
| Web browsing | Wi-Fi | 1845 | DNS: 62, TCP: 419 | `dns`, `tcp` |
| SSH to a virtual machine | VMware VMnet8 | 133 | SSH: 73 | `ssh` |

## 🌐 DNS Query and Response

![DNS queries and responses in Wireshark](images/dns.png)

The client `192.168.11.104` asks the resolver `192.168.11.1` for addresses over **UDP port 53**.

| Packet | Direction | Transaction ID | Content |
|:---:|---|:---:|---|
| 110 | Query | `0xc0bb` | HTTPS record for `chatgpt.com` |
| 111 | Query | `0x31dc` | A record for `chatgpt.com` |
| 119 | Response | `0x31dc` | `104.18.32.47`, `172.64.155.209` |
| 120 | Response | `0xc0bb` | HTTPS record |
| 135 | Query | `0x13ec` | A record for `ws.chatgpt.com` |
| 137 | Response | `0x13ec` | `172.64.148.235` and a second address |

**Takeaway:** the transaction ID pairs each response with its query, even when the answers come back in a different order.

## 🤝 TCP 3-Way Handshake

![TCP three-way handshake in Wireshark](images/tcp-handshake.png)

Right after DNS answers, the client opens a connection to `172.64.148.235` on **port 443**.

| Packet | Sender | Flags | Seq | Ack | Window | MSS offered |
|:---:|---|---|:---:|:---:|:---:|:---:|
| 138 | Client `:55142` | SYN | 0 | - | 65535 | 1460 |
| 139 | Server `:443` | SYN, ACK | 0 | 1 | 65535 | 1400 |
| 140 | Client `:55142` | ACK | 1 | 1 | 65280 | - |

- Sequence numbers are **relative**: Wireshark starts them at 0 to make them readable.
- A SYN uses one sequence number, so each side acknowledges `Seq + 1`.
- The server offers the smaller MSS, and the data in packet 141 is **1400 bytes**.
- Both sides offer SACK and window scaling in the first two packets.
- Packet 142 starts TLS with a **Client Hello**.

## 🔐 SSH Session

![SSH key exchange followed by encrypted packets](images/ssh.png)

The client `192.168.134.1` connects to the virtual machine `192.168.134.129` on **port 22**.

| Packets | Stage | Readable in the capture? |
|:---:|---|:---:|
| 9, 11 | Version exchange: OpenSSH for Windows 9.5 and OpenSSH 8.8 | Yes |
| 12, 13 | Key Exchange Init: both sides list supported algorithms | Yes |
| 14, 15 | Elliptic Curve Diffie-Hellman exchange | Yes |
| 15, 16 | New Keys: switch to encryption | Yes |
| 18 onward | Session data | No, only the size |

**Takeaway:** the two sides agree on a shared secret over a visible channel without ever sending it. After **New Keys**, the commands and their output cannot be read from the capture.

## 👁️ What Stays Visible

| Protocol | An observer can read | An observer cannot read |
|---|---|---|
| DNS (as captured) | Names asked and addresses returned | Nothing is hidden |
| TLS | IP addresses, ports, server name in the Client Hello (`ws.chatgpt.com`) | Page content |
| SSH | IP addresses, ports, software versions, packet sizes and timing | Commands and output |

## ▶️ Reproduce It

Capture only on networks and devices you own or are allowed to test. See the [step-by-step guide and filters](docs/reproduce.md).

> Hardware addresses of the Wi-Fi capture and some local addresses are hidden in the screenshots. Capture files are not included.

## 👤 Author

**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
GitHub: [@mohamed-bensakar](https://github.com/mohamed-bensakar)
