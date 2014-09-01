# **EasyEngine** **(ee)**
### **Mail Package install**

```bash
ee stack install --mail
```
Sample output:
```bash
^_^[root@example.com:~]# ee stack install --mail
Installing Dovecot, please wait...
Reading package lists...
Building dependency tree...
Reading state information...
Suggested packages:
ntp dovecot-gssapi dovecot-pgsql dovecot-sqlite dovecot-ldap dovecot-solr
ufw
The following NEW packages will be installed:
dovecot-core dovecot-imapd dovecot-lmtpd dovecot-managesieved dovecot-mysql
dovecot-pop3d dovecot-sieve
0 upgraded, 7 newly installed, 0 to remove and 106 not upgraded.
Need to get 2,437 kB of archives.
After this operation, 7,370 kB of additional disk space will be used.
Get:1 http://us.archive.ubuntu.com/ubuntu/ precise-updates/main dovecot-core amd64 1:2.0.19-0ubuntu2.1 [2,014 kB]
Get:2 http://us.archive.ubuntu.com/ubuntu/ precise-updates/main dovecot-imapd amd64 1:2.0.19-0ubuntu2.1 [89.0 kB]
Get:3 http://us.archive.ubuntu.com/ubuntu/ precise-updates/universe dovecot-lmtpd amd64 1:2.0.19-0ubuntu2.1 [22.8 kB]
Get:4 http://us.archive.ubuntu.com/ubuntu/ precise-updates/main dovecot-sieve amd64 1:2.0.19-0ubuntu2.1 [216 kB]
Get:5 http://us.archive.ubuntu.com/ubuntu/ precise-updates/main dovecot-managesieved amd64 1:2.0.19-0ubuntu2.1 [54.5 kB]
Get:6 http://us.archive.ubuntu.com/ubuntu/ precise-updates/universe dovecot-mysql amd64 1:2.0.19-0ubuntu2.1 [10.7 kB]
Get:7 http://us.archive.ubuntu.com/ubuntu/ precise-updates/main dovecot-pop3d amd64 1:2.0.19-0ubuntu2.1 [29.8 kB]
Fetched 2,437 kB in 0s (9,622 kB/s)
Selecting previously unselected package dovecot-core.
[...]
.
.
.
[...]
Setting up Postfix, please wait...
Generating self signed certificate for Postfix, please wait...
Setting up Dovecot, please wait...
Generating self signed certificate for Dovecot, please wait...
Setting up Amavis, please wait...
Setting up ViMbAdmin, please wait...
Setting up Roundcube, please wait...
Setting up Sieve rules, please wait...
Executing service nginx restart, please wait...
Executing service postfix restart, please wait...
Executing service dovecot restart, please wait...
Executing service amavis restart, please wait...
Git commit on /etc/nginx, please wait...
Git commit on /etc/postfix, please wait...
Git commit on /etc/dovecot, please wait...
Git commit on /etc/amavis, please wait...
Configure ViMbAdmin:	https://example.com:22222/vimbadmin
Security Salt:			UpRBT4LLJwfFcZTNOg0CJkDeJSnSLPYsUylCFzrILcoAreOPRhVwqqipjTCltOBw
```
Above command install all the require packages for mail server.

### **ViMbAdmin Setup**

Now you need to complete ViMbAdmin setup by accessing following url
```bash
https://example.com:22222/vimbadmin
```
and Copy Security salt from terminal to browser
```bash
Security Salt:			UpRBT4LLJwfFcZTNOg0CJkDeJSnSLPYsUylCFzrILcoAreOPRhVwqqipjTCltOBw
```
Paste that into webpage and click on `activate my account`

![ViMbAdmin Setup](https://cloud.githubusercontent.com/assets/1296181/4111570/443e89ac-320c-11e4-9cab-bda0e8e5ce0f.png)

Now you can create virtual domains and mailboxes in your mail server.

### **Accessing roundcube**
Webmail can be accessed using
```bash
http://webmail.example.com
```

![RoundCube](https://cloud.githubusercontent.com/assets/1296181/4111600/ef35f7f0-320c-11e4-805b-f762639183d1.png)

