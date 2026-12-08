# 05. Client-Server Architecture with MySQL

- [ ] 101
- [ ] 102  (assignment)

## Notes

- Self study (ping, traceroute, MTR, basic SQL, plan of the module): [101-self-study.md](101-self-study.md)
- Two EC2 instances (`mysql-server`, `mysql-client`) and their security groups: [102-ec2-instances.md](102-ec2-instances.md)
- MySQL server: `bind-address`, database and user with least privilege: [103-mysql-server.md](103-mysql-server.md)
- MySQL client: network test with `nc`, remote connection: [104-mysql-client.md](104-mysql-client.md)

## What is different from the course guide

| Course guide | What I did | Why |
|---|---|---|
| Region `us-east-1`, `t2.micro` | Stockholm (`eu-north-1`), `t3.micro` | same as my other projects, free tier |
| SSH (22) open to any IP | SSH from my IP only | smaller attack surface |
| Port 3306 allowed from the IP of the client | port 3306 allowed from the **security group** of the client | the rule does not depend on a private IP |
| `bind-address = 0.0.0.0` | `bind-address` = private IP of the server | MySQL is never reachable from the Internet |
| `GRANT ALL PRIVILEGES ON *.*` | `ALL PRIVILEGES` on the database `company` only | least privilege |
| Password written in the guide | password asked at the prompt (`-p`), not written in any file | no secret in the repository |

## Errors and fixes

| Error | Fix |
|---|---|
| `mysql-client: command not found` | `mysql-client` is the name of the package. The command is `mysql` |
| `mysql -v`: `Can't connect to local MySQL server through socket` | Without `-h`, `mysql` looks for a server on the same machine. I add `-h <server-private-ip>` |
| `ERROR 1045 (28000): Access denied for user ... (using password: YES)` | the password typed at the prompt was not the right one. The second try worked |
| `ERROR 1146 (42S02): Table 'company.company' doesn't exist` | I wrote the name of the database after `FROM`. `FROM` expects a table: `employees`, or `company.employees` |
| `sudo mysql -e ...` on the client: `ERROR 2002 ... mysqld.sock` | wrong machine: MySQL runs on the **server**. I ran the command on `mysql-server` |
| `Test-NetConnection` on the private IP from my PC: `TcpTestSucceeded : False` | a private IP cannot be reached from the Internet, so the test proves nothing. I test the **public** IP instead |
| `ping` to the private IP of the server: 100% packet loss, but MySQL works | the security group does not allow ICMP. `ping` tests the machine, `nc -zv` tests the port |
| The editor of the outbound rules showed `TCP custom`, port `0` | I cancelled: the default rule (all traffic) is the one to keep |

## Questions and answers

A short quiz I did at the end of the project, with the corrected answers.

**1. Who is the client and who is the server, and why separate the database from the application?**
The server is the machine that holds the database (`mysql-server`). The client is the machine that sends the queries (`mysql-client`, with the `mysql` program). Separating them keeps the database on a private network that only the application can reach, and lets each machine have its own resources, updates and backups.

**2. Why is the source of the port 3306 rule a security group and not an IP address?**
The rule keeps working if the private IP of the client changes. Any instance in `mysql-client-sg` can reach MySQL, and nothing else can.

**3. What does `bind-address` do, and why the private IP of the server and not `0.0.0.0`?**
It is the address **of the server itself** on which MySQL listens (not the address of the client). `0.0.0.0` means every network interface of the server. With the private IP, MySQL is never reachable from the Internet, even if a security group is wrong one day.

**4. What does the part after the `@` mean in `'client_user'@'<client-private-ip>'`?**
It is the host the user is allowed to connect from. The same name from my computer would not match any user, and my computer is already stopped earlier by the security group.

**5. Why did `ping` fail while MySQL worked, and which command tests the port?**
The security group did not allow ICMP, which `ping` uses (layer 3). MySQL uses TCP port 3306 (layer 4). `nc -zv <server-private-ip> 3306` tests the port.

**6. What was wrong in `SELECT * FROM company;`?**
`company` is the name of the database, and `FROM` expects a table. The correct forms are `USE company;` then `SELECT * FROM employees;`, or `SELECT * FROM company.employees;`.

## AWS cleanup

- [ ] Resources deleted
