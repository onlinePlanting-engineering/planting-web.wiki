Upload **common image**, it is not required to bind any image group, which is used to upload single image, and return image link for rich editor usage.

```
API: /api/common/images/
Method: post
Authentication needed: Yes
Request Header: {'Accept': 'application/json', 'Authentication': 'Token <User Token>'}

Required fields: img : image file
Optional fields: name: string, desc: string
```
