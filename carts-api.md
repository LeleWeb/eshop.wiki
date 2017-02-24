# carts api
## 查询指定用户的所有购物车
```
GET /api/v1/carts?owner_type=Customer&owner_id=4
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
      "id": 2,
      "product_id": null,
      "amount": 100000,
      "remark": "",
      "is_deleted": null,
      "deleted_at": null,
      "created_at": "2016-12-05T11:02:43.000Z",
      "updated_at": "2016-12-05T11:11:27.000Z",
      "owner_id": 4,
      "owner_type": "Customer"
    }
  ]
}
```

***
## 查询单个购物车详情
```
GET /api/v1/carts/:id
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
    "id": 2,
    "product_id": null,
    "amount": 100000,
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

## 创建购物车
```
POST /api/v1/carts
```
参数：
```
{
    "cart": {
        "product_id": 1,
        "price_id": 1,
        "amount": "10",
        "total_price": "",
        "owner_id": 1,
        "owner_type": "Customer",
        "remark": "xxx"
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "cart": {
      "id": 10,
      "product_id": 16,
      "amount": 10,
      "remark": "",
      "is_deleted": null,
      "deleted_at": null,
      "created_at": "2016-12-07T01:48:19.000Z",
      "updated_at": "2016-12-07T01:48:19.000Z",
      "owner_id": 4,
      "owner_type": "Customer"
    },
    "cart_item_amount": 1
  }
}
```

***

## 修改购物车
```
PUT /api/v1/carts/:id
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

## 删除购物车
```
DELETE /api/v1/carts/:id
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
    "name": "小米666",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "remark": null,
    "uuid": null,
    "store_id": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-03T08:11:27.000Z",
    "category_id": null
  }
}
```

***

