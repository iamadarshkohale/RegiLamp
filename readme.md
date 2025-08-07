# RegiLAMP – Registration + LAMP

## Introduction:

In this project, we’ll build and deploy a user registration form using the LAMP stack — an open-source web platform that combines Linux, Apache, MySQL, and PHP to host dynamic websites and web apps.

The main goal is to create a fully functional registration system where users can input and store their details securely in a database. This hands-on project helps you understand how frontend forms interact with backend scripts and databases in a real-world server environment.

Whether you're a beginner trying to learn full-stack web development or someone preparing for a DevOps/cloud deployment role, this project demonstrates the foundational principles of hosting web applications on a traditional server-based stack.

## Architecture:

![img](./img/LAMP.drawio.png)


## Prerequisites:

- Open Ports: 80 (HTTP), 443 (HTTPS)

- Optional: Domain name + SSL (Let’s Encrypt)

- Browser for testing your form

## Steps:

Step-1:

Create one EC2 instance with security group attached and private key,also we will to use LAMP script.

![img](./img/script.png)

Name the server as "registration_form"

![img](./img/instance.png)

Step-2:

Before further operations check by running the public ip whether script has ran or not.

![img](./img/trial%20output.png)
Output should look like this one!

Step-3:

Now change the directory to /var/www/html/ and create a file name "signup.html"using text editor vim and insert the following code.

CMD: sudo vim signup.html

![img](./img/Screenshot%202025-07-09%20222504.png)

Step-4:

Again create one file name "submit.php" using vim  editor and insert code.

![img](./img/Screenshot%202025-07-09%20222737.png)

Step-5:

Now create one database name "facebook".Create table in that database and add following data.

![img](./img/Screenshot%202025-07-09%20222951.png)

Step-6:

Install connector using cmd: yum install php8.4-mysqlnd.86_64

It will connect database and application.

Step-7:

Restart all services:

systemctl restart httpd

systemctl restart mariadb

systemctl restart php-fpm

Step-8:

Now run the public-ip and add some data in registration form and check database whether it is stored or not.

Step-i:
![img](./img/signup%20form.png)

step-ii:
![img](./img/Record.png)

Step-iii:
![img](./img/Record2.png)

Step-iv:
![img](./img/final%20records.png)


## Summary:

In this project, we built and deployed a user registration form using the powerful LAMP stack — Linux, Apache, MySQL, and PHP. This project demonstrated how to:

Set up a LAMP environment on a Linux server 

Create a dynamic HTML form for user input 

Process and validate data using PHP 

Store form data securely in a MySQL database 

Deploy the form on a publicly accessible server
