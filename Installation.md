# **EasyEngine** **(ee)**
## **Installation**
Installing easyengine into your system is very easy and it can be done in following way

```bash
# Stable branch
curl -sL rt.cx/ee | sudo bash
# Refactor branch
wget -qO ee rt.cx/eebeta && sudo bash ee refactor
```

above command installs EasyEngine, now to install ee stack

```bash
ee stack install
# Another way
ee system install
``` 

above command installs following packages in your system

1. NGINX
1. PHP5.5
1. MySQL
1. Postfix
1. phpMyAdmin
1. WP-CLI
1. Adminer
1. Webgrind
1. Anemometer