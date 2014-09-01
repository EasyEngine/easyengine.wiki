# **EasyEngine** **(ee)**
### **EE Stack Install**

1. [[Install Web packages|https://github.com/rtCamp/easyengine/wiki/Web-Packages-Install#install-web-packages]]
1. [[Install Mail packages |https://github.com/rtCamp/easyengine/wiki/Web-Packages-Install#install-nginx]] 
1. [[Install All packages | https://github.com/rtCamp/easyengine/wiki/Web-Packages-Install#install-php]]

***
#### Install web packages:
```bash
ee stack install
# Or
ee stack install --web
```
It will install all the packages required for web server.

This command in details explained here.

#### Install Mail packages:
```bash
ee stack install --mail
```

It will install all the packages required for mail server.

This command in details explained here.

#### Install All packages:
```bash
ee stack install --all
```
This command is combination of following two commands:
```bash
ee stack install --web
```
and
```bash
ee stack install --mail
```
