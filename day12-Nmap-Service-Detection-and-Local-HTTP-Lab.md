# Day 12 – Nmap Service Detection and Local HTTP Lab

## Objective
To understand Nmap service detection and practically observe how port states change when a network service starts and stops.

## Tools Used
- Kali Linux
- Nmap 7.99
- Python 3.13.12
- curl

## 1. Creating a Local HTTP Server

Created a simple HTML webpage using:

```bash
echo "<h1>Day 12 - My Local Cybersecurity Lab</h1>" > index.html
```

Started a Python HTTP server on localhost:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

The server started listening on TCP port 8000.

## 2. Testing the HTTP Server

Executed:

```bash
curl http://127.0.0.1:8000
```

**Observation:** Successfully received the HTML content from the local server.

## 3. Scanning Port 8000 Using Nmap

Command:

```bash
nmap -p 8000 127.0.0.1
```

**Observation:**

- Port: 8000
- Protocol: TCP
- State: Open
- Service label: http-alt

This confirmed that an application was listening on port 8000.

## 4. Nmap Service Version Detection

Command:

```bash
nmap -sV -p 8000 127.0.0.1
```

**Observation:**

Nmap identified:

- Service: HTTP
- Server: SimpleHTTPServer 0.6
- Python version: 3.13.12

The `-sV` option helped identify the service and its version information.

## 5. Stopping the HTTP Server

Stopped the Python HTTP server using:

```text
CTRL + C
```

Scanned port 8000 again:

```bash
nmap -p 8000 127.0.0.1
```

**Observation:** Port 8000 changed from open to closed because the application was no longer listening.

## 6. Important Concepts Learned

| Concept | Explanation |
|---|---|
| HTTP Server | Handles HTTP requests and responses |
| Port 8000 | Alternative port commonly used for HTTP services |
| `-sV` | Detects service and version information |
| Open Port | A service is listening |
| Closed Port | No service is listening |

## 7. Key Learnings

- Created and tested a local HTTP server.
- Understood how HTTP requests and responses work.
- Practised scanning a specific port using Nmap.
- Learned service version detection using `-sV`.
- Identified a Python HTTP server through Nmap.
- Observed the difference between open and closed port states.

## 8. Practical Scope

All scanning activities were performed on my own Kali Linux localhost (`127.0.0.1`) for educational purposes.

## Conclusion

Day 12 provided practical experience with Nmap service detection. I learned how to identify a running HTTP service, detect its software information, and observe how port states change when a service is stopped.

**Progress: Day 12 / 90 completed.**
