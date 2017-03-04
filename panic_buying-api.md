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

## 创建购限时抢购
```
POST /api/v1/panic_buyings
```
参数：
```
{
    "panic_buying": {
        "begin_time": "2017-03-04 22:31",
        "end_time": "2017-03-04 22:31",
        "product_ids": [
            2237,
            2238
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
    "id": 3,
    "begin_time": "2017-03-04T22:31:00.000+08:00",
    "end_time": "2017-03-04T22:31:00.000+08:00",
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-03-04T22:47:25.000+08:00",
    "updated_at": "2017-03-04T22:47:25.000+08:00",
    "products": [
      {
        "id": 2237,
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
        "created_at": "2017-03-04T20:40:53.000+08:00",
        "updated_at": "2017-03-04T20:40:53.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 271,
            "product_id": 2237,
            "price": 1,
            "real_price": 1,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-04T20:40:53.000+08:00",
            "updated_at": "2017-03-04T20:40:53.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 272,
            "product_id": 2237,
            "price": 2,
            "real_price": 2,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-04T20:40:53.000+08:00",
            "updated_at": "2017-03-04T20:40:53.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 142,
            "product_id": 2237,
            "classify": 2,
            "average_quantity": 1,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-04T20:40:53.000+08:00",
            "updated_at": "2017-03-04T20:40:53.000+08:00"
          }
        ],
        "group_buying": null,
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
        "is_collected": false
      },
      {
        "id": 2238,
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
        "created_at": "2017-03-04T20:45:11.000+08:00",
        "updated_at": "2017-03-04T20:45:11.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 273,
            "product_id": 2238,
            "price": 1,
            "real_price": 1,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-04T20:45:11.000+08:00",
            "updated_at": "2017-03-04T20:45:11.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 274,
            "product_id": 2238,
            "price": 2,
            "real_price": 2,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-04T20:45:11.000+08:00",
            "updated_at": "2017-03-04T20:45:11.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 143,
            "product_id": 2238,
            "classify": 2,
            "average_quantity": 1,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-04T20:45:11.000+08:00",
            "updated_at": "2017-03-04T20:45:11.000+08:00"
          }
        ],
        "group_buying": {
          "id": 1,
          "product_id": 2238,
          "current_number": 0,
          "completion_rate": 0,
          "target_amount": 100.2,
          "current_amount": 0,
          "begin_time": "2017-03-04T16:51:00.000+08:00",
          "end_time": null,
          "limit_min": 1,
          "limit_max": 2,
          "is_deleted": false,
          "deleted_at": null,
          "created_at": "2017-03-04T20:45:11.000+08:00",
          "updated_at": "2017-03-04T20:45:11.000+08:00"
        },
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
        "is_collected": false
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

