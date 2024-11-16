## Creating pets Database 

```
#Log into mysql
sudo mysql -u root -p

#Creating Database
USE Mysql
CREATE DATABASE pets
```

Create two tables: 

![image](https://github.com/user-attachments/assets/fb985142-2839-4333-b3fb-1c55bae55549)

Add Owner Information: 

![image](https://github.com/user-attachments/assets/e47e29f3-8e15-4d19-b393-c488c2efc543)

Add cat information (Forgot Screenshot - Command below):

```
INSERT INTO cats (name, ownerid, birth) VALUES ('Butcher', 2, '2018-01-05'), ('Hughie', 1, '2021-06-14'), ('Omelander', 4, '2020-11-06'), ('Atrain', 4, '2020-11-07');
``` 

![image](https://github.com/user-attachments/assets/34c069c0-c745-4775-ad98-80b35a76bdd5)

## Queries: 

SQL query that displays name and birth of cats whose names are Butcher: 

![image](https://github.com/user-attachments/assets/9a6bdf32-5211-431f-b635-09d0c031336a)

SQL query that displays name and birth of cats whose owners names are starting with the letter 'A'

![image](https://github.com/user-attachments/assets/f8d680bd-843c-43a3-8e17-dba41d9f224f)

SQL query (using a UNION) that displays the cat names, their owners names, and the birth of cats in single table for cats born in year 2020

![image](https://github.com/user-attachments/assets/2ae9453e-0a80-4fc0-9cc0-d50252c83bd9)

SQL query that displays names of owners who has no cats

![image](https://github.com/user-attachments/assets/06855cc2-bcae-4326-a2af-db73e14903c7)




