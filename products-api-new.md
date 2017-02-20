
## 创建商品
```
POST /api/v1/accounts/:account_id/stores/:store_id/products
```
参数：
```
{
    "product": {
        "name": "洛川红富士",
        "description": "脆甜可口，不打蜡",
        "stock": 100,
        "status": 0,
        "remark": "",
        "category_id": 1,
        "prices": [
            {
                "price": 1,
                "real_price": 1,
                "unit": 1,
                "is_default": true,
                "display_quantity": 2,
                "display_unit": "斤/个/份/盒/箱"
            },
            {
                "price": 2,
                "real_price": 2,
                "unit": 2,
                "is_default": false,
                "display_quantity": 2,
                "display_unit": "斤/个/份/盒/箱"
            }
        ]
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2166,
    "uuid": null,
    "store_id": null,
    "name": "洛川红富士",
    "description": "脆甜可口，不打蜡",
    "detail": null,
    "stock": 100,
    "price": null,
    "real_price": null,
    "status": 0,
    "property": null,
    "is_deleted": false,
    "remark": "",
    "deleted_at": null,
    "created_at": "2017-02-20T15:18:48.000+08:00",
    "updated_at": "2017-02-20T15:18:48.000+08:00",
    "category_id": 1,
    "group_id": null,
    "unit": null,
    "amount": null,
    "prices": [
      {
        "id": 9,
        "product_id": 2166,
        "price": 1,
        "real_price": 1,
        "unit": 1,
        "is_default": true,
        "remark": null,
        "created_at": "2017-02-20T15:18:48.000+08:00",
        "updated_at": "2017-02-20T15:18:48.000+08:00"
      },
      {
        "id": 10,
        "product_id": 2166,
        "price": 2,
        "real_price": 2,
        "unit": 2,
        "is_default": false,
        "remark": null,
        "created_at": "2017-02-20T15:18:48.000+08:00",
        "updated_at": "2017-02-20T15:18:48.000+08:00"
      }
    ]
  }
}
```

***

## 修改商品信息
```
PUT /api/v1/accounts/:account_id/stores/:store_id/products/:id
```
参数：
```
{
    "product": {
        "name": "洛川红富士3333",
        "description": "脆甜可口，不打蜡333",
        "stock": 1002,
        "status": 0,
        "remark": "22",
        "category_id": 1,
        "prices": [
            {
                "price": 3,
                "real_price": 3,
                "unit": 3,
                "is_default": true
            },
            {
                "price": 4,
                "real_price": 4,
                "unit": 4,
                "is_default": false
            }
        ]
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2167,
    "name": "洛川红富士3333",
    "description": "脆甜可口，不打蜡333",
    "stock": 1002,
    "status": 0,
    "category_id": 1,
    "remark": "22",
    "uuid": null,
    "store_id": null,
    "detail": null,
    "price": null,
    "real_price": null,
    "property": null,
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-02-20T15:50:46.000+08:00",
    "updated_at": "2017-02-20T16:03:32.000+08:00",
    "group_id": null,
    "unit": null,
    "amount": null,
    "prices": [
      {
        "id": 13,
        "product_id": 2167,
        "price": 3,
        "real_price": 3,
        "unit": 3,
        "is_default": true,
        "remark": null,
        "created_at": "2017-02-20T16:03:32.000+08:00",
        "updated_at": "2017-02-20T16:03:32.000+08:00"
      },
      {
        "id": 14,
        "product_id": 2167,
        "price": 4,
        "real_price": 4,
        "unit": 4,
        "is_default": false,
        "remark": null,
        "created_at": "2017-02-20T16:03:32.000+08:00",
        "updated_at": "2017-02-20T16:03:32.000+08:00"
      }
    ]
  }
}
```

***