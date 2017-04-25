Two authentication models are supported:

* Session

In this model, you can post to `/api/users/login/` api with your `username`, `email` and `password` to create a session, and then access securied resource with session.

* Json Web Token(JWT)

In this mode, you can post to `/api/auth/token/` with your `username` and `password` to get a token, and then access securied resource with the token.
Refer to below example:
```
curl -X POST -d "username=Frankin&password=W@e3r4t5" http://127.0.0.1:8000/api/auth/token/

eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNmZSIsInVzZXJfaWQiOjEsImVtYWlsIjoiIiwiZXhwIjoxNDYxOTY1ODI5fQ.OTX7CZFZqxhaUnU9Da13Ebh9FY_bHMeCF1ypr9hXjWw

curl -H "Authorization: JWT eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNmZSIsInVzZXJfaWQiOjEsImVtYWlsIjoiIiwiZXhwIjoxNDYxOTY1ODI5fQ.OTX7CZFZqxhaUnU9Da13Ebh9FY_bHMeCF1ypr9hXjWw
" http://127.0.0.1:8000/api/users/
```