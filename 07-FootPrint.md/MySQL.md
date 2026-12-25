## 🔗 HTB Academy – Footprinting | MySQL

During this lab, I used the `mysql` client to connect to the MySQL server on TCP port `3306` with the weak credentials `robin:robin`, determine the server version, and enumerate the available databases.

I then explored the structure of the customer database, listing its tables and columns, and used a filtered `SELECT` query to retrieve only the record I was looking for, instead of dumping the whole table.

Through this exercise, I improved my understanding of MySQL enumeration, how to navigate databases, tables and columns step by step, and how filtering queries with `WHERE` helps me extract exactly the data I need.

---

### Step by step

**Target:** `10.129.177.199`

#### 1. Confirming the version, connecting and enumerating the databases

First, I connected to the MySQL server, asked for its version, and listed the databases in a single command:

```bash
mysql -u robin -probin -h 10.129.177.199 --skip-ssl-verify-server-cert -e "SELECT VERSION(); SHOW DATABASES;"
```

- I used `-u robin` to set the username and `-probin` to set the password, with no space between `-p` and the password.
- I used `-h 10.129.177.199` to point the client to the target server.
- I used `--skip-ssl-verify-server-cert` because my first connection attempt failed: the server uses a self-signed certificate and the client refused to validate it. This flag tells the client to connect over TLS without verifying the certificate.
- I used `-e "..."` to execute the SQL commands between quotes and exit, instead of opening the interactive MySQL shell.
- I used `SELECT VERSION();` to determine the server version. The output included a distribution suffix after the version number, so I kept only the numeric part to match the requested format.
- I used `SHOW DATABASES;` to list the databases. Apart from the system databases, I found a customer database called `customers`.

#### 2. Enumerating the tables and columns

Next, I listed the tables inside the `customers` database:

```bash
mysql -u robin -probin -h 10.129.177.199 --skip-ssl-verify-server-cert -e "USE customers; SHOW TABLES;"
```

- I used `USE customers;` to select the `customers` database.
- I used `SHOW TABLES;` to list its tables. There was only one table, called `myTable`.

Then, I checked the columns of that table before querying it:

```bash
mysql -u robin -probin -h 10.129.177.199 --skip-ssl-verify-server-cert -e "USE customers; DESCRIBE myTable;"
```

- I used `DESCRIBE myTable;` to see the column names and types, so I could write the next query using the exact column names instead of guessing.

> **Note on casing:** I write SQL keywords in uppercase (`SELECT`, `USE`, `SHOW`, `DESCRIBE`, `WHERE`) to make the commands easier to read, while database, table and column names must be copied exactly as the server shows them, such as `customers`, `myTable` and `email`.

#### 3. Filtering and extracting the record

Finally, I queried only the customer I was looking for:

```bash
mysql -u robin -probin -h 10.129.177.199 --skip-ssl-verify-server-cert -e "USE customers; SELECT name, email FROM myTable WHERE name = 'Otto Lang';"
```

- I used `SELECT name, email` to retrieve only the name and email columns, instead of `SELECT *`, which would have returned every column in the table.
- I used `FROM myTable` to select from the table I had enumerated.
- I used `WHERE name = 'Otto Lang'` to filter the results down to that single customer.

From the filtered output, I extracted the customer's email address.


<img width="1011" height="441" alt="image" src="https://github.com/user-attachments/assets/9ee741ca-69b8-49b5-b91d-fe35fdcf22e5" />
<img width="988" height="456" alt="image" src="https://github.com/user-attachments/assets/fe6f93cf-ecef-4aea-8ff4-97e6f67f8507" />
<img width="1170" height="355" alt="image" src="https://github.com/user-attachments/assets/2c83856b-00ff-44ac-8ec4-5b1980e09576" />
