For maximum speed, ease of use and general hosting goodness we'll be using a Digital Ocean, whilst this tutorial will be focusing on DO, there’s little to no difference in the actual server setup so feel free to use your preferred host.

Once you've signed up you'll see an option to create a new droplet, clicking this you'll be prompted to select your configuration. For the hostname, if you’re setting up a live site with a domain name you'll want to use your FQDN such as example.com
![EasyEngine On DigitalOcean](https://cloud.githubusercontent.com/assets/1223371/3702151/d38467a0-13fb-11e4-9cee-3835d0888761.png)

Next we'll need to select our image, this currently needs to be Ubuntu 14.04:
![EasyEngine Ubuntu14.04](https://cloud.githubusercontent.com/assets/1223371/3702169/142a94d2-13fc-11e4-9cc9-cf9fd2482573.png)

Click create droplet and you’ll see your droplet spinning up in <60 seconds!
![EasyEngine Droplet](https://cloud.githubusercontent.com/assets/1223371/3702189/5d5319fe-13fc-11e4-9f62-20e15436f2b5.jpg)

You’ll shortly receive an email with the IP address and root password for your server. Open up your console and login through ssh:

### **Step 1 :  [[Install EasyEngine|Installation]]**

### **Step 2 :  [[Install Packages|Stack Install]]**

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