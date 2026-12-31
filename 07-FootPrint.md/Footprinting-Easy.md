In this lab, I was tasked by Inlanefreight Ltd to footprint their first internal server, a Linux DNS server. The objective was to gather as much information as possible about the server and use that information to access a `flag.txt` file stored by the administrators. Aggressive attacks and exploits were out of scope since the services are in production. The lab provided a leaked credential pair (`ceil:qwer1234`) and a hint that employees had been discussing SSH keys on a forum.

I started by enumerating all TCP ports on the target:

```bash
sudo nmap -sV -sC -p- 10.129.42.195 --open
```

The scan revealed four open services: FTP on port 21 (`ProFTPD Server (ftp.int.inlanefreight.htb)`), OpenSSH 8.2p1 on port 22, ISC BIND 9.16.1 on port 53, and — most interestingly — a second FTP instance on port 2121 identifying itself as `ProFTPD Server (Ceil's FTP)`.

The name of the FTP server on port 2121 matched the username from the leaked credentials (`ceil`), so I connected to it first:

```bash
ftp 10.129.42.195 2121
```

Logging in as `ceil` with the password `qwer1234` succeeded (`230 User ceil logged in`). Listing the contents with `ls -la` showed the user's home directory, including a hidden `.ssh` directory:

```
drwx------   2 ceil     ceil         4096 Nov 10  2021 .ssh
```

I navigated into the directory with `cd .ssh` and listed its contents, which confirmed the presence of the user's private SSH key (`id_rsa`). I downloaded it with `get id_rsa` and exited the FTP session:

```text
cd .ssh
ls -la
get id_rsa
exit
```

The hint reminded me that SSH keys need specific permissions before they can be used. SSH refuses to load a private key that other users on the machine can read (`Permissions 0644 for 'id_rsa' are too open`), so I restricted it to the owner only and connected to the SSH server using the stolen key:

```bash
chmod 600 id_rsa
ssh -i id_rsa ceil@10.129.42.195
```

The key worked, and I obtained a shell as the `ceil` user on the remote host. I then located the proof file:

```bash
find / -name flag.txt 2>/dev/null
# /home/flag/flag.txt
cat /home/flag/flag.txt
```

The contents of `/home/flag/flag.txt` completed the objective of the lab.

This exercise strengthened my understanding of full TCP port enumeration with Nmap, correlating service banners with leaked credentials to pick the right entry point, abusing unauthenticated FTP access to steal a private SSH key, the importance of key file permissions (`chmod 600`) for SSH to accept a private key, and using `find` to locate proof files on a Linux host.


<img width="1027" height="641" alt="image" src="https://github.com/user-attachments/assets/7f6ba676-9a79-4c77-b22b-239b03813d04" />
<img width="868" height="638" alt="image" src="https://github.com/user-attachments/assets/5958773e-4a29-4f49-a19f-2eb2db05a09f" />
<img width="880" height="362" alt="image" src="https://github.com/user-attachments/assets/d73b5290-4f45-4572-8e82-0ad4524e804f" />
<img width="888" height="382" alt="image" src="https://github.com/user-attachments/assets/38450818-b60a-418a-9213-4d0cb58b55ce" />
<img width="836" height="173" alt="image" src="https://github.com/user-attachments/assets/d4718bc0-c523-4079-9b09-309d5335f7d6" />





