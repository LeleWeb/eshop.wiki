# collections api
## 查询指定用户的所有收藏
```
GET /api/v1/collections?owner_type=Customer&owner_id=4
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
  "data": [
    {
      "id": 1,
      "object_type": "Product",
      "object_id": 16,
      "owner_type": "Customer",
      "owner_id": 4,
      "is_deleted": null,
      "remark": null,
      "deleted_at": null,
      "created_at": "2016-12-06T07:06:36.000Z",
      "updated_at": "2016-12-06T07:06:36.000Z"
    }
  ]
}
```

***
## 查询单个收藏
```
GET /api/v1/collections/:id
```
参数：
```
id: account id
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "object_type": "Product",
    "object_id": 16,
    "owner_type": "Customer",
    "owner_id": 4,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-06T07:06:36.000Z",
    "updated_at": "2016-12-06T07:06:36.000Z"
  }
}
```

***

## 创建收藏
```
POST /api/v1/collections
```
参数：
```
{
    "object_id": 1,
    "object_type": "Product",
    "owner_id": 1,
    "owner_type": "Customer"
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "object_type": "Product",
    "object_id": 16,
    "owner_type": "Customer",
    "owner_id": 4,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-06T07:06:36.000Z",
    "updated_at": "2016-12-06T07:06:36.000Z"
  }
}
```

***

## 修改收藏（暂不提供）
```
PUT /api/v1/cart/:id
```
参数：
```
{
    "cart": {
        "amount": "100000"
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "amount": 100000,
    "product_id": null,
    "remark": "",
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-05T11:02:43.000Z",
    "updated_at": "2016-12-05T11:11:27.000Z",
    "owner_id": 4,
    "owner_type": "Customer"
  }
}
```

***

## 删除收藏
```
DELETE /api/v1/collections/:id
```
参数：
```
id: account id
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "object_type": "Product",
    "object_id": 16,
    "owner_type": "Customer",
    "owner_id": 4,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-06T07:06:36.000Z",
    "updated_at": "2016-12-06T07:06:36.000Z"
  }
}
```

***

