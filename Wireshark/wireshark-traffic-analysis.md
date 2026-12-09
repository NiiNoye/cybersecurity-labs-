# Wireshark Network Traffic Analysis

## 1. Project Overview

**Project:** Network Traffic Analysis Using Wireshark  
**Date:** 9 December 2026  
**Platform:** Kali Linux  
**Tool:** Wireshark 4.6.6  
**Environment:** VirtualBox virtual machine with NAT and Host-Only networking

## 2. Objectives

- Capture and analyse live network traffic.
- Understand ICMP Echo Requests and Echo Replies.
- Inspect DNS queries and responses.
- Identify TCP connection establishment using the Three-Way Handshake.
- Understand TLS encryption in HTTPS communications.

## 3. Network Configuration

| Interface | IP Address | Purpose |
|---|---|---|
| eth0 | 10.0.2.15 | VirtualBox NAT |
| eth1 | 192.168.56.2 | Host-Only network |
| lo | 127.0.0.1 | Loopback |

## 4. Practical Exercises

### Exercise 1: ICMP Packet Analysis

**Command:**
```bash
ping -c 5 192.168.56.1
```

**Observations:**
- Successfully established connectivity between Kali Linux and the Mac host.
- Captured ICMP Echo Request and Echo Reply packets.
- Identified ICMP Type 8 as Echo Request and Type 0 as Echo Reply.
- Used the Wireshark display filter `icmp`.

### Exercise 2: DNS Packet Analysis

**Command:**
```bash
nslookup example.com
```

**Observations:**
- Successfully resolved example.com.
- Observed IPv4 (A) and IPv6 (AAAA) DNS records.
- DNS resolver: 172.20.10.1.
- Inspected DNS transaction ID `0xe226`.
- Observed matching transaction IDs in the query and response.
- Recorded two IPv4 addresses: 172.66.147.243 and 104.20.23.154.
- Observed a DNS TTL of 85 seconds.

**Display filter:**
```text
dns
```

### Exercise 3: TCP and HTTPS Analysis

**Command:**
```bash
curl -I https://example.com
```

**Observations:**
- Successfully received an HTTP/2 200 response.
- Identified HTTPS communication over TCP port 443.
- Captured TCP SYN and SYN-ACK packets.
- Studied the TCP Three-Way Handshake: SYN, SYN-ACK and ACK.
- Used Follow TCP Stream to inspect the communication.
- Observed encrypted application data.

**Display filter:**
```text
tcp.flags.syn == 1
```

## 5. Key Security Concepts Learned

1. Packet capture allows security analysts to inspect network communications.
2. DNS analysis helps investigate domain resolution and suspicious lookups.
3. TCP flags reveal connection establishment and communication behaviour.
4. HTTPS uses TLS to encrypt application data.
5. Wireshark can capture encrypted HTTPS traffic without necessarily decrypting its contents.
6. Packet analysis supports network troubleshooting, incident investigation and security monitoring.

## 6. Conclusion

This practical exercise provided hands-on experience with Wireshark for network traffic analysis. ICMP, DNS and TCP communications were captured and inspected successfully.

The exercise strengthened foundational skills relevant to penetration testing, network security and Security Operations Centre (SOC) analysis.

## 7. Ethical Considerations

All practical activities were conducted within my own authorised virtual lab environment and involved controlled network traffic generation.
