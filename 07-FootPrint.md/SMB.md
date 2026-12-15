# HTB Academy – Footprinting | SMB

During this lab, I used `nmap` with the `-sV` and `-p139,445` parameters to identify SMB services and their versions, discovering Samba smbd 4 running on the target.

I then used `smbclient` to identify available network shares. After establishing a connection, I used `ls` and `cd` to navigate directories, `get` to download the requested file, and `cat` to read its contents.

I also performed a reverse DNS lookup using `nslookup`, which returned NXDOMAIN. Afterward, I explored `rpcclient` to understand domain identification and used `netsharegetinfo` to retrieve additional share information, including its customized description and filesystem path.

Through this exercise, I improved my understanding of SMB enumeration, RPC communication, anonymous sessions, file transfers, and the security risks associated with misconfigured network shares.
