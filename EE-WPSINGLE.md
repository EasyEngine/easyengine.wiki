# EasyEngine (ee)

## Standard WordPress Sites:

**Wordpress Site With No Cache**
```bash
ee site create example.com --wp
```
Sample Output : 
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
**WordPress website with W3 Total Cache**
```bash
ee site create example.com --w3tc
```
Sample Output : 
```bash
^_^[root@example.com:~]# ee site create example.com --w3tc
Creating example.com, please wait...
Creating symbolic link for example.com
Creating htdocs & logs directory
Downloading WordPress, please wait...
Setting up WordPress, please wait...
Updating WordPress permalink, please wait...
Installing Nginx Helper plugin, please wait...
Installing W3 Total Cache plugin, please wait...
Changing ownership of /var/www/example.com, please wait...
Git commit on /etc/nginx/, please wait...
Executing service nginx reload, please wait...

WordPress Admin Username: admin
WordPress Admin Password: L9wyVGrXQTMYIqA

Configure W3TC:		http://example.com/wp-admin/admin.php?page=w3tc_general
Page Cache:		Disk Enhanced
Database Cache:		Memcached
Object Cache:		Memcached
Browser Cache:		Disable
Successfully created new website: http://example.com
```
W3 Total Cache configuration guidelines are displayed when you create site with `--w3tc option` 

In above example visit http://example.com/wp-admin/admin.php?page=w3tc_general
![page cache](https://cloud.githubusercontent.com/assets/7354660/3731529/ea4989b8-16ec-11e4-9d28-a22e8ed53948.png)
![database objectcache](https://cloud.githubusercontent.com/assets/7354660/3731535/3d7aa3f6-16ed-11e4-9331-68dc8b35365b.png)
![browser cache](https://cloud.githubusercontent.com/assets/7354660/3731528/ea483ca2-16ec-11e4-828e-fde693003668.png)

**WordPress website with WP Super Cache**
```bash
ee site create example.com --wpsc
```
Sample Output : 
```bash
```

**WordPress Website with NGINX Fast-CGI Cache**
```bash
ee site create example.com --wpfc
```
Sample Output : 
```bash
```

