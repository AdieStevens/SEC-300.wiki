## Install MySQL 

This was down on Debian Linux Machine

```
sudo apt-get update

sudo apt-install mariadb-server

sudo systemctl enable mariadb

sudo systemctl start mariadb

Sudo systemctl status mariadb
```

## Configuration Files

You can edit the files in /etc/mysql/ to configure the basic settings – log file, port number, etc. 

For example we binding our IP address to our server

```
# GET IP 

ip addr

# Bind to mysql server
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf

bind-address                            = x.x.x.x

sudo systemctl restart mariadb
```

Your first password configuration is under /etc/mysql/debian.cnf. In my case I did not have a password so all I had to do was log in with root

## Working in MYSQL - basic commands

To login

```
Sudo mysql -u root -p
```

Display current users to our database server

![{5B933D4D-4661-4483-AA15-1EE430F1E29F}](https://github.com/user-attachments/assets/71538999-81e0-4932-a983-50faff411b91)

Display databases currently on the server

![{CFBFBC78-69FA-4710-B36B-F467D56184E0}](https://github.com/user-attachments/assets/402cfbfb-a1fb-4b40-af29-951b20477c99)

 Create Registration database: 

![{7EF0C178-2421-4EBB-A6C0-D344CEB1B1DE}](https://github.com/user-attachments/assets/7ece0cb5-b6e0-4e30-8a46-dce88aaa7ef2)

Create Requests table: 

![{6AA5E1A2-E885-43D9-9E55-48DA4BA1AE14}](https://github.com/user-attachments/assets/5275d125-b315-42f9-be08-596572e3e153)

To see the table structure: 

![{DBF6EC42-0AFA-42CD-8719-3C4A2D73B96F}](https://github.com/user-attachments/assets/4f7a40fe-0dc9-496a-a4ec-d8b093d5fb12)

Inserting dummy/test data: 

![{A8C8ED52-52D6-4DDC-9B5D-EB13A0B80178}](https://github.com/user-attachments/assets/9634194d-b8dd-494e-a9cc-aa9a3ad04548)
