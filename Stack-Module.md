# **EasyEngine** **(ee)**
## **Stack Module**
EasyEngine(ee) Stack Module covers command related to packages in ee stack which includes NGINX, PHP5.5, MySQL, MemCache, OpCache, PhpMyadmin, Postfix, WP-CLI, adminer.

Stack Module provides following as stack/system 

1. [Stack Install]()
1. [Stack Remove] ()
1. [Stack Purge]()
1. [Stack Status]()
1. [Stack Start / Stop / Restart / Reload]()


***
### **Install**

To install ee stack into your system use
```bash
ee stack install
#Another Way
ee system install

```
above commands will install all stack packages mentioned above.

To install single package use 

**NGINX**
```bash
ee stack install nginx
#Another way
ee system install nginx

```

**PHP**
```bash
ee stack install php
#Another way
ee system install php
```

**MySQL**
```bash
ee stack install mysql
#Another way
ee system install mysql

```
**Postfix**
```bash
ee stack install postfix
#Another way
ee system install postfix

```
**WP-CLI**

WP-CLI is commandline wordpress management tool.
```bash
ee stack install wpcli
#Another way
ee system install wpcli
```
**Adminer**

Adminer is alternative to phpMyAdmin
```bash
ee stack install adminer
#Another way
ee system install adminer
```
**phpMyAdmin**
```bash
ee stack install phpMyAdmin
#Another way
ee system install phpmyadmin
```
**Utilities**

Below command installs phpMemcachedAdmin, FastCGI cleanup script, OPcache, Webgrind, Anemometer.
```bash
ee stack install utils
#Another way
ee system install utils
```

***

### **Remove**
To remove complete stack
```bash
ee stack remove 
#Another way
ee system remove
```
To remove single package from stack 
```bash
ee stack remove [nginx/php/mysql/postfix/adminer/wpcli/utils]
#Another way
ee system remove [nginx/php/mysql/postfix/adminer/wpcli/utils]
```
Note : remove option uses apt-get remove at its backend

***
### **Purge**
To purge complete stack
```bash
ee stack purge
#Another way
ee system purge
```
To purge single package 
```bash
ee stack purge [nginx/php/mysql/postfix/adminer/wpcli/utils]
#Another way
ee system purge [nginx/php/mysql/postfix/adminer/wpcli/utils]
```
Note : remove option uses apt-get purge at its backend

***
### **Status**

To know the status for stack 
```bash
ee stack status
#Another way
ee system status
```
***
### **Start / Stop / Restart / Reload**
To start / stop / restart all stack services
```bash
ee stack [start/stop/restart/reload]
#Another way
ee system [start/stop/restart/reload]
```

***

