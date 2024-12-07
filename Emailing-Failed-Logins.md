## Lab Overview

Now that we have set up where our mysql logs go and how to properly view them. We want to create a script that is on a schedule to send us daily failed login attempts. 

## Enabling Email Server (ssmpt) 

You can use the following link to create a apppassword for your gmail: 

[App Passwords ](https://security.google.com/settings/security/apppasswords)

From here select an app name - it can be anything but make it specific. Then generate a password and note it done

Install ssmtp: 

```
sudo apt-get update
sudo apt-get install ssmtp
```

Editing ssmtp conf: 

```
sudo nano /etc/ssmtp/ssmtp.conf
```

Here is example configuration: 

```
root=yourname@gmail.com
mailhub=smtp.gmail.com:587
AuthUser=yourname@gmail.com
AuthPass=Your pass you generated - NO SPACES
UseSTARTTLS=Yes
```

Sending email: 

```
echo "To: yourname@gmail.com" > emailform.txt
echo "Subject: Database Incident" >> emailform.txt
echo "Incident of Database" >> emailform.txt
cat emailform.txt | ssmtp yourname@gmail.com
```

If this works you should recieve an email that looks something like this: 

![{436208A4-5478-4052-A2A4-920680C54313}](https://github.com/user-attachments/assets/a9bbadd2-6382-4779-830f-e341eb804101)

Add some code to our dbsec.bash to email failed login attempts: 

```
# I added $0 to mine because on vmware logs can be annoying and not show timestamps. The "$0" just includes the entire line

function getFailedLogins() {
  cat /var/log/mysql/query.log | awk -F"[[:space:]]+" '/Access denied/ {print $0}' \
  | sed s/\://g
}

{
  echo "To: your.name@gmail.com"
  echo "Subject: Database Failed Logins"
  echo ""
  echo "The following failed login attempts were detected:"
  getFailedLogins
} > emailform.txt

cat emailform.txt | ssmtp your.name@gmail.com
```

When you run it, you should see an email like this: 

![{5EBB6946-1BE4-4F43-8BA1-D86C1D946259}](https://github.com/user-attachments/assets/ab2c34c2-2637-4dc8-ae89-4cbff44c7f9f)

**Scheduling with cron**

To list scheduled tasks: 

```
crontab -l
```

To Edit scheduled taks 

```
crontab -e #I chose nano as my editor
```

In here there are some explanations as how to set a scheduled task. This is what mine looks like: 

```
02 16 * * * /bin/bash -c "/home/champuser/Desktop/databaselogs/dbsec.bash"
```

This sets a script to run dbsec.bash at 4:02

Make sure you give correct permissions to **dbsec.bash** or it will not work 

```
sudo chmod +x dbsec.bash
```

In the end you should get an email at that designated time (mine bing 4:02) with failed login attempts: 

![{985AF269-1AA8-4BDB-9274-282AB71881E5}](https://github.com/user-attachments/assets/5fcf6c20-7345-48d8-89a9-2cf3fabf2b07)

After your done make sure to delete scheduled task if this is just for testing purposes. 