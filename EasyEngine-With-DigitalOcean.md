For maximum speed, ease of use and general hosting goodness we'll be using a Digital Ocean, whilst this tutorial will be focusing on DO, there’s little to no difference in the actual server setup so feel free to use your preferred host.

Once you've signed up you'll see an option to create a new droplet, clicking this you'll be prompted to select your configuration. For the hostname, if you’re setting up a live site with a domain name you'll want to use your FQDN such as example.com
![EasyEngine On DigitalOcean](https://cloud.githubusercontent.com/assets/1223371/3702151/d38467a0-13fb-11e4-9cee-3835d0888761.png)

Next we'll need to select our image, this currently needs to be Ubuntu 14.04:
![EasyEngine Ubuntu14.04](https://cloud.githubusercontent.com/assets/1223371/3702169/142a94d2-13fc-11e4-9cc9-cf9fd2482573.png)

Click create droplet and you’ll see your droplet spinning up in <60 seconds!
![EasyEngine Droplet](https://cloud.githubusercontent.com/assets/1223371/3702189/5d5319fe-13fc-11e4-9f62-20e15436f2b5.jpg)

You’ll shortly receive an email with the IP address and root password for your server. Open up your console and login through ssh:

### Install EasyEngine on Ubuntu 14.04 LTS server
```bash
wget -qO ee rt.cx/ee && sudo bash ee
```
Sample output:
```bash
^_^[root@example.com:~]# wget -qO ee rt.cx/ee && sudo bash ee
Executing apt-get update, please wait...
Creating EasyEngine (ee) log directory, please wait...
Installing required packages, please wait...
Reading package lists...
Building dependency tree...
Reading state information...
coreutils is already the newest version.
curl is already the newest version.
ed is already the newest version.
tar is already the newest version.
wget is already the newest version.
The following extra packages will be installed:
[...]
.
.
.
[...]
Cloning EasyEngine (ee) stable branch, please wait...
Installing EasyEngine (ee), please wait...

EasyEngine (ee) required your name & email address
to track changes you made under the Git version control
EasyEngine (ee) will be able to send you daily reports & alerts in upcoming version
EasyEngine (ee) will NEVER send your information across
Enter your name [root]: Mitesh Shah
Enter your email address [root@example.com]: Mr.Miteshah@gmail.com

For EasyEngine (ee) auto completion, run the following command
source /etc/bash_completion.d/ee

EasyEngine (ee) installed successfully
EasyEngine (ee) help: https://rtcamp.com/easyengine/docs/

```