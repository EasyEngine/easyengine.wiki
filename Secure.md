# **EasyEngine (ee)**
## **Secure**

EasyEngine (ee) provides security to your webserver through these ways.

1. [HTTP Authentication](https://github.com/rtCamp/easyengine/wiki/Security#authentication) 
1. [Admin Port](https://github.com/rtCamp/easyengine/wiki/Security#admin-port)
1. [IP Whitelisting](https://github.com/rtCamp/easyengine/wiki/Security#ip-whitelisting)

***
### **HTTP Authentication**
HTTP authentication credentials can be changed with this command.
```bash
ee secure --auth
```
This will prompt you to enter username and password, if you don't enter anything it will set default username and password as easyengine.

```bash
ee secure --auth
Provide HTTP authentication user name [easyengine]: user
Provide HTTP authentication password [easyengine]: 
Executing service nginx reload, please wait...
```

***

### **Admin Port**

EasyEngine (ee)  provides access to its web utilities through registered port 22222, it can be customized using

```bash
ee secure --port
```
This command will ask you to enter the port you want to setup for accessing web utilities of EasyEngine (ee).

```bash
ee secure --port
EasyEngine admin port [22222]: 55555  
Executing service nginx reload, please wait...
```

***


### **IP Whitelisting**
EasyEngine (ee) can whitelist IP's, which can be done using
```bash
ee secure --ip
```
The list of IP addresses, should be provided in comma seperated format for whitelisting them. By default 127.0.0.1 will be the whitelisted IP address. 

```bash
ee secure --ip
Enter the comma separated IP addresses to white list [127.0.0.1]: 1.2.3.4, 2.3.6.4,2.3.9.8
Executing service nginx reload, please wait...

```