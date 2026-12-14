# HTB Academy – Footprinting | SMB Enumeration

## Overview

Practical SMB enumeration in an authorized HTB Academy laboratory, focusing on service identification, shared resources, and domain discovery.

## Activities Performed

- Identified open SMB ports: 139 and 445.
- Identified Samba smbd 4.
- Discovered the `sambashare` network share.
- Navigated shared directories and attempted file transfer.
- Performed reverse DNS lookup, receiving NXDOMAIN.
- Explored RPCclient for domain identification.

## Tools and Commands

| Command | Purpose |
|---|---|
| nmap | Service enumeration |
| smbclient | SMB share enumeration |
| ls | List files |
| cd | Navigate directories |
| get | Download files |
| cat | Read file contents |
| nslookup | DNS resolution |
| rpcclient | RPC queries |

## Key Takeaways

- Understanding SMB and Samba services.
- Identifying network shares and exposed resources.
- Understanding SMB file transfers.
- Correlating information across different network services.

## Progress

- [x] Service identification
- [x] Share enumeration
- [x] File navigation
- [ ] Domain identification

**Status:** In progress.

**Author:** Vinicius Farias  
**Learning Path:** HTB Academy – CPTS

<img width="1042" height="347" alt="image" src="https://github.com/user-attachments/assets/f119c889-d8f3-4a2b-8dc9-b1f8ed6cbb75" />

