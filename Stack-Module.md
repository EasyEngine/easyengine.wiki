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
# Deprecated way
ee system install 
```
Above command install all the require packages, now you can create your site using [Site Module](https://github.com/rtCamp/easyengine/wiki/Site-Module)

If you are thinking installing all packages is not suitable for you, can install single packages by using following commands:

**NGINX**
```bash
ee stack install nginx
# Deprecated way
ee system install nginx
```

**PHP**
```bash
ee stack install php
# Deprecated way
ee system install php
```

**MySQL**
```bash
ee stack install mysql
# Deprecated way
ee system install mysql
```
**Postfix**
```bash
ee stack install postfix
# Deprecated way
ee system install postfix
```
**WP-CLI**

WP-CLI is commandline wordpress management tool.
```bash
ee stack install wpcli
# Deprecated way
ee system install wpcli
```
**Adminer**

Adminer is alternative to phpMyAdmin
```bash
ee stack install adminer
# Deprecated way
ee system install adminer
```
**phpMyAdmin**
```bash
ee stack install phpMyAdmin
# Deprecated way
ee system install phpmyadmin
```
**Utilities**

Below command installs phpMemcachedAdmin, FastCGI cleanup script, OPcache, Webgrind, Anemometer.
```bash
ee stack install utils
# Deprecated way
ee system install utils
```

***

### **Remove**
To remove complete stack
```bash
ee stack remove 
# Deprecated way
ee system remove
```
To remove single package from stack 
```bash
ee stack remove [nginx/php/mysql/postfix/adminer/phpmyadmin/wpcli/utils]
# Deprecated way
ee system remove [nginx/php/mysql/postfix/adminer/phpmyadmin/wpcli/utils]
```
Note : remove option uses apt-get remove at its backend

***
### **Purge**
To purge complete stack
```bash
ee stack purge
# Deprecated way
ee system purge
```
To purge single package 
```bash
ee stack purge [nginx/php/mysql/postfix/adminer/phpmyadmin/wpcli/utils]
# Deprecated way
ee system purge [nginx/php/mysql/postfix/adminer/phpmyadmin/wpcli/utils]
```
Note : purge option uses apt-get purge at its backend

***
### **Status**

To know the status for stack 
```bash
ee stack status
# Deprecated way
ee system status
```
***
### **Start / Stop / Restart / Reload**
To start / stop / restart all stack services
```bash
ee stack [start/stop/restart/reload]
# Deprecated way
ee system [start/stop/restart/reload]
```

***

