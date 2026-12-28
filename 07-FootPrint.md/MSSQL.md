In this lab, I performed MSSQL service enumeration to identify the server hostname, software version, instance name, and available databases.

I started by using Nmap with the `ms-sql-info` and `ms-sql-ntlm-info` scripts. The scan revealed that Microsoft SQL Server 2019 was running on TCP port 1433. I identified the hostname as `ILF-SQL-01` and the instance name as `MSSQLSERVER`.

Next, I used `locate mssqlclient` to verify that the Impacket MSSQL client was installed. I then established a connection using the credentials provided by the lab and Windows Authentication. During the connection, the client switched to TLS encryption, and the initial database context was set to `master`.

After successfully authenticating, I executed the following T-SQL query:

```sql
SELECT name FROM sys.databases;
```

The query returned four default system databases and a non-default database named `Employees`, completing the final objective of the lab.

This exercise strengthened my understanding of MSSQL enumeration, NTLM information gathering, Windows Authentication, encrypted database connections, and database identification using T-SQL.

<img width="1000" height="638" alt="image" src="https://github.com/user-attachments/assets/30cc913f-784d-4646-b03e-ad0f03f79b45" />
<img width="980" height="383" alt="image" src="https://github.com/user-attachments/assets/1861ed85-1691-4c56-adec-6b4ed0348070" />
<img width="888" height="337" alt="image" src="https://github.com/user-attachments/assets/897fb0d6-6d70-4fa6-9dc1-6ba7cbca9b2a" />
