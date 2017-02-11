# images api
## 查询所有图片
```
GET /api/v1/images
```
参数：
```
无
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": []
}
```

***

## 创建图片
```
POST /api/v1/images
```
参数：
```
{
    "category": 1,
    "owner_id": 1,
    "owner_type": "Product",
    "document_data": [
        "file data stream1",
        "file data stream2"
    ]
}
```
响应：
```
{
    "code": 0,
    "message": "successful",
    "data": {
        "id": 42,
        "name": "test.png",
        "imageable_id": 2022,
        "imageable_type": "Product",
        "remark": "remark",
        "is_deleted": null,
        "deleted_at": null,
        "created_at": "2017-02-11T21:12:51.000+08:00",
        "updated_at": "2017-02-11T21:12:51.000+08:00",
        "picture": {
            "url": null
        },
        "category": 1,
        "pictures": [
            {
                "id": 59,
                "image_id": 42,
                "document": {
                    "url": "/uploads/document/document/59/1378060-2a5b804101c90da2.jpg"
                },
                "created_at": "2017-02-11T21:12:51.000+08:00",
                "updated_at": "2017-02-11T21:12:51.000+08:00"
            },
            {
                "id": 60,
                "image_id": 42,
                "document": {
                    "url": "/uploads/document/document/60/1378060-275ef4fbd48dbef0.jpg"
                },
                "created_at": "2017-02-11T21:12:51.000+08:00",
                "updated_at": "2017-02-11T21:12:51.000+08:00"
            },
            {
                "id": 61,
                "image_id": 42,
                "document": {
                    "url": "/uploads/document/document/61/1378060-364fb5899d9d784b.jpg"
                },
                "created_at": "2017-02-11T21:12:51.000+08:00",
                "updated_at": "2017-02-11T21:12:51.000+08:00"
            },
            {
                "id": 62,
                "image_id": 42,
                "document": {
                    "url": "/uploads/document/document/62/1378060-a5b41b0855ec0ce5.jpg"
                },
                "created_at": "2017-02-11T21:12:51.000+08:00",
                "updated_at": "2017-02-11T21:12:51.000+08:00"
            }
        ]
    }
}
```
