# Basic-Network-Scanning-with-Nmap
# Basic Network Scanning with Nmap

## Objective
The objective of this project is to perform a basic network scan using Nmap to identify open ports and running services on a target machine.

## Tool Used
- Nmap 7.97
- Windows 10

## Scan Command

```bash
nmap -sV <Target-IP>
```

## Open Ports Identified

| Port | Service | Description |
|------|---------|-------------|
| 135 | MSRPC | Microsoft Windows Remote Procedure Call |
| 139 | NetBIOS | File and Printer Sharing |
| 445 | Microsoft-DS (SMB) | Windows File Sharing |
| 902 | VMware Authentication | VMware Management Service |
| 912 | VMware Authentication | VMware Authentication Service |
| 3306 | MySQL | MySQL Database Service |

## Findings

The scan identified six open TCP ports on the target machine. The system appears to be running Microsoft Windows services, VMware authentication services, and a MySQL database. These services may be required for normal operation but should be properly secured to reduce security risks.

## Security Recommendations

- Disable unnecessary services.
- Restrict SMB access using a firewall.
- Keep Windows and VMware software updated.
- Secure the MySQL server with strong authentication.
- Allow remote access only from trusted hosts.

## Repository Structure

```
Basic-Network-Scanning-with-Nmap/
│
├── README.md
├── nmap_scan_results.txt
└── screenshots/
    ├── scan1.png
    ├── scan2.png
    └── scan3.png
```

## Conclusion

This project demonstrates how Nmap can be used to discover open ports and identify running services. Understanding these services helps in assessing the security posture of a system and identifying potential risks.

---
**Internship:** Oasis Infobyte – Cyber Security Internship  
**Task:** Basic Network Scanning with Nmap
