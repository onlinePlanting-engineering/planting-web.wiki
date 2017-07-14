* Change branch to [wp-integration](https://github.com/onlinePlanting-engineering/planting-web/tree/wp-integration)

* Install python requirements [Django]

Install Python3 first
```
pip3 install virtualenv
virtualenv -p python3 .env
source .env/bin/activate
pip install -r requirements.txt
``` 

* Create database [MySQL Shell]
```
mysql -uroot -proot
CREATE DATABASE planting2 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

* Setup Wordpress (Point database to `planting2` in wp-config.php)

* Import WP user data with below command

Download [wp_users.sql](https://github.com/onlinePlanting-engineering/docs/blob/master/wp_users.sql) first.
```
mysql -uroot -p planting2 < wp_users.sql  (and then input mysql password)
```

* Migrate database schema [Django]
```
python manage.py migrate --fake-init
```

* Login from WP with initial username and password (planting / giX0fQiUzob1Tlorefi2x3bG)

http://localhost:8888/wp-admin 

* Login from Django with the same initial username/password (planting / giX0fQiUzob1Tlorefi2x3bG)

http://localhost:8000/admin

