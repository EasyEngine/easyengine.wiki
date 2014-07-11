# **EasyEngine** **(ee)**
## **Beta Testing**
#### :warning:**Warning : Please, Do not try this beta version on your live/production server.**
After major efforts and wait for you, We are happy to announce beta release of EasyEngine (ee) refactor 2.0.0 . 
### **How to update ?**
#### **Set alias:**
```bash
alias eeupdate="wget -qO /tmp/eeupdate https://raw.githubusercontent.com/rtCamp/easyengine/refactor/bin/update && sudo bash /tmp/eeupdate"
```

#### **Update EasyEngine (ee):**
```bash
eeupdate
````

### **How to install EasyEngine (ee) beta on fresh server?**
#### **Install EasyEngine (ee):**
```bash
wget -qO ee rt.cx/eebeta && sudo bash ee refactor 
```
#### **Install packages:**
```bash
ee stack install
```
#### **Create website:**
```bash
ee site create example.com --wp
```
Let us know us your beta testing reviews on [![EasyEngine chat](https://badges.gitter.im/rtCamp/easyengine.png)](https://gitter.im/rtCamp/easyengine)
