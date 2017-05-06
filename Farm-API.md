获取所有的农场信息：

```
API: /api/farms/
Method: GET
```
返回结果：
```
{
    "data": [
        {
            "url": "http://localhost:8080/api/farms/2/",
            "id": 2,
            "name": "蒲朗庭在线农场",
            "owner": "17682371886",
            "price": 2999,
            "subject": "无农药、无添加、还原蔬菜自然模型",
            "is_delete": false,
            "notice": "http://localhost:8080/api/farms/2/notice/",
            "content": "http://localhost:8080/api/farms/2/content/",
            "images": [
                "http://localhost:8080/api/farmimages/4/",
                "http://localhost:8080/api/farmimages/5/",
                "http://localhost:8080/api/farmimages/6/"
            ]
        },
        {
            "url": "http://localhost:8080/api/farms/1/",
            "id": 1,
            "name": "宁波在线农场",
            "owner": "13362859339",
            "price": 2999,
            "subject": "无农药、无添加、还原蔬菜自然模型",
            "is_delete": false,
            "notice": "http://localhost:8080/api/farms/1/notice/",
            "content": "http://localhost:8080/api/farms/1/content/",
            "images": [
                "http://localhost:8080/api/farmimages/1/",
                "http://localhost:8080/api/farmimages/2/",
                "http://localhost:8080/api/farmimages/3/"
            ]
        }
    ],
    "status_code": 200
}
```

图片信息：
```
API: /api/farmimage/<IMAGE_ID>/
Method: GET
```
返回结果：
``` 
{
    "id": 4,
    "url": "http://localhost:8080/api/farmimages/4/",
    "farm": "蒲朗庭在线农场",
    "image": "http://localhost:8080/media/farm/9f462f188e0c4b1d976ee5989c75613a.png",
    "flags": "I",
    "is_delete": false
}
```
其中 flags 有两个值， I-Inner, O-Outer, X－Others 分别表示 农场内图片，农场外图片，和未分类图片。