# HTB Academy – Footprinting | DNS

During this lab, I used `dig ns` to identify the authoritative DNS server and its fully qualified domain name (FQDN).

I then used `dig axfr` to perform DNS zone transfers, identifying DNS records, subdomains, and internal IP addresses. By analyzing the `TXT` and `A` records, I retrieved the requested flag and identified the IP address of the domain controller (DC1).

I also used `dnsenum` and SecLists wordlists to explore subdomain enumeration and understand how different wordlists can affect discovery results.

Through this exercise, I improved my understanding of DNS records, zone transfers, subdomain enumeration, and the security risks associated with misconfigured DNS servers.

<img width="982" height="666" alt="image" src="https://github.com/user-attachments/assets/852922e5-3601-4782-8ce5-c896c15068a6" />
<img width="1116" height="637" alt="image" src="https://github.com/user-attachments/assets/fc894769-ca00-4b92-a1fa-465c8aad38d2" />
<img width="1113" height="682" alt="image" src="https://github.com/user-attachments/assets/14af9a92-819b-4fdd-905b-9db0bf1bfacf" />
<img width="968" height="666" alt="image" src="https://github.com/user-attachments/assets/c81be434-36a1-499b-b260-d06a8c95caf2" />

In Next Day

During this lab, I used `dig ns` to identify the authoritative DNS server and its fully qualified domain name (FQDN).

I then used `dig axfr` to perform DNS zone transfers, identifying DNS records, subdomains, and internal IP addresses. By analyzing `TXT` and `A` records, I retrieved the requested flag and identified the IP address of the domain controller (DC1).

I also used `dnsenum` with different SecLists wordlists to perform subdomain enumeration. Additionally, I used `ls`, `wc -l`, `head`, `cat`, `grep`, and `tail -f` to inspect wordlists, analyze output files, and monitor results.

After several unsuccessful enumeration attempts, I reviewed the DNS hierarchy and identified the importance of investigating nested subdomains. With assistance from a walkthrough, I identified a potential hostname and used `dig` with the `A` and `+short` parameters to validate its IPv4 address, successfully completing the final exercise.

Through this exercise, I improved my understanding of DNS records, zone transfers, subdomain enumeration, DNS hierarchy, wordlist selection, and the security risks associated with misconfigured DNS servers.

<img width="893" height="158" alt="image" src="https://github.com/user-attachments/assets/9260f2e1-bced-4dce-8191-6f5285857565" />

