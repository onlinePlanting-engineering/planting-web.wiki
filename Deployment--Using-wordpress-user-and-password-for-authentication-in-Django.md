## Environment preparation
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

## Demo

* login http://9.191.92.95/wp-admin with (planting / giX0fQiUzob1Tlorefi2x3bG)
* login http://9.191.92.95:8000/admin with (planting / giX0fQiUzob1Tlorefi2x3bG)
* get WP token with below api
```
API Endpoint: http://9.191.92.95/wp-json/jwt-auth/v1/token
POST data: username: planting, password: giX0fQiUzob1Tlorefi2x3bG
```
Response: 
```
{
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3Q6ODg4OCIsImlhdCI6MTUwMDAwMDY0MSwibmJmIjoxNTAwMDAwNjQxLCJleHAiOjE1MDA2MDU0NDEsImRhdGEiOnsidXNlciI6eyJpZCI6IjEifX19.P6mT2QVoGW2-lwPOeu-_Oj9cf1-AGDxmc-QDFY5bINo",
    "user_email": "zhiyongf@onlineplanting.com",
    "user_nicename": "planting",
    "user_display_name": null
}
```
* get Django token with below api
```
API Endpoint: http://9.191.92.95:8000/api/users/get_auth_token/
POST data:  username: planting, password: giX0fQiUzob1Tlorefi2x3bG
```
response:
```
{
    "token": "5d9fcb1678ed16dd9fdd80241b54a6a0d7ec6c98"
}
```

Now you can use Django token to invoke Django REST APIs, and use Wordpress token to invoke Wordpress Rest APIs

* Upload common image to Django server

```
API Endpoint: http://9.191.92.95/wp-json/wp/v2/posts
Request Header: { Authorization : Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC85LjE5MS45Mi45NSIsImlhdCI6MTUwMDAwMDg5NiwibmJmIjoxNTAwMDAwODk2LCJleHAiOjE1MDA2MDU2OTYsImRhdGEiOnsidXNlciI6eyJpZCI6IjEifX19.aF-SDd3j_drszbdrjyIZ4D-2Sm5AJl0fAIBDpLxiPbo}
Post body: { slug: "Frankin-first-blog", status: "draft", title: "Frankin's first blog", author: 1, ... }
```

* Create a post to Wordpress
```
API Endpoint: http://9.191.92.95:8000/api/common/images/
Request Header: {Authorization: 'Token 5d9fcb1678ed16dd9fdd80241b54a6a0d7ec6c98', Content-Type: form-data}
POST Body: name: "农场图片"， desc: "图片描述", img: file type
```

### Screen Shots:
- Django Admin UI
![Django Admin UI](https://raw.githubusercontent.com/onlinePlanting-engineering/docs/master/imgs/Django-admin-ui.png)

- WP Admin UI
![WP Admin UI](https://github.com/onlinePlanting-engineering/docs/blob/master/imgs/wp-ui.png)

- Django Token API
![Django Token API](https://github.com/onlinePlanting-engineering/docs/blob/master/imgs/django-token-api.png)

- WP Token API
![WP Token API](https://github.com/onlinePlanting-engineering/docs/blob/master/imgs/wp-token-api.png)

- Django Upload Image API
![Django Upload Image API](https://github.com/onlinePlanting-engineering/docs/blob/master/imgs/django-common-image-upload-api.png)

![WP post create](https://github.com/onlinePlanting-engineering/docs/blob/master/imgs/wp-post-create.png)
