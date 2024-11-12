## Install MySQL 

This was down on Debian Linux Machine

```
sudo apt-get update

sudo apt-install mariadb-server

sudo systemctl enable mariadb

sudo systemctl start mariadb

Sudo systemctl status mariadb
```

## Change Configurations

You can edit the files in /etc/mysql/ to configure the basic settings – log file, port number, etc. 

For example we binding our IP address to our server

```
# GET IP 

ip addr

# Bind to mysql server
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf

bind-address                            = x.x.x.x
```