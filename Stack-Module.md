# **EasyEngine** **(ee)**
## **Stack Module**
EasyEngine(ee) Stack Module covers command related to packages in ee stack which includes NGINX, PHP5.5, MySQL, MemCache, OpCache, PhpMyadmin, Postfix, WP-CLI, adminer.

Stack Module provides following as stack/system 

1. [Install]()
1. [Start]()
1. [Restart]()
1. [Status]()
1. [Remove] ()
1. [Purge]()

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

**PHP**
```bash
ee stack install php
#Another way
ee system install php
```

**NGINX**
```bash
ee stack install nginx
#Another way
ee system install nginx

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
```bash
ee stack install wpcli
#Another way
ee system install wpcli
```
**Adminer**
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
```bash
ee stack install utils
#Another way
ee system install utils

#Note above command installs phpMemcachedAdmin, FastCGI cleanup script, OPcache, Webgrind, Anemometer.

```

***

### **Start/Stop**
To start or stop stack services
```bash
ee stack start/stop
#Another way
ee system start/stop
 
```
