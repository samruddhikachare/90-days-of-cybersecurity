# Day 13 – IP Subnetting and CIDR

## Objective
To understand IP subnetting, CIDR notation, subnet masks, network addresses, and basic network configuration using Kali Linux.

## Practical Commands

### 1. Display IP Address Information

```bash
ip -br addr
```

**Purpose:** Displays network interfaces and their IP addresses in a brief format.

**Observation:**
- Interface: `eth0`
- IP address: `10.0.2.15/24`
- Loopback interface: `lo`

### 2. Display Routing Information

```bash
ip route
```

**Purpose:** Displays the routing table, including the default gateway and directly connected network.

**Observation:**
- Network address: `10.0.2.0/24`
- Default gateway: `10.0.2.2`
- Interface: `eth0`

## Concepts Learned

1. Meaning of IP subnetting.
2. CIDR notation and subnet masks.
3. Network address and broadcast address.
4. First and last usable IP addresses.
5. Block sizes for `/24` to `/29`.
6. Basics of Variable Length Subnet Masking (VLSM).

## Key Learning

I learned how to identify my Kali Linux IP address, network address, and default gateway using Linux networking commands. I also practised subnet calculations and CIDR concepts.

**Day 13 practical completed – IP Subnetting and CIDR.**
