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
    "id": 1,
    "name": "img1.png",
    "url": "/images/huanqiubushou/products/apple/img1.png",
    "imageable_id": 17,
    "imageable_type": "Product",
    "remark": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-04T08:07:40.000Z",
    "updated_at": "2016-12-04T08:07:40.000Z"
  }
}
```

## 创建多张图片
```
POST /api/v1/upload_multiple_files
```
参数：
```
{
    "image": {
        "name": "xxx",
        "remark": "xxx",
        "category": 1,
    },
    "owner_id": 1,
    "owner_type": "Product"
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "name": "img1.png",
    "url": "/images/huanqiubushou/products/apple/img1.png",
    "imageable_id": 17,
    "imageable_type": "Product",
    "remark": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-04T08:07:40.000Z",
    "updated_at": "2016-12-04T08:07:40.000Z"
  }
}
```