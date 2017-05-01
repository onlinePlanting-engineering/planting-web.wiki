How to reset password for specific user:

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