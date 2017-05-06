## 作成済みアカウント
root / Neec2017!

## ログインする
```
PS C:\Users\katsube> vagrant up
（省略）

PS C:\Users\katsube> vagrant ssh

[vagrant@localhost ~]$ mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 3
Server version: 5.7.18 MySQL Community Server (GPL)

Copyright (c) 2000, 2017, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
```

## データベースを作成する
```
[vagrant@localhost ~]$ mysql -u root -p
mysql> CREATE DATABASE foobar;
```

## ユーザーを作成する
```
[vagrant@localhost ~]$ mysql -u root -p
mysql> CREATE USER vagrant@'localhost' IDENTIFIED BY 'PASSWORD';
mysql> GRANT SELECT,UPDARE ON dbname.* TO vagrant@'localhost';
mysql> exit;

[vagrant@localhost ~]$ mysql -u vagrant -p
mysql>
```
GRANT文で権限設定を行っています。どのデータベースのどのテーブルにどのような操作を行うか細かく設定が可能です。