If you are encountering error like '1366, "Incorrect string value:' when update data with Chinese character, which is caused by the default charset of MySQL is latin charset, you need to change it to utf8mb4

```
ALTER DATABASE planting2 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
ALTER TABLE images_commonimage CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

then apply such command to all tables.

Or change MySQL global default charset from my.cnf
For MAMP, create a new my.cnf in /Application/MAMP/conf/my.cnf and add below lines
```
[client]
default-character-set=utf8mb4

[mysql]
default-character-set=utf8mb4

[mysqld]
collation-server = utf8mb4_unicode_ci
init-connect='SET NAMES utf8mb4'
character-set-server = utf8mb4
```
and then restart MAMP servers