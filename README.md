# wireshark-live-network-traffic-analysis
Live network packet capture and traffic analysis using Wireshark on Windows. Includes ICMP, DNS, TCP, TLS traffic generation, protocol-based display filters, PCAPNG capture, and practical screenshots.
# Wireshark Network Traffic Analysis

## Live Network Packet Capture Using Wireshark on Windows

---

## 1. Introduction

Wireshark is a network protocol analyzer used to capture and inspect network traffic. It displays packets travelling through a selected network interface and allows an analyst to inspect protocol information such as source and destination addresses, ports, packet lengths, protocol fields, and packet contents when those contents are not encrypted.

In this practical, live network traffic is captured on a Windows computer. Common traffic is generated using Windows command-line tools and then examined with Wireshark display filters.

## 2. Aim

To capture live network packets using Wireshark on Windows, generate sample network traffic, identify common protocols using display filters, and save the captured traffic in PCAPNG format.

## 3. Objectives

- Open Wireshark and identify the active network interface.
- Start and stop a live packet capture.
- Generate sample ICMP, DNS, TCP, and TLS traffic.
- Apply display filters to inspect TCP, UDP, DNS, ICMP, and ARP packets.
- Save the capture in PCAPNG format for later analysis.

## 4. Requirements

| Requirement | Description |
|---|---|
| Computer | Windows 10 or Windows 11 computer |
| Software | Wireshark installed |
| Capture driver | Npcap installed and working |
| Connectivity | Active Wi-Fi or Ethernet connection |
| Utilities | Windows Command Prompt and curl |

## 5. Procedure

### Step 1: Open Wireshark

Launch Wireshark from the Windows Start menu. The welcome screen displays the available capture interfaces, such as Wi-Fi, Ethernet, and virtual adapters.

- Check that Wireshark opens without an error.
- If packet capture permissions or driver errors appear, check that Npcap is installed.

**Screenshot 1: Wireshark Welcome Screen**

<img width="938" height="498" alt="image" src="https://github.com/user-attachments/assets/a9dc30fb-80cf-4803-b984-8ffde47f8c12" />


### Step 2: Identify the Active Network Interface

Identify the interface currently carrying the computer's network traffic. Generate a little network activity, for example by opening a website, and observe which interface's traffic graph changes.

Select Wi-Fi when connected over wireless, or Ethernet when using a wired connection. Do not select a VMware adapter unless the traffic being studied is passing through that adapter.

**Screenshot 2: Selecting the Active Network Interface**

<img width="938" height="497" alt="image" src="https://github.com/user-attachments/assets/306c7a9a-4bac-43d6-9b1c-ec495da5b102" />

### Step 3: Start Live Packet Capture

Double-click the active interface to begin capturing. Packets should begin appearing in the packet list.

The main packet-list columns normally include:

- No.
- Time
- Source
- Destination
- Protocol
- Length
- Info

**Screenshot 3: Live Packet Capture**

<img width="938" height="497" alt="image" src="https://github.com/user-attachments/assets/6012dbdb-7a21-4fce-88dd-e14e0d5ba138" />


### Step 4: Generate Sample Network Traffic

While Wireshark is capturing, open Command Prompt. Run the following commands separately. These commands generate ordinary diagnostic and web traffic.

#### A. Generate ICMP Traffic with Ping

Command:

```bash
ping 8.8.8.8
```

This sends ICMP Echo Request packets. If the destination and network permit it, ICMP Echo Reply packets will return.

A lack of replies does not necessarily mean the capture failed; ICMP may be filtered by a network or destination.

#### B. Generate DNS Traffic

Command:

```bash
nslookup google.com
```

This asks the configured DNS resolver to resolve the domain name. The response may include one or more IPv4 or IPv6 addresses.

#### C. Generate TCP and HTTPS/TLS Traffic

Command:

```bash
curl https://example.com
```

This makes an HTTPS request. The capture should generally include TCP connection packets and TLS negotiation/application-data packets.

The exact packets depend on DNS caching, connection reuse, browser or system settings, and network conditions.

**Screenshot 4: Traffic Generation in Command Prompt**

<img width="938" height="503" alt="image" src="https://github.com/user-attachments/assets/350b4c50-fb3a-4d80-9ae4-4663fb7336d6" />


### Step 5: Stop the Capture

Return to Wireshark and click the red square Stop button on the toolbar.

The capture stops, but the packets already collected remain available for inspection.

**Screenshot 5: Stopping Packet Capture**

<img width="938" height="484" alt="image" src="https://github.com/user-attachments/assets/6698813f-4b6b-4b92-a0bb-1a6bfdcac632" />


### Step 6: Apply Display Filters

Use the display-filter bar at the top of the Wireshark window. Enter one filter at a time and press Enter.

A valid filter is normally shown with a green background.

Display filters only change which captured packets are displayed; they do not remove packets from the capture.

| Protocol | Display Filter | Purpose |
|---|---|---|
| TCP | `tcp` | Displays TCP packets. |
| UDP | `udp` | Displays UDP packets. |
| DNS | `dns` | Displays DNS query and response packets. |
| ICMP | `icmp` | Displays ICMP packets, including ping traffic when present. |
| ARP | `arp` | Displays ARP packets used for IPv4 address-to-MAC resolution. |

**Note:** Some filters may show no packets if that traffic was not captured. For example, DNS may not appear if the answer was already cached, and ARP traffic may be limited if the relevant address mapping was already known.

#### TCP Display Filter

Filter:

```text
tcp
```

**Screenshot 6: TCP Display Filter**

<img width="938" height="501" alt="image" src="https://github.com/user-attachments/assets/bb28e992-5b47-47d9-9a83-030bbf4d4a2c" />


#### DNS Display Filter

Filter:

```text
dns
```

**Screenshot 7: DNS Display Filter**

<img width="938" height="503" alt="image" src="https://github.com/user-attachments/assets/8b2ab6c9-7a07-4bcb-9237-86f3ba5ccd6f" />


### Step 7: Save the Packet Capture

In Wireshark, select **File > Save As**.

Choose the project folder and save the capture using the filename shown below.

**Filename:**

```text
01_Packet_Capture.pcapng
```

The recommended PCAPNG format preserves packet data and capture metadata supported by Wireshark.

Keep the original capture file in the practical folder.

Before publishing a capture to GitHub, review it for private IP details, hostnames, MAC addresses, DNS queries, usernames, or other sensitive information. Captures can reveal information about your device and network.

**Screenshot 8: Saving the Packet Capture**

<img width="938" height="498" alt="image" src="https://github.com/user-attachments/assets/c268601f-b17c-4a32-b2db-0984cee70477" />

## 6. Result

Live network traffic was captured using Wireshark on Windows. Sample traffic was generated using ping, nslookup, and curl.

Display filters were used to inspect TCP, UDP, DNS, ICMP, and ARP traffic where present.

The capture was saved in PCAPNG format for further analysis.

## 7. Learning Outcomes

- Learned how to select a network interface and start or stop a live capture.
- Understood the basic Wireshark packet-list columns.
- Generated sample ICMP, DNS, TCP, and HTTPS traffic.
- Used protocol-based display filters to narrow packet views.
- Saved a packet capture for later investigation and documentation.

## 8. Troubleshooting

| Issue | Suggested Check |
|---|---|
| No packets appear | Confirm the correct active interface is selected. Generate traffic and check whether the interface graph changes. |
| Capture permission or Npcap error | Check the Wireshark/Npcap installation. Re-run the installer if the capture driver is missing; use administrator privileges only when needed. |
| DNS filter shows no packets | DNS may be cached or use encrypted DNS. Try nslookup again while capturing, then check whether DNS traffic is visible. |
| Ping receives no replies | A firewall or network may block ICMP. Check whether Echo Request packets were captured even if no Echo Reply arrived. |
| HTTP filter shows no packets | The curl command used HTTPS. Use the tls filter to inspect TLS traffic; modern websites generally redirect HTTP to HTTPS. |

## 9. Safety and Privacy Notes

- Capture traffic only on your own device or networks where you have permission.
- Do not attempt to inspect other people's private communications.
- Do not publish raw captures without reviewing them for sensitive information.
- Use a lab environment for future attack-analysis exercises and obtain authorization before testing.
- This practical is for observation and learning; it does not establish that a network is secure or compromised.

## 10. References

- [Wireshark User's Guide](https://www.wireshark.org/docs/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)
- [Wireshark Download](https://www.wireshark.org/download.html)

---

## Project Information

**Project Name:** Wireshark Network Traffic Analysis

**Platform:** Windows 10 / Windows 11

**Tool:** Wireshark

**Capture Format:** PCAPNG

**Category:** Network Security / Network Traffic Analysis

**Practical Type:** Hands-on Lab

**Author:** Mahesh Koli
