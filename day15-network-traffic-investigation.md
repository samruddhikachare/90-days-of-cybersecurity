# Day 15 – Network Traffic Investigation Using Wireshark

## Objective

To capture, identify and analyse different types of network traffic using Wireshark in Kali Linux.

## Tools Used

- Kali Linux
- Wireshark
- Terminal

## 1. Network Traffic Capture

Started capturing live network traffic using the `eth0` interface in Wireshark.

**Initial observations:**
- ICMPv6 Router Advertisement
- ICMPv6 Multicast Listener Report

## 2. DNS and ARP Traffic Investigation

Generated DNS traffic using:

```bash
nslookup example.com
```

Observed DNS queries and responses in Wireshark.

**DNS observations:**

| Parameter | Value |
|---|---|
| Domain | example.com |
| DNS server | 10.71.234.244 |
| Query type | A |
| IPv4 address 1 | 172.66.147.243 |
| IPv4 address 2 | 104.20.23.154 |
| Response status | No error |

**ARP observations:**

Captured an ARP request and reply.

- ARP Request: Who has 10.0.2.2? Tell 10.0.2.15
- ARP Reply: 10.0.2.2 is at 52:54:00:12:35:00

## 3. TCP Traffic Investigation

Generated HTTPS traffic using:

```bash
curl -I https://example.com
```

Wireshark display filter:

```text
tcp
```

**Observed:**
- TCP SYN
- TCP SYN-ACK
- TCP ACK
- TLS Client Hello
- TLS Server Hello
- TLS 1.3 Application Data

Successfully observed the TCP three-way handshake.

**TCP observations:**

| Parameter | Value |
|---|---|
| Source port | 60456 |
| Destination port | 443 |
| Service | HTTPS |
| TLS version | TLS 1.3 |

## 4. UDP Traffic Investigation

Wireshark display filter:

```text
udp
```

Observed DNS communication using UDP.

**UDP packet observations:**

| Parameter | Value |
|---|---|
| Source IP | 10.0.2.15 |
| Destination IP | 10.71.234.244 |
| Source port | 59291 |
| Destination port | 53 |
| UDP length | 37 bytes |

## 5. Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Display DNS packets |
| `arp` | Display ARP packets |
| `tcp` | Display TCP packets |
| `udp` | Display UDP packets |

## 6. Key Learnings

1. Learned how to capture live network traffic.
2. Identified different network protocols.
3. Analysed DNS queries and responses.
4. Observed ARP request and reply packets.
5. Understood the TCP three-way handshake.
6. Identified TCP and UDP port numbers.
7. Used Wireshark display filters for packet investigation.

## Conclusion

This mini-project helped me combine my networking knowledge from the previous days and apply it to real packet analysis.

I gained practical experience capturing and investigating network traffic using Wireshark in Kali Linux.

**Day 15 – Network Traffic Investigation completed!**

