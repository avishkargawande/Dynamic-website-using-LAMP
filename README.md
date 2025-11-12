
# Deploying Dynamic Website using LAMP 
The LAMP(Linux, Apache, MariaDB, PHP) is one of the most popular open-source platforms for hosting **dynamic websites and applications**.

This project demonstrates how to set up a complete **LAMP environment** on an Amazon Linux EC2 instance,making it easy to deploy and manage dynamic websites in the cloud.




##  Components

**Linux** → Operating System (Amazon Linux)
**Apache (httpd)** → Web Server
**MariaDB** → Database Server
**PHP** → Server-side scripting
##  Steps to Deploy
**STEP 1** :- Launch an EC2 Instance 

**STEP 2**:- connect EC2 Instance

[![Screenshot.png](https://i.postimg.cc/5yMw62Pp/Screenshot.png)](https://postimg.cc/mz8cnBWF)



**STEP 3** :- Update System Packages

[![Screenshot-2025-08-25-214006.png](https://i.postimg.cc/50pxFPgG/Screenshot-2025-08-25-214006.png)](https://postimg.cc/zbbmsF9S)

**STEP 4**:- Install, start, ebable, status Apache (httpd)

[![2.png](https://i.postimg.cc/Hkj7WMYd/2.png)](https://postimg.cc/w18B07RG)

[![3.png](https://i.postimg.cc/yNHBpqrt/3.png)](https://postimg.cc/BjMdtz3B)


**STEP 5**:- Install, start, ebable,status MariaDB (mysql)

[![4.png](https://i.postimg.cc/g0N5Vf9v/4.png)](https://postimg.cc/f3SBZqRL)

[![5.png](https://i.postimg.cc/3NPzypsV/5.png)](https://postimg.cc/N2kdSyfk)

**STEP 6**:- Install, start, ebable,status PHP

[![6.png](https://i.postimg.cc/ZR9SCT99/6.png)](https://postimg.cc/JDWgFC5m)

[![7.png](https://i.postimg.cc/MK08c3GY/7.png)](https://postimg.cc/6yQPg0n7)

**STEP 7**:- Create HTML and PHP Page
 
* go to default directory : cd /var/www/html/ 

* Create index.html :  sudo vim index.html 

* add : <h1> hello, LAMP is working </h1>

* create index.php : <?php 

   phpinfo(); 
?>

[![Screenshot-2025-08-25-220047.png](https://i.postimg.cc/63CMHSgj/Screenshot-2025-08-25-220047.png)](https://postimg.cc/njcKrdHB)

**STEP 8**:- Verification
 * Open in browser:

 [![8.png](https://i.postimg.cc/Y9XzyH8x/8.png)](https://postimg.cc/qh3KzWPt)

 **STEP 9** :- Output

 [![Screenshot-2025-08-25-220254.png](https://i.postimg.cc/y6bTm7D1/Screenshot-2025-08-25-220254.png)](https://postimg.cc/MX1Rx20N)

 [![Screenshot-2025-08-25-220331.png](https://i.postimg.cc/zGSWcNGR/Screenshot-2025-08-25-220331.png)](https://postimg.cc/3kNdkPpK)
 



## Summary

This project shows how to deploy a dynamic website on an Amazon Linux EC2 instance using the LAMP (Linux, Apache, MariaDB, PHP). It guides you through installing the web server, database, and PHP, creating test pages, and verifying deployment. A simple and practical way to learn full-stack hosting on AWS.