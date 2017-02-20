***

## 创建账户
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
                "is_default": true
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
    "id": 2120,
    "uuid": null,
    "store_id": null,
    "name": "苹果",
    "description": "脆甜",
    "detail": null,
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": "备注",
    "deleted_at": null,
    "created_at": "2017-02-09T21:40:53.000+08:00",
    "updated_at": "2017-02-09T21:40:53.000+08:00",
    "category_id": 1,
    "group_id": null,
    "unit": "斤",
    "amount": null
  }
}
```

***