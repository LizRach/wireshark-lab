
# Wireshark Packet Analysis Lab

## Objective
Capture and analyze network traffic to understand protocol communication including HTTP, DNS, and TCP.

## Tools
- Wireshark (Kali Linux)

## Procedure
1. Open Wireshark and start a capture on the active network interface.
2. Generate network traffic by browsing websites, sending emails, or streaming.
3. Apply filters to capture specific traffic types:
   - HTTP: `http`
   - DNS: `dns`
   - TCP: `tcp`
4. Capture relevant packets and take screenshots.
5. Save the capture file as `wireshark_lab.pcapng`.

## Observations

### HTTP Traffic
- Shows GET/POST requests, source and destination IPs, requested URLs.
![HTTP Packet](./screenshots/http.png)

### DNS Traffic
- Domain queries and corresponding IP addresses resolved.
![DNS Packet](./screenshots/dns.png)

### TCP Traffic
- Captured three-way handshake and sequence numbers.
![TCP Packet](./screenshots/tcp.png)

### Protocol Statistics
- Overview of protocol distribution and traffic volume.
![Protocol Hierarchy](./screenshots/stats.png)

## Conclusion
Wireshark allows detailed inspection of network traffic, including protocols, IP addresses, and communication flows. This lab demonstrates how to capture, filter, and analyze packets effectively.

[View Full Project on GitHub](https://github.com/LizRach/wireshark-lab)
