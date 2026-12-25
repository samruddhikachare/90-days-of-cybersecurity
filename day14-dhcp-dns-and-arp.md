# Day 14 – DHCP, DNS and ARP

## Objective
To understand DHCP, DNS and ARP protocols and observe network configuration and packet communication using Kali Linux and Wireshark.

## 1. DHCP – Dynamic Host Configuration Protocol

DHCP automatically provides network configuration to devices.

### DHCP Process (DORA)
1. Discover – Client searches for a DHCP server.
2. Offer – Server offers an IP address.
3. Request – Client requests the offered IP address.
4. Acknowledge – Server confirms the assignment.

### Practical Commands

```bash
ip -br addr
ip route
nmcli device show eth0
```

### Observations
- Interface: eth0
- IPv4 address: 10.0.2.15/24
- Default gateway: 10.0.2.2
- DNS server: 10.71.234.244
- MAC address: 08:00:27:5A:87:BC

The routing table showed `proto dhcp` for the default route.

## 2. DNS – Domain Name System

DNS translates domain names into IP addresses.

### Practical Command

```bash
nslookup google.com
```

### Observations
- DNS server: 10.71.234.244
- DNS port: 53
- IPv4 (A) records were returned.
- IPv6 (AAAA) records were returned.

### Wireshark Practical

Display filter:

```text
dns
```

Observed:
- DNS queries from 10.0.2.15 to 10.71.234.244.
- DNS responses from 10.71.234.244 to 10.0.2.15.
- Queries for example.com using A and AAAA record types.

## 3. ARP – Address Resolution Protocol

ARP discovers the MAC address associated with a local IPv4 address.

### Practical Command

```bash
ip neigh
```

### Wireshark Practical

Display filter:

```text
arp
```

### Observations

**ARP Request:**
Who has 10.0.2.2? Tell 10.0.2.15

**ARP Reply:**
10.0.2.2 is at 52:54:00:12:35:00

Gateway IP: 10.0.2.2

Gateway MAC: 52:54:00:12:35:00

## 4. Difference Between DHCP, DNS and ARP

| Protocol | Main Function |
|---|---|
| DHCP | Provides network configuration |
| DNS | Resolves domain names into IP addresses |
| ARP | Resolves local IPv4 addresses into MAC addresses |

## 5. Key Learnings

- Understood the DHCP DORA process.
- Learned how DNS resolves domain names.
- Understood A and AAAA DNS records.
- Learned how ARP requests and replies work.
- Practised network inspection using Kali Linux.
- Captured and analysed DNS and ARP packets using Wireshark.

## Tools Used
- Kali Linux
- Terminal
- Wireshark

## Conclusion

Day 14 helped me understand how devices receive network configuration, resolve domain names and discover MAC addresses on a local network. I also gained practical experience analysing DNS and ARP packets using Wireshark.

**Day 14 – DHCP, DNS and ARP completed.**
