### EE Stack Remove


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
Above command removes all packages installed by `ee stack install`

If you are thinking removing all packages is not suitable for you, can remove single packages by using following commands:

**[[NGINX|http://nginx.org/]]**
```bash
ee stack remove nginx
# Deprecated way
ee system remove nginx
```

**[[PHP|https://php.net/]]**
```bash
ee stack remove php
# Deprecated way
ee system remove php
```

**[[MySQL|http://www.mysql.com/]]**
```bash
ee stack remove mysql
# Deprecated way
ee system remove mysql
```
**[[Postfix|http://www.postfix.org/]]**
```bash
ee stack remove postfix
# Deprecated way
ee system remove postfix
```
**[[WP-CLI|https://github.com/wp-cli/wp-cli]]**

```bash
ee stack remove wpcli
# Deprecated way
ee system remove wpcli
```
**[[Adminer|http://www.adminer.org/]]**

```bash
ee stack remove adminer
# Deprecated way
ee system remove adminer
```
**[[phpMyAdmin|http://www.phpmyadmin.net/]]**
```bash
ee stack remove phpMyAdmin
# Deprecated way
ee system remove phpmyadmin
```
**Utilities**

Below command remove phpMemcachedAdmin, FastCGI cleanup script, OPcache, Webgrind, Anemometer.
```bash
ee stack remove utils
# Deprecated way
ee system remove utils
```