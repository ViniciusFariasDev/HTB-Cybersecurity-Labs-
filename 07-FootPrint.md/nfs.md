# HTB Academy – Footprinting | NFS

During this lab, I used `nmap` with the `-sV`, `-sC`, and `-p111,2049` parameters to identify RPCbind and NFS services, discovering support for NFS versions 3 and 4.

I then used `showmount -e` to identify two exported directories: `/var/nfs` and `/mnt/nfsshare`.

Using `mkdir`, I created a local mount point and explored the `mount -t nfs` command to access remote directories. I used `findmnt` to verify the successful mounting of the first share and confirm that NFS version 4.2 was being used. I also learned how to disconnect mounted shares using `umount`.

Through this exercise, I improved my understanding of NFS enumeration, remote filesystem mounting, network shares, and the security risks associated with unrestricted NFS exports.

<img width="1111" height="695" alt="image" src="https://github.com/user-attachments/assets/ce0fc925-b8d3-4c95-b821-10e563b1f384" />xx
<img width="820" height="667" alt="image" src="https://github.com/user-attachments/assets/e078ba58-c3b5-4c2c-9e9d-ad0748c2103e" />
<img width="1111" height="695" alt="image" src="https://github.com/user-attachments/assets/fe4ae3cb-c05b-41c9-a04d-4a21d7c9d02c" />
<img width="1115" height="618" alt="image" src="https://github.com/user-attachments/assets/25a7c16e-3365-4e6e-b3e7-c48404935880" />
