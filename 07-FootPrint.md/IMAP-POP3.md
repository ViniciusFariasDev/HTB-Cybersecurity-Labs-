## 🔗 HTB Academy – Footprinting | IMAP/POP3

During this lab, I used `nmap` to enumerate the IMAP and POP3 services and analyze the SSL certificate, identifying the organization name and the fully qualified domain name (FQDN) assigned to the mail servers.

I then used `openssl s_client` to connect directly to the IMAPS and POP3S services, checking the service banners, and `curl` with the credentials `robin:robin`, which I had found in the previous SMTP section, to log in to the IMAP server, enumerate the mailbox folders, and read the stored email.

Through this exercise, I improved my understanding of IMAP and POP3 enumeration, SSL certificate analysis, service banners, mailbox folder structures, and the security risks associated with weak credentials and information disclosure in mail services.

---

### Step by step

**Target:** `10.129.177.93`

#### 1. Enumerating the IMAP/POP3 services with Nmap

First, I scanned the mail ports on the target:

```bash
sudo nmap 10.129.177.93 -sV -p110,143,993,995 -sC
```

- I used `-sV` to detect the service and version running on each open port.
- I used `-p110,143,993,995` to scan only the mail ports: POP3 (`110`), IMAP (`143`), IMAPS (`993`), and POP3S (`995`).
- I used `-sC` to run Nmap's default scripts, which also read the SSL certificate (`ssl-cert`) and list the IMAP/POP3 capabilities.

In the `ssl-cert` output, I looked for the `organizationName` and `commonName` fields to identify the organization and the FQDN of the mail servers.

I also inspected the certificate directly with OpenSSL to confirm the same information:

```bash
echo | openssl s_client -connect 10.129.177.93:993 2>/dev/null | openssl x509 -noout -subject -issuer
```

- I used `echo |` so the connection closes after I receive the certificate.
- I used `openssl s_client -connect 10.129.177.93:993` to open a TLS connection to the IMAPS port.
- I used `2>/dev/null` to hide connection warnings.
- I used `openssl x509 -noout -subject -issuer` to print only the certificate subject and issuer.

> **Note:** the `emailAddress` shown in the certificate was not the admin email address. I only found the real admin address later, inside an email.

#### 2. Enumerating the IMAP service banner

Next, I connected directly to the IMAPS service:

```bash
openssl s_client -connect 10.129.177.93:imaps
```

I used `openssl s_client` to open an interactive TLS connection, in the same way `netcat` is used for plaintext services. The service name `imaps` is resolved to port `993`. As soon as I connected, the server sent its banner and capabilities, where I found the requested flag. After that, I pressed `Ctrl+C` to close the connection.

#### 3. Identifying the POP3 server version

Then, I connected directly to the POP3S service:

```bash
openssl s_client -connect 10.129.177.93:pop3s
```

The service name `pop3s` is resolved to port `995`. In the banner returned by the server, I identified the customized version of the POP3 server. After reading it, I pressed `Ctrl+C` to close the connection.

#### 4. Logging in to IMAP and listing the mailbox folders

After that, I logged in to the IMAP server with `curl`, using the credentials `robin:robin`:

```bash
curl -k 'imaps://10.129.177.93' --user 'robin:robin'
```

- I used `-k` to accept the server's self-signed certificate without verifying it.
- I used `imaps://10.129.177.93` to connect using IMAP over TLS (port `993`). Since I did not specify a folder, `curl` listed the mailbox folders.
- I used `--user 'robin:robin'` to authenticate with the username `robin` and the password `robin`.

This was the output I received:

```text
* LIST (\Noselect \HasChildren) "." DEV
* LIST (\Noselect \HasChildren) "." DEV.DEPARTMENT
* LIST (\HasNoChildren) "." DEV.DEPARTMENT.INT
* LIST (\HasNoChildren) "." INBOX
```

From this output, I learned that `\Noselect` folders are only containers for subfolders and cannot be opened, while the `\HasNoChildren` folders, `DEV.DEPARTMENT.INT` and `INBOX`, are the real mailboxes I could access.

#### 5. Searching for emails in each mailbox

Next, I searched for emails in both mailboxes:

```bash
curl -k 'imaps://10.129.177.93/INBOX?ALL' --user 'robin:robin'
```

```bash
curl -k 'imaps://10.129.177.93/DEV.DEPARTMENT.INT?ALL' --user 'robin:robin'
```

In these commands, I added the folder name after the target to select the mailbox, and I used `?ALL` to search for all emails in that folder and return their message numbers. The `INBOX` was empty (`* SEARCH` with no numbers), while `DEV.DEPARTMENT.INT` returned `* SEARCH 1`, meaning it contained one email, message number `1`.

#### 6. Reading the email

Finally, I read that email:

```bash
curl -k 'imaps://10.129.177.93/DEV.DEPARTMENT.INT;MAILINDEX=1' --user 'robin:robin'
```

I used `;MAILINDEX=1` to fetch message number `1`, which was the email I had found in the previous step. In the email headers, I identified the admin email address, and in the email body, I found the requested flag.

#### Alternative: interacting with IMAP manually

I also learned that I can do the same enumeration manually by connecting with OpenSSL and typing IMAP commands one by one, each starting with a tag that the server repeats in its response:

```bash
openssl s_client -connect 10.129.177.93:imaps
```

```text
a LOGIN robin robin
b LIST "" "*"
c SELECT "DEV.DEPARTMENT.INT"
d FETCH 1 BODY[]
e LOGOUT
```

With `LOGIN`, I authenticate; with `LIST`, I list the folders; with `SELECT`, I open a folder; with `FETCH 1 BODY[]`, I download the full content of message `1`; and with `LOGOUT`, I close the session.

<img width="1060" height="167" alt="image" src="https://github.com/user-attachments/assets/30060898-4297-48d2-9704-b4dddab5a558" />

<img width="967" height="140" alt="image" src="https://github.com/user-attachments/assets/31e605ec-7da0-44eb-9f29-1193ada59948" />

<img width="1083" height="247" alt="image" src="https://github.com/user-attachments/assets/7004e0f4-443c-4eb1-85fd-a9e6fdb61a58" />
