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
        "total_price": 12,
        "owner_id": 1,
        "owner_type": "Customer",
        "remark": "xxx",
        "property": 1,
        "subitems": [
            {
                "product_id": 2167,
                "price_id": 1,
                "amount": 10,
                "total_price": 12,
                "owner_id": 1,
                "owner_type": "Customer",
                "remark": "xxx",
                "property": 1
            },
            {
                "product_id": 2167,
                "price_id": 1,
                "amount": 10,
                "total_price": 12,
                "owner_id": 1,
                "owner_type": "Customer",
                "remark": "xxx",
                "property": 1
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
    "id": 107,
    "product_id": 2167,
    "amount": 10,
    "remark": "xxx",
    "deleted_at": null,
    "created_at": "2017-02-27T10:07:11.000+08:00",
    "updated_at": "2017-02-27T10:07:11.000+08:00",
    "owner_id": 1,
    "owner_type": "Customer",
    "price_id": 249,
    "total_price": 11,
    "is_deleted": false,
    "property": 1,
    "order_id": null,
    "parent_id": null,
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
      "property": 1,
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
      "prices": [],
      "compute_strategies": []
    },
    "price": {
      "id": 249,
      "product_id": 2209,
      "price": 1,
      "real_price": 1,
      "unit": 4,
      "is_default": false,
      "remark": null,
      "created_at": "2017-02-26T23:48:33.000+08:00",
      "updated_at": "2017-02-26T23:48:33.000+08:00",
      "display_quantity": 20,
      "display_unit": 2,
      "is_deleted": false,
      "deleted_at": null
    },
    "subitems": [
      {
        "id": 108,
        "product_id": 2168,
        "amount": 20,
        "remark": "xxx",
        "deleted_at": null,
        "created_at": "2017-02-27T10:07:11.000+08:00",
        "updated_at": "2017-02-27T10:07:11.000+08:00",
        "owner_id": 1,
        "owner_type": "Customer",
        "price_id": 249,
        "total_price": 22,
        "is_deleted": false,
        "property": 1,
        "order_id": null,
        "parent_id": 107,
        "product": {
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
          "property": 1,
          "is_deleted": true,
          "remark": "",
          "deleted_at": "2017-02-23T16:53:59.000+08:00",
          "created_at": "2017-02-20T19:57:55.000+08:00",
          "updated_at": "2017-02-23T16:53:59.000+08:00",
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
          "prices": [],
          "compute_strategies": []
        },
        "price": {
          "id": 249,
          "product_id": 2209,
          "price": 1,
          "real_price": 1,
          "unit": 4,
          "is_default": false,
          "remark": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "display_quantity": 20,
          "display_unit": 2,
          "is_deleted": false,
          "deleted_at": null
        },
        "subitems": []
      },
      {
        "id": 109,
        "product_id": 2169,
        "amount": 33,
        "remark": "xxx",
        "deleted_at": null,
        "created_at": "2017-02-27T10:07:11.000+08:00",
        "updated_at": "2017-02-27T10:07:11.000+08:00",
        "owner_id": 1,
        "owner_type": "Customer",
        "price_id": 249,
        "total_price": 33,
        "is_deleted": false,
        "property": 1,
        "order_id": null,
        "parent_id": 107,
        "product": {
          "id": 2169,
          "uuid": null,
          "store_id": null,
          "name": "繁花·混合鲜花月套餐",
          "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
          "detail": null,
          "stock": 1000,
          "price": null,
          "real_price": null,
          "status": null,
          "property": 1,
          "is_deleted": true,
          "remark": null,
          "deleted_at": "2017-02-22T20:26:38.000+08:00",
          "created_at": "2017-02-22T00:22:19.000+08:00",
          "updated_at": "2017-02-22T20:26:38.000+08:00",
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
          "prices": [],
          "compute_strategies": []
        },
        "price": {
          "id": 249,
          "product_id": 2209,
          "price": 1,
          "real_price": 1,
          "unit": 4,
          "is_default": false,
          "remark": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "display_quantity": 20,
          "display_unit": 2,
          "is_deleted": false,
          "deleted_at": null
        },
        "subitems": []
      }
    ]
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

