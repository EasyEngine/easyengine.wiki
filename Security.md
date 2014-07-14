# **EasyEngine (ee)**
## **Security**

EasyEngine (ee) provides security to your webserver through these ways.

1. [Authentication](https://github.com/rtCamp/easyengine/wiki/Security#authentication) 
1. [Admin Port](https://github.com/rtCamp/easyengine/wiki/Security#admin-port)
1. [IP Whitelisting](https://github.com/rtCamp/easyengine/wiki/Security#ip-whitelisting)

***
### **Authentication**
HTTP authentication credentials can be changed with this command.
```bash
ee secure --auth
```
### **Admin Port**

EasyEngine (ee)  provides access to its web utilities through registered port 22222, it can be customized using

```bash
ee secure --port
```

### **IP Whitelisting**
EasyEngine (ee) can whitelist IP's, which can be done using
```bash
ee secure --ip
```