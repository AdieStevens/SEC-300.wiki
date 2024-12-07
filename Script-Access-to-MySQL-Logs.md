## Lab Overview

In this lab we want to set up our mysql logs so we can track failed logins

## Enabling MySQL Logs and Creating Logs

Edit mysql conf

```
Sudo nano /etc/mysql/mariadb.conf.d 
```

Add following entry: 

![{2A72EBD3-98BA-4425-8814-EBD5B5CDD1D2}](https://github.com/user-attachments/assets/c7e08dcf-de83-44f8-aaa5-bdebe0a26840)

Restart service

```
sudo systemctl restart mariadb
```

Start python webserver

![{77DB17B6-23D8-4467-80F0-0FDD91B4C003}](https://github.com/user-attachments/assets/107426ff-0338-47ad-b3fa-b91331a50f3c)

Fill out form

![{E507E293-FA15-443F-B90E-7CCFDAECD837}](https://github.com/user-attachments/assets/67e6076f-5fe3-49c6-b569-47c82b600bf1)

Make sure it was logged into your database: 

![{6919D8EC-8A9B-464A-92FB-91BB308289CB}](https://github.com/user-attachments/assets/533404d3-6aad-4eaf-9238-193bb8ace7ce)

Check and confirm that query.log was created and contains info from your current operations 

```
cd /var/log/mysql
cat query.log
```

![{EBDA025C-5539-4A56-BF0B-3EC4C4D0CDE0}](https://github.com/user-attachments/assets/78dc7e18-4aac-41d3-a272-cf69bf545d16)

Create some failed logs: 

![{82B098C1-2202-43C2-8DBB-D5DF119951D1}](https://github.com/user-attachments/assets/59a834e2-de07-4cc7-9e13-0f33bb065fac)

## Using Bash to Process Logs

Using grep display logs only from localhost connections: 

![{3F289019-6271-4672-AFE4-58CA6DAAAA81}](https://github.com/user-attachments/assets/1fec8e87-8e00-444c-b37b-6decafa20463)

Display logs only from webserver user

![{99BEE150-53BD-4024-8131-135E1D9151D3}](https://github.com/user-attachments/assets/9cb8a4cc-c8d0-474c-9fd3-c195196f1a77)

**Using awk**

in a directory created only for your script:
sudo nano dbsec.bash

![{FB5C0507-1800-4AD4-A9CB-010F00E63B4E}](https://github.com/user-attachments/assets/13cb20ba-d314-4e1d-9835-0be31bce6b89)

Sense I am on vcenter logs get messed up a little bit and does not catch all the times and everything else so mine looks a little different: 

![{6CA07E09-47E3-4E32-8FF0-E7A0496CF822}](https://github.com/user-attachments/assets/a8180305-ca64-4505-8d58-43c16f1e5014)

Make a script displaying successful connections: 

![{299387D4-8E83-40C0-8B9B-0AAFF3CB7C87}](https://github.com/user-attachments/assets/aa121112-003a-4297-9ec4-3950da8975a9)

**NOTE:** again I could not use “$1,$2” etc… because of how vmware handles logs and messes up the format so I just had to print the whole line. 

![{72D737DC-153D-40D2-9A00-20CA87AD9095}](https://github.com/user-attachments/assets/0a19cfdf-7fa3-41d4-b093-66793309a82c)

