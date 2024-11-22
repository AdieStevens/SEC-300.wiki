**Network:**

| **Server Name**    | **IP Address**  |
|---------------------|-----------------|
| kali-database       | 10.0.17.195     |
| kali-webserver      | 10.0.17.194     |

## Creating Remote User in Database

Create user for remote access & Grant all privleges: 

![image](https://github.com/user-attachments/assets/2c164c85-2296-480c-839b-c1967ce93693)

Allow connection from port to VM:

![image](https://github.com/user-attachments/assets/09630d61-b6b7-4914-8077-348017fb0acd)

## Install Python Flask

This flask we used our "kali-webserver" to host

Update and make sure you install python3 

![image](https://github.com/user-attachments/assets/bc927db1-43fb-4916-9822-9453555a9af0)

Install pip for installing python addons

![image](https://github.com/user-attachments/assets/7cefe06a-9b4d-47d4-9cc9-051b4fe5e949)

Install Virtual Environment for python (Flask needs it)

![image](https://github.com/user-attachments/assets/f1b567a2-3c9a-4c18-ba1f-3d929a41d999)

Find yourself a cozy project directory and navigate there. I have chosen: 

![image](https://github.com/user-attachments/assets/1a4247f6-d4f3-4589-aedc-030ea5f09519)

Create virtual environment - Note: this might ask for (apt-get install python3-full)

![image](https://github.com/user-attachments/assets/17ef1d80-607d-481a-b002-34522c63939c)

Activate virtual environment

![image](https://github.com/user-attachments/assets/a6efacd6-5b34-450c-bc12-ea84e328c21b)

Create directory for Flask

![image](https://github.com/user-attachments/assets/3b155689-3717-4ef8-bcaf-d89d1d67ca7a)

Required pieces for MySQL (some are just in case)

```
pip install Flask-MySQLdb #(This did not work - I dont think its a problem but might have to come back to this)
pip install flask-mysql
pip install cryptography
```

## Setup Python Flask

You first need an app.py where things will start up.
You will need templates where html fill will be located
You will need static folder where js, css etc. will be located

Here is what my project tree looks like: 

![image](https://github.com/user-attachments/assets/3078bad7-8f6c-489e-a6ff-1b26b4c29d1c)

Start with app.py

![image](https://github.com/user-attachments/assets/cce65c84-e4fb-44ce-97f2-ab7bbd8c64f3)

![image](https://github.com/user-attachments/assets/303d62ef-ea40-4e1e-88e3-55d8ec97a73d)

Next, button.html under templates directory

![image](https://github.com/user-attachments/assets/937b8ffc-630b-49e8-8a62-056da2217e7e)

![image](https://github.com/user-attachments/assets/e14e7a7d-b16d-4768-a799-a23590f9eb43)

Then we make a  js file which is located under /static/js/

![image](https://github.com/user-attachments/assets/3126136d-e8d6-47b1-8aa7-094030f01d48)

Finally we can create a short bash script that starts this flask application: 

![image](https://github.com/user-attachments/assets/b9ecdda2-7e7d-47da-987f-8b8424b70e6d)

Then we can access this database via browser through the IP addresses that it is running on: 

![image](https://github.com/user-attachments/assets/6d1cd917-aee8-4548-a0a8-e18b58cbc489)



