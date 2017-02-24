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
  "data": {
    "total_count": 1,
    "carts": [
      {
        "id": 91,
        "product_id": 2167,
        "amount": 11,
        "remark": "xxx",
        "deleted_at": null,
        "created_at": "2017-02-24T18:05:24.000+08:00",
        "updated_at": "2017-02-24T19:00:51.000+08:00",
        "owner_id": 1,
        "owner_type": "Customer",
        "price_id": 1,
        "total_price": 12,
        "is_deleted": false,
        "property": 0,
        "product": {
          "id": 2167,
          "uuid": null,
          "store_id": null,
          "name": "洛川红富士3333",
          "description": "脆甜可口，不打蜡333",
          "detail": null,
          "stock": 1002,
          "price": null,
          "real_price": null,
          "status": 0,
          "property": null,
          "is_deleted": true,
          "remark": "22",
          "deleted_at": "2017-02-23T23:20:42.000+08:00",
          "created_at": "2017-02-20T15:50:46.000+08:00",
          "updated_at": "2017-02-23T23:20:42.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "categories": [
            {
              "id": 1,
              "name": "环球捕手",
              "parent_id": 1,
              "lft": 1,
              "rgt": 12,
              "depth": 0,
              "children_count": 0,
              "created_at": "2016-12-23T14:50:36.000+08:00",
              "updated_at": "2017-01-02T22:21:34.000+08:00"
            }
          ],
          "pictures": {
            "1": [],
            "2": [],
            "3": []
          },
          "is_collected": false,
          "prices": [
            {
              "id": 21,
              "product_id": 2167,
              "price": 55555,
              "real_price": 3,
              "unit": 3,
              "is_default": true,
              "remark": null,
              "created_at": "2017-02-23T15:32:05.000+08:00",
              "updated_at": "2017-02-23T15:32:05.000+08:00",
              "display_quantity": null,
              "display_unit": null
            },
            {
              "id": 22,
              "product_id": 2167,
              "price": 4,
              "real_price": 4,
              "unit": 4,
              "is_default": false,
              "remark": null,
              "created_at": "2017-02-23T15:32:05.000+08:00",
              "updated_at": "2017-02-23T15:32:05.000+08:00",
              "display_quantity": null,
              "display_unit": null
            }
          ],
          "compute_strategies": []
        },
        "price": {
          "id": 1,
          "product_id": 2157,
          "price": null,
          "real_price": null,
          "unit": null,
          "is_default": null,
          "remark": null,
          "created_at": "2017-02-20T14:46:49.000+08:00",
          "updated_at": "2017-02-20T14:46:49.000+08:00",
          "display_quantity": null,
          "display_unit": null
        }
      }
    ]
  }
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
    "id": 91,
    "product_id": 2167,
    "amount": 11,
    "remark": "xxx",
    "deleted_at": null,
    "created_at": "2017-02-24T18:05:24.000+08:00",
    "updated_at": "2017-02-24T19:00:51.000+08:00",
    "owner_id": 1,
    "owner_type": "Customer",
    "price_id": 1,
    "total_price": 12,
    "is_deleted": false,
    "property": 0,
    "product": {
      "id": 2167,
      "uuid": null,
      "store_id": null,
      "name": "洛川红富士3333",
      "description": "脆甜可口，不打蜡333",
      "detail": null,
      "stock": 1002,
      "price": null,
      "real_price": null,
      "status": 0,
      "property": null,
      "is_deleted": true,
      "remark": "22",
      "deleted_at": "2017-02-23T23:20:42.000+08:00",
      "created_at": "2017-02-20T15:50:46.000+08:00",
      "updated_at": "2017-02-23T23:20:42.000+08:00",
      "category_id": 1,
      "group_id": null,
      "unit": null,
      "amount": null,
      "categories": [
        {
          "id": 1,
          "name": "环球捕手",
          "parent_id": 1,
          "lft": 1,
          "rgt": 12,
          "depth": 0,
          "children_count": 0,
          "created_at": "2016-12-23T14:50:36.000+08:00",
          "updated_at": "2017-01-02T22:21:34.000+08:00"
        }
      ],
      "pictures": {
        "1": [],
        "2": [],
        "3": []
      },
      "is_collected": false,
      "prices": [
        {
          "id": 21,
          "product_id": 2167,
          "price": 55555,
          "real_price": 3,
          "unit": 3,
          "is_default": true,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        },
        {
          "id": 22,
          "product_id": 2167,
          "price": 4,
          "real_price": 4,
          "unit": 4,
          "is_default": false,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        }
      ],
      "compute_strategies": []
    },
    "price": {
      "id": 1,
      "product_id": 2157,
      "price": null,
      "real_price": null,
      "unit": null,
      "is_default": null,
      "remark": null,
      "created_at": "2017-02-20T14:46:49.000+08:00",
      "updated_at": "2017-02-20T14:46:49.000+08:00",
      "display_quantity": null,
      "display_unit": null
    }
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
        "product_id": 2167,
        "price_id": 1,
        "amount": 10,
        "total_price": 12.0,
        "owner_id": 1,
        "owner_type": "Customer",
        "remark": "xxx",
        "property": 1
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "owner_id": 1,
    "amount": 11,
    "id": 91,
    "product_id": 2167,
    "remark": "xxx",
    "deleted_at": null,
    "created_at": "2017-02-24T18:05:24.000+08:00",
    "updated_at": "2017-02-24T19:00:51.000+08:00",
    "owner_type": "Customer",
    "price_id": 1,
    "total_price": 12,
    "is_deleted": false,
    "property": 0,
    "product": {
      "id": 2167,
      "uuid": null,
      "store_id": null,
      "name": "洛川红富士3333",
      "description": "脆甜可口，不打蜡333",
      "detail": null,
      "stock": 1002,
      "price": null,
      "real_price": null,
      "status": 0,
      "property": null,
      "is_deleted": true,
      "remark": "22",
      "deleted_at": "2017-02-23T23:20:42.000+08:00",
      "created_at": "2017-02-20T15:50:46.000+08:00",
      "updated_at": "2017-02-23T23:20:42.000+08:00",
      "category_id": 1,
      "group_id": null,
      "unit": null,
      "amount": null,
      "categories": [
        {
          "id": 1,
          "name": "环球捕手",
          "parent_id": 1,
          "lft": 1,
          "rgt": 12,
          "depth": 0,
          "children_count": 0,
          "created_at": "2016-12-23T14:50:36.000+08:00",
          "updated_at": "2017-01-02T22:21:34.000+08:00"
        }
      ],
      "pictures": {
        "1": [],
        "2": [],
        "3": []
      },
      "is_collected": false,
      "prices": [
        {
          "id": 21,
          "product_id": 2167,
          "price": 55555,
          "real_price": 3,
          "unit": 3,
          "is_default": true,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        },
        {
          "id": 22,
          "product_id": 2167,
          "price": 4,
          "real_price": 4,
          "unit": 4,
          "is_default": false,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        }
      ],
      "compute_strategies": []
    },
    "price": {
      "id": 1,
      "product_id": 2157,
      "price": null,
      "real_price": null,
      "unit": null,
      "is_default": null,
      "remark": null,
      "created_at": "2017-02-20T14:46:49.000+08:00",
      "updated_at": "2017-02-20T14:46:49.000+08:00",
      "display_quantity": null,
      "display_unit": null
    }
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
        "amount": 10,
        "total_price": 12.0
    }
}
备注：只支持修改数量和总金额。  
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "owner_id": 1,
    "amount": 11,
    "id": 91,
    "product_id": 2167,
    "remark": "xxx",
    "deleted_at": null,
    "created_at": "2017-02-24T18:05:24.000+08:00",
    "updated_at": "2017-02-24T19:00:51.000+08:00",
    "owner_type": "Customer",
    "price_id": 1,
    "total_price": 12,
    "is_deleted": false,
    "property": 0,
    "product": {
      "id": 2167,
      "uuid": null,
      "store_id": null,
      "name": "洛川红富士3333",
      "description": "脆甜可口，不打蜡333",
      "detail": null,
      "stock": 1002,
      "price": null,
      "real_price": null,
      "status": 0,
      "property": null,
      "is_deleted": true,
      "remark": "22",
      "deleted_at": "2017-02-23T23:20:42.000+08:00",
      "created_at": "2017-02-20T15:50:46.000+08:00",
      "updated_at": "2017-02-23T23:20:42.000+08:00",
      "category_id": 1,
      "group_id": null,
      "unit": null,
      "amount": null,
      "categories": [
        {
          "id": 1,
          "name": "环球捕手",
          "parent_id": 1,
          "lft": 1,
          "rgt": 12,
          "depth": 0,
          "children_count": 0,
          "created_at": "2016-12-23T14:50:36.000+08:00",
          "updated_at": "2017-01-02T22:21:34.000+08:00"
        }
      ],
      "pictures": {
        "1": [],
        "2": [],
        "3": []
      },
      "is_collected": false,
      "prices": [
        {
          "id": 21,
          "product_id": 2167,
          "price": 55555,
          "real_price": 3,
          "unit": 3,
          "is_default": true,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        },
        {
          "id": 22,
          "product_id": 2167,
          "price": 4,
          "real_price": 4,
          "unit": 4,
          "is_default": false,
          "remark": null,
          "created_at": "2017-02-23T15:32:05.000+08:00",
          "updated_at": "2017-02-23T15:32:05.000+08:00",
          "display_quantity": null,
          "display_unit": null
        }
      ],
      "compute_strategies": []
    },
    "price": {
      "id": 1,
      "product_id": 2157,
      "price": null,
      "real_price": null,
      "unit": null,
      "is_default": null,
      "remark": null,
      "created_at": "2017-02-20T14:46:49.000+08:00",
      "updated_at": "2017-02-20T14:46:49.000+08:00",
      "display_quantity": null,
      "display_unit": null
    }
  }
}
```

***

## 删除购物车项
```
DELETE /api/v1/carts/:id
```
参数：
```
无
```
响应：
```
{
  "code": 0,
  "message": "successful"
}
```

***

