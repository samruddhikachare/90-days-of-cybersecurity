# Day 09/90 — Common Network Ports and Protocols

## Objective
To understand common network ports, TCP and UDP protocols, and learn how to identify running network services using Kali Linux.

## Concepts Learned

- Network ports and their importance.
- Difference between TCP and UDP.
- Common network services and port numbers.
- Listening ports and network sockets.
- SSH (Secure Shell) and remote connections.
- Linux network interface identification.

## Important Network Ports

| Port | Service | Purpose |
|---|---|---|
| 21 | FTP | File Transfer |
| 22 | SSH | Secure Remote Access |
| 23 | Telnet | Remote Terminal |
| 25 | SMTP | Sending Emails |
| 53 | DNS | Domain Name Resolution |
| 67/68 | DHCP | Dynamic IP Assignment |
| 80 | HTTP | Web Communication |
| 110 | POP3 | Email Retrieval |
| 123 | NTP | Time Synchronization |
| 143 | IMAP | Email Retrieval |
| 443 | HTTPS | Secure Web Communication |
| 445 | SMB | File and Printer Sharing |
| 3306 | MySQL | Database Communication |
| 3389 | RDP | Remote Desktop |

## Practical Tasks Performed

### 1. Verified Nmap Installation

Command:

```bash
nmap --version
```

Result:
- Nmap version: 7.99
- Platform: x86_64 Linux
- Nmap successfully installed.

### 2. Explored Linux Network Services

Command:

```bash
cat /etc/services | less
```

Explored the Linux services database to understand service names and their associated port numbers.

### 3. Identified Listening Ports

Command:

```bash
ss -tuln
```

Observation:

- TCP port 22 was listening.
- IPv4 address: 0.0.0.0:22
- IPv6 address: [::]:22

This indicated that the SSH service was listening on both IPv4 and IPv6 interfaces.

### 4. Investigated the SSH Service

Command:

```bash
systemctl status ssh
```

Observation:

- Service: OpenBSD Secure Shell Server
- Status: Active (running)
- Main PID: 626
- SSH port: 22

### 5. Identified Network Interfaces

Command:

```bash
ip -br addr
```

Observed:

| Interface | IPv4 Address | Status |
|---|---|---|
| lo | 127.0.0.1/8 | UNKNOWN |
| eth0 | 10.0.2.15/24 | UP |

### 6. Inspected Listening TCP Services

Command:

```bash
ss -ltnp
```

Used this command to inspect listening TCP sockets and associated processes.

### 7. Established an SSH Connection

Command:

```bash
ssh localhost
```

Result: Successfully connected to the local Kali Linux SSH server using password authentication.

The first connection required host-key verification. SSH subsequently saved the localhost host key in the known_hosts file.

Additional verification:

```bash
whoami
hostname
echo "$SSH_CONNECTION"
```

## Key Learnings

1. Network ports identify communication endpoints for services.
2. TCP and UDP have different communication mechanisms.
3. The `ss` command helps identify listening network sockets.
4. SSH commonly uses TCP port 22.
5. Linux services can be monitored using systemctl.
6. SSH allows secure remote access to Linux systems.

## Tools Used

- Kali Linux
- Nmap 7.99
- Linux Terminal
- OpenSSH
- ss
- systemctl

## Conclusion

Successfully completed practical exercises involving network ports, Linux network interfaces, service investigation and SSH connectivity.

This exercise helped me connect networking fundamentals with practical Linux administration and cybersecurity.

## Screenshots

Add your actual terminal screenshots here:

- Nmap version verification
- Listening ports using ss
- SSH service status
- Network interface information
- Successful SSH localhost connection

---
**Challenge:** 90 Days of Cybersecurity  
**Day:** 09/90  
**Status:** Completed
