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
Above command furthur asks for your username and email address, which will be set as your git username and email id to maintain track of configuration files. Also the same email address is used while creating wordpress website.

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
For EasyEngine (ee) auto completion, run the following command:
```bash
source /etc/bash_completion.d/ee
```
### Usage
Now, let us install EasyEngine stack. The following command will install nginx, php, mysql, and postfix with all their dependencies in one go.
```bash
ee stack install
```
Sample output:
```bash
^_^[root@example.com:~]# ee stack install
Adding rtCamp NGINX launchpad repository, please wait...
Adding Ondrej PHP5 launchpad repository, please wait...
Executing apt-get update, please wait...
Installing nginx-custom, please wait...
Reading package lists...
Building dependency tree...
Reading state information...
The following extra packages will be installed:
  libxslt1.1 nginx-common
The following NEW packages will be installed:
  libxslt1.1 nginx-common nginx-custom
0 upgraded, 3 newly installed, 0 to remove and 78 not upgraded.
Need to get 595 kB of archives.
After this operation, 1,692 kB of additional disk space will be used.
[...]
.
.
.
[...]
Setting up NGINX, please wait...
Generating SSL private key
Generating a certificate signing request (CSR)
Removing pass phrase from SSL private key
Generating SSL certificate
Setting up PHP5, please wait...
Setting up MySQL, please wait...
Executing service nginx restart, please wait...
Executing service php5-fpm restart, please wait...
Executing service mysql restart, please wait...
Git commit on /etc/nginx/, please wait...
Git commit on /etc/php5/, please wait...
Git commit on /etc/mysql/, please wait...
Git commit on /etc/postfix, please wait...
Downloading Adminer, please wait...
Downloading phpMyAdmin, please wait...
Downloading WP-CLI, please wait...
Installing phpMemcachedAdmin, please wait...
Downloading nginx FastCGI cleanup script, please wait...
Downloading OPcache, please wait...
Cloning Webgrind, please wait...
Cloning Anemometer, please wait...
Successfully installed all packages
Create your first WordPress site powered by NGINX using:
ee site create example.com --w
```
Now, you can create a sample wordpress and non-wordpress websites as many as you want. For example, to create a wordpress site called “example.com”, enter the following command.

```bash
ee site create example.com --wp
```
Sample output:
```bash
^_^[root@example.com:~]# ee site create example.com --wp
Creating example.com, please wait...
Creating symbolic link for example.com
Creating htdocs & logs directory
Downloading WordPress, please wait...
Setting up WordPress, please wait...
Updating WordPress permalink, please wait...
Installing Nginx Helper plugin, please wait...
Changing ownership of /var/www/example.com, please wait...
Git commit on /etc/nginx/, please wait...
Executing service nginx reload, please wait...

WordPress Admin Username: admin
WordPress Admin Password: CV1JtR0MfUdaDcQ

Successfully created new website: http://example.com
```
That’s it. My wordpress site has been created in less than 5 minutes. Very simple, isn’t?