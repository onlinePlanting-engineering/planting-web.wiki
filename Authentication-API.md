## authentication modes are supported:

* Session (Disabled, due to conflict with TokenAuthentication)

In this mode, you can post to `/api/users/login/` api with your `username`, `email` and `password` to create a session, and then access securied resource with session.

* Token Authentication

First try to get token with api `/api/users/get_auth_token/` with POST method and specified user information

```
url: <http://<hostname:portname>/api/users/get_auth_token/

request headers = {"Content-Type":"application/json"}
method : POST
data = {"username":"***", "password":"*****"}
```

then you will get a token of specific user if exists, like below
```
{"token":"36a11406f9f90dd413500b0bad0b90bebd6f1710"}
```
after obtain `token`, you can use this token to retrieve protected information, take get user list information by api `/api/users/` with token in request headers
```
url: <http://<hostname:portname>/api/users/
headers: {"Authorization": "Token 36a11406f9f90dd413500b0bad0b90bebd6f1710"}
method: GET
```

* Json Web Token(JWT)

In this mode, you can post to `/api/auth/token/` with your `username` and `password` to get a token, and then access securied resource with the token.
Refer to below example:
```
curl -X POST -d "username=Frankin&password=W@e3r4t5" http://127.0.0.1:8000/api/auth/token/

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNmZSIsInVzZXJfaWQiOjEsImVtYWlsIjoiIiwiZXhwIjoxNDYxOTY1ODI5fQ.OTX7CZFZqxhaUnU9Da13Ebh9FY_bHMeCF1ypr9hXjWw

curl -H "Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNmZSIsInVzZXJfaWQiOjEsImVtYWlsIjoiIiwiZXhwIjoxNDYxOTY1ODI5fQ.OTX7CZFZqxhaUnU9Da13Ebh9FY_bHMeCF1ypr9hXjWw
" http://127.0.0.1:8000/api/users/
```

## Register, get token and retrieve protected information with token (Python example)
Python code
```
from django.test import TestCase
import requests,json

def printJson(json_obj):
    print(json.dumps(json_obj, indent=4, sort_keys=True))

user_info = {
    'username':'18082371886',
    'password':'q1w2e3r4',
}

base = 'http://localhost:8080'
list_users = '{0}/api/users/'.format(base)
login_url = '{0}/api/users/login/'.format(base)
register_url = '{0}/api/users/register/'.format(base)

get_auth_token_url = '{0}/api/users/get_auth_token/'.format(base)

print('--------- Try to get users without authentication ------------')
response = requests.get(list_users)
print(response.status_code)
printJson(response.json())


print('------------- Try to reister a user  -------------')
headers = {
    'Content-Type': 'application/json'
}
response = requests.post(register_url, json=user_info)

print('-------- try to get token of the specific user ----------')
user_login = {
    'username': user_info.get('username'),
    'password': user_info.get('password')
}

res = requests.post(login_url, json=user_login)
print(res.status_code)
printJson(res.json())
token = res.json().get('token', None)
print('Token: {0}'.format(token))

print('------- Get user list again with token in request header ---------')
headers2 = {
    'Authorization': 'Token {0}'.format(token)
}
response2 = requests.get(list_users, headers=headers2)
print(response2.status_code)
printJson(response2.json())
```
Output
```
-------- Try to get users without authentication ------------
403
{
    "detail": "Authentication credentials were not provided."
}
------------- Try to reister a user  -------------
-------- try to get token of the specific user ----------
200
{
    "token": "36a11406f9f90dd413500b0bad0b90bebd6f1710"
}
Token: 36a11406f9f90dd413500b0bad0b90bebd6f1710
------- Get user list again with token in request header ---------
200
[
    {
        "email": "fuzhiyong@126.com",
        "username": "Frankin"
    },
    {
        "email": "lixiaobo@163.com",
        "username": "Alex"
    },
    {
        "email": "fuzhiyong@gmail.com",
       "username": "admin"
    },
    {
        "email": "zhiyongf@126.com",
        "username": "frankin5"
    }

```

## How to reset password for specific user:

HTTP request:
```
api: /api/users/reset_password/
HTTP Method: PUT
HTTP Header: Accept: application/json
PUT data: {"username":"18082371187", "password":"q1w2e3r4"}
```
HTTP response:
```
{"detail":"password update succeed","status_code":200}
```

## Update user profile after login

First, you need to login to obtain token
```
Login API: /api/users/login/
Method: POST
Headers: {"Content-Type":"application/json"}
Data: {"username":"PHONE_NUMBER", "password":"***"}
```

Login success, you will get below response
```
{
    "token": "36a11406f9f90dd413500b0bad0b90bebd6f1710"
}
```

Then, you can get and update user profile, the <USER_ID> can be fetched by get current user info api `/api/users/user_info/`

```
get current user's info api: /api/users/user_info/
Method: GET
Request Headers: {"Authentication":"Token <TOKEN>"}
```
User information as below:
```
{  
   "status_code":200,
   "data":{  
      "id":17,
      "username":"18082371886",
      "profile":{  
         "nickname":"icnbrave",
         "gender":1,
         "addr":"浙江 宁波",
         "img_heading":"/media/user_17/f895b602bb5e4e229376bbed4f349914.png"
      }
   }
}
```

Start update user profile:

```
API: /api/users/<USER_ID>/
method: PUT, GET
request header: {"Content-Type":"multipart/form-data", "Authentication" : "Token <TOKEN>"
data: 
{
	"username":"phone number",
	"profile": {
		"nickname": "张三",
		"addr":"宁波，***",
		"gender": 0, // 0-unknown, 1-male, 2-female, 3-others
		"img_heading": ImageType // 上传本地头像图片
	}
}
```