
# Network Reconnaissance Report

## 1. Assessment Overview

**Assessment:** Network Reconnaissance using Nmap  
**Date:** 7 December 2026  
**Target:** 192.168.56.1  
**Target identification:** macOS Host-Only interface  
**Assessment environment:** Kali Linux in VirtualBox  
**Scope:** Authorised Host-Only lab environment

## 2. Objective

To identify active hosts, discover open ports, investigate
network services, estimate the target operating system,
and gather additional service information using Nmap.

## 3. Host Discovery

**Command:**
```bash
nmap -sn 192.168.56.0/24
```

**Purpose:** Identify active hosts without performing a
port scan.

**Result:** Active hosts were discovered in the
Host-Only network.

## 4. Port Scanning

**Command:**
```bash
nmap 192.168.56.1
```

**Findings:**

| Port | State |
|---|---|
| 5000/tcp | Open |
| 7000/tcp | Open |

The initial scan also identified 998 closed TCP ports
within Nmap's default scan range.

## 5. Service Detection

**Command:**
```bash
nmap -sV -p 5000,7000 192.168.56.1
```

**Findings:**

Both ports returned RTSP-related responses.

The server banner identified:
`AirTunes/870.14.25`

The service refused the probes with HTTP/RTSP
403 Forbidden responses.

The exact underlying service implementation was
not conclusively identified.

## 6. Operating System Detection

**Command:**
```bash
sudo nmap -O -p 1,5000,7000 192.168.56.1
```

**Findings:**

- Port 1/tcp: Closed
- Port 5000/tcp: Open
- Port 7000/tcp: Open
- Network distance: 1 hop

Nmap suggested Apple macOS 14.6 (Sonoma) among
its possible OS fingerprints.

This was an estimate, not a confirmed OS version.
The host's independently verified OS version should
be used as the authoritative identification.

## 7. NSE Investigation

**Command:**
```bash
sudo nmap -sC -sV -p 5000,7000 192.168.56.1
```

**Findings:**

- RTSP methods script execution failed.
- The server returned 403 Forbidden responses.
- AirTunes server banner information was observed.
- An IRC-related script could not establish a connection.

A targeted HTTP title script was also attempted:

```bash
sudo nmap --script http-title -p 5000,7000 192.168.56.1
```

No HTTP page title was returned.

## 8. Security Observations

1. Two TCP ports were accessible on the target.
2. Both ports were associated with the same macOS process
   during local process investigation.
3. Service responses were consistent with Apple's
   AirTunes/AirPlay-related functionality.
4. No vulnerability was confirmed by these scans.
5. NSE script failures do not independently indicate
   security weaknesses.

## 9. Limitations

- OS fingerprinting was not definitive.
- Exact service implementation was not identified.
- Some NSE scripts could not complete successfully.
- The assessment covered only the specified target
  and selected ports.

## 10. Conclusion

Nmap successfully identified the target host, discovered
two open TCP ports, gathered service-response information,
and produced an estimated operating system fingerprint.

The exercise demonstrated practical understanding of
network reconnaissance, service enumeration, OS detection,
and basic NSE usage.

Further investigation would require additional authorised
service-specific analysis.
