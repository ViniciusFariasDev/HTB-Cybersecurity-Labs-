During this lab, I used `nmap` to confirm the SNMP service running on UDP port `161` and `snmpwalk` to enumerate the information exposed by the service using the community string `public`.

Since the full `snmpwalk` output was very large, I filtered the results with `grep` to keep only the lines I needed. By analyzing the filtered output, I identified the admin email address, the customized version of the SNMP server, and the output of the custom script running on the system.

Through this exercise, I improved my understanding of SNMP enumeration, community strings, OIDs, and how filtering command output with `grep` makes it easier to find relevant information in large results.

---



**Target:** `10.129.42.195`

#### 1. Confirming the SNMP service

First, I scanned the target to confirm the SNMP service:

```bash
sudo nmap -sU -p161 -sV -sC 10.129.42.195
```

- I used `-sU` because SNMP runs over UDP, not TCP.
- I used `-p161` to scan only the SNMP port.
- I used `-sV` to detect the service and version.
- I used `-sC` to run Nmap's default scripts.

This confirmed the service, but the output was very large, so I used a filtered approach in the next step.

#### 2. Enumerating SNMP with a filtered output

Then, I enumerated the SNMP service with `snmpwalk` and filtered the output with `grep`:

```bash
snmpwalk -v2c -c public 10.129.42.195 | grep -iE '@|InFreight|HTB\{'
```

- I used `snmpwalk` to read the information exposed through the SNMP OIDs.
- I used `-v2c` to select SNMP version 2c, which is community-based.
- I used `-c public` to provide the community string, which works like a read password.
- I used `|` to send the output to `grep` instead of printing everything on the screen.
- I used `grep -iE '@|InFreight|HTB\{'` to keep only the lines containing `@`, `InFreight`, or `HTB{`. The `-i` option makes the search case-insensitive, and `-E` allows me to search for multiple patterns separated by `|`.

#### 3. Reading the filtered results

With only a few lines on the screen, I identified each piece of information by its OID:

- In the line ending with `1.4.0`, which is the system contact field, I found the admin email address. I submitted only the email address, without the name and angle brackets around it.
- In the line ending with `1.6.0`, I found the customized version of the SNMP server.
- In the lines containing `HTB{`, I found the output of the custom script running on the system. The same output appeared repeated in more than one OID, so I only needed to submit it once.

> **Note:** if the community string `public` does not work, I learned that I can use `onesixtyone` with a SecLists wordlist to brute-force valid community strings:
>
> ```bash
> onesixtyone -c /opt/useful/seclists/Discovery/SNMP/snmp.txt 10.129.42.195
> ```
<img width="1042" height="268" alt="image" src="https://github.com/user-attachments/assets/a1eeef9d-2b0d-42fe-be27-29906db9470b" />
