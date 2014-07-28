### EE Stack Remove
To remove all EasyEngine packages use this command.

```bash 
ee stack remove
# Deprecated way
ee system remove
```
Sample output:
```bash
^_^[root@example.com:~]# ee stack remove
remove nginx-custom package, please wait...
Reading package lists...
Building dependency tree...
Reading state information...
The following package was automatically installed and is no longer required:
  libxslt1.1
Use 'apt-get autoremove' to remove it.
The following packages will be REMOVED:
[...]
.
.
.
[...]
Removing Adminer, please wait...
Removing phpMyAdmin, please wait...
Removing WP-CLI, please wait...
Remove EasyEngine (ee) admin utilities, please wait...
Removing unwanted packages, please wait...
[...]
.
.
.
[...]
Successfully removed all packages
```

If you are thinking removing all packages is not suitable for you, can remove single packages by using following commands:

**NGINX**
```bash
ee stack remove nginx
# Deprecated way
ee system install nginx
```

**PHP**
```bash
ee stack remove php
# Deprecated way
ee system install php
```

**MySQL**
```bash
ee stack remove mysql
# Deprecated way
ee system install mysql
```
**Postfix**
```bash
ee stack remove postfix
# Deprecated way
ee system install postfix
```
**WP-CLI**

WP-CLI is commandline wordpress management tool.
```bash
ee stack remove wpcli
# Deprecated way
ee system install wpcli
```
**Adminer**

Adminer is alternative to phpMyAdmin
```bash
ee stack remove adminer
# Deprecated way
ee system install adminer
```
**phpMyAdmin**
```bash
ee stack remove phpMyAdmin
# Deprecated way
ee system install phpmyadmin
```
**Utilities**

Below command installs phpMemcachedAdmin, FastCGI cleanup script, OPcache, Webgrind, Anemometer.
```bash
ee stack remove utils
# Deprecated way
ee system install utils
```