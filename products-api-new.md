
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
        ],
        "compute_strategies": [
            {
                "classify": 2,
                "average_quantity": 1,
                "average_unit": 1,
                "remark": "备注"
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
    "id": 2168,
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
    "created_at": "2017-02-20T19:57:55.000+08:00",
    "updated_at": "2017-02-20T19:57:55.000+08:00",
    "category_id": 1,
    "group_id": null,
    "unit": null,
    "amount": null,
    "prices": [
      {
        "id": 15,
        "product_id": 2168,
        "price": 1,
        "real_price": 1,
        "unit": 1,
        "is_default": true,
        "remark": null,
        "created_at": "2017-02-20T19:57:55.000+08:00",
        "updated_at": "2017-02-20T19:57:55.000+08:00",
        "display_quantity": 2,
        "display_unit": "斤/个/份/盒/箱"
      },
      {
        "id": 16,
        "product_id": 2168,
        "price": 2,
        "real_price": 2,
        "unit": 2,
        "is_default": false,
        "remark": null,
        "created_at": "2017-02-20T19:57:55.000+08:00",
        "updated_at": "2017-02-20T19:57:55.000+08:00",
        "display_quantity": 2,
        "display_unit": "斤/个/份/盒/箱"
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
    "id": 2167,
    "name": "洛川红富士",
    "description": "脆甜可口，不打蜡",
    "stock": 100,
    "status": 0,
    "category_id": 1,
    "remark": "",
    "uuid": null,
    "store_id": null,
    "detail": null,
    "price": null,
    "real_price": null,
    "property": null,
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-02-20T15:50:46.000+08:00",
    "updated_at": "2017-02-20T19:58:29.000+08:00",
    "group_id": null,
    "unit": null,
    "amount": null,
    "prices": [
      {
        "id": 17,
        "product_id": 2167,
        "price": 1,
        "real_price": 1,
        "unit": 1,
        "is_default": true,
        "remark": null,
        "created_at": "2017-02-20T19:58:29.000+08:00",
        "updated_at": "2017-02-20T19:58:29.000+08:00",
        "display_quantity": 2,
        "display_unit": "斤/个/份/盒/箱"
      },
      {
        "id": 18,
        "product_id": 2167,
        "price": 2,
        "real_price": 2,
        "unit": 2,
        "is_default": false,
        "remark": null,
        "created_at": "2017-02-20T19:58:29.000+08:00",
        "updated_at": "2017-02-20T19:58:29.000+08:00",
        "display_quantity": 2,
        "display_unit": "斤/个/份/盒/箱"
      }
    ]
  }
}
```

***