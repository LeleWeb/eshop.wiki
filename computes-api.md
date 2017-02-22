## 创建计算
```
POST /api/v1/computes
```
参数：
备注：category取值 SINGLE_SETMEAL: 0， PERSONAL_SETMEAL: 1， TEAM_SETMEAL: 2 。
```
{
    "compute": {
        "category": 1,
        "params": {
            "money": 100,
            "number": 10
        }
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