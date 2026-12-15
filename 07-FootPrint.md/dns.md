# HTB Academy – Footprinting | DNS

During this lab, I used `dig ns` to identify the authoritative DNS server and its fully qualified domain name (FQDN).

I then used `dig axfr` to perform DNS zone transfers, identifying DNS records, subdomains, and internal IP addresses. By analyzing the `TXT` and `A` records, I retrieved the requested flag and identified the IP address of the domain controller (DC1).

I also used `dnsenum` and SecLists wordlists to explore subdomain enumeration and understand how different wordlists can affect discovery results.

Through this exercise, I improved my understanding of DNS records, zone transfers, subdomain enumeration, and the security risks associated with misconfigured DNS servers.

**Progress: 3/4 questions completed.**
<img width="982" height="666" alt="image" src="https://github.com/user-attachments/assets/852922e5-3601-4782-8ce5-c896c15068a6" />
<img width="1116" height="637" alt="image" src="https://github.com/user-attachments/assets/fc894769-ca00-4b92-a1fa-465c8aad38d2" />
<img width="1113" height="682" alt="image" src="https://github.com/user-attachments/assets/14af9a92-819b-4fdd-905b-9db0bf1bfacf" />
<img width="968" height="666" alt="image" src="https://github.com/user-attachments/assets/c81be434-36a1-499b-b260-d06a8c95caf2" />
