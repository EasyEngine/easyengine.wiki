# **EasyEngine (ee)**
## **Security**

EasyEngine (ee) provides security to your webserver through these ways.

1. [Authentication]() 
1. [Admin Port]()
1. [IP Whitelisting]()

***
### **Authentication**
While installing EasyEngine (ee), credentials provided can be altered using command.
```bash
ee secure --auth

```
### **Admin Port**

EasyEngine (ee)  provides access to its web utilities through its registered port 22222, it can be customized using,
```bash
ee secure --port

```

### **IP Whitelisting**
EasyEngine (ee) can whitelist IP's, which can be done using
```bash
ee secure --ip

```