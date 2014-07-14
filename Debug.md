# **EasyEngine** **(ee)**
## **Debug Module**
EasyEngine debug commands can be used to debug whole stack configuration or configuration for specific site.

1. [Global options](https://github.com/rtCamp/easyengine/wiki/Debug#stack-debug)
1. [Site options](https://github.com/rtCamp/easyengine/wiki/Debug#site-debug)

***
 
### **Global options**

These commands are used for server level debugging.
```bash
ee debug [Options]
Options :
         -i          # interactive debug.
         --nginx     # debug nginx.
         --rewrite   # debug nginx rewrite rules.
         --fpm       # debug FastCGI.
         --php        # debug php.
         --mysql     # debug mysql.

```
-**i** This option if used enables interacive debugging.

 
--**nginx**  This option enables nginx error_log, enable debug_connection for ip_address enlisted in    /etc/easyengine/ee.conf otherwise for all   ip's if ip_address is blank. 

--**rewrite** This option if used setus up rewrite log for nginx at server level.

--**fpm** This option if used chnage PHP5-FPM log_level from notice to debug level.

--**php** This option if used enable php-fpm slow log, xdebug profiling.

--**mysql** This option if used enable mysql slow log.

***
### **Site options**

These commands are used for site level debugging.

```bash
ee debug [websitename] [Options]
Options :
         -i           # interactive debug.
         --nginx      # debug nginx.
         --rewrite    # debug nginx rewrite rules.
         --wp         # debug wordpress sites.
         

```
-**i** 
    This option if used enables interacive debugging.

--**nginx**
    This option enables nginx error_log.

--**rewrite** 
    This option if used setus up rewrite log for nginx at site level.

--**wp** 
    This option if used enable wp-content/debug.log logging. If site is not specified, all wordpress site will have debugging enabled,  Also [add 4-lines to wp-config as specified here](https://rtcamp.com/tutorials/wordpress/debugging/). Also, installs and activated developer plugin.

