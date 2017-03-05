# panic_buying api
## 查询指定用户的所有购物车
```
GET /api/v1/panic_buyings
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
    "total_count": 3,
    "panic_buyings": [
      {
        "id": 1,
        "begin_time": "2017-03-04T22:31:00.000+08:00",
        "end_time": "2017-03-04T22:31:00.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "created_at": "2017-03-04T22:39:24.000+08:00",
        "updated_at": "2017-03-04T22:39:24.000+08:00",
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
      },
      {
        "id": 2,
        "begin_time": "2017-03-04T22:31:00.000+08:00",
        "end_time": "2017-03-04T22:31:00.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "created_at": "2017-03-04T22:41:20.000+08:00",
        "updated_at": "2017-03-04T22:41:20.000+08:00",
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
      },
      {
        "id": 3,
        "begin_time": "2017-03-08T22:31:00.000+08:00",
        "end_time": "2017-03-08T22:31:00.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "created_at": "2017-03-04T22:47:25.000+08:00",
        "updated_at": "2017-03-04T22:53:42.000+08:00",
        "products": [
          {
            "id": 2236,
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
            "is_deleted": true,
            "remark": "",
            "deleted_at": "2017-03-04T20:14:50.000+08:00",
            "created_at": "2017-03-04T19:52:27.000+08:00",
            "updated_at": "2017-03-04T20:14:50.000+08:00",
            "category_id": 1,
            "group_id": null,
            "unit": null,
            "amount": null,
            "prices": [
              {
                "id": 269,
                "product_id": 2236,
                "price": 111,
                "real_price": 111,
                "unit": 1,
                "is_default": true,
                "remark": null,
                "created_at": "2017-03-04T20:08:24.000+08:00",
                "updated_at": "2017-03-04T20:14:51.000+08:00",
                "display_quantity": 2,
                "display_unit": 0,
                "is_deleted": true,
                "deleted_at": "2017-03-04T20:14:51.000+08:00"
              },
              {
                "id": 270,
                "product_id": 2236,
                "price": 222,
                "real_price": 222,
                "unit": 2,
                "is_default": false,
                "remark": null,
                "created_at": "2017-03-04T20:08:24.000+08:00",
                "updated_at": "2017-03-04T20:14:51.000+08:00",
                "display_quantity": 2,
                "display_unit": 0,
                "is_deleted": true,
                "deleted_at": "2017-03-04T20:14:51.000+08:00"
              }
            ],
            "compute_strategies": [
              {
                "id": 141,
                "product_id": 2236,
                "classify": 2,
                "average_quantity": 333,
                "average_unit": 1,
                "remark": 0,
                "is_deleted": true,
                "deleted_at": "2017-03-04T20:14:51.000+08:00",
                "created_at": "2017-03-04T20:08:24.000+08:00",
                "updated_at": "2017-03-04T20:14:51.000+08:00"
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
          }
        ]
      }
    ]
  }
}
```

***
## 查询单个商品团购
```
GET /api/v1/panic_buyings/:id
```
参数：
```

```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 3,
    "begin_time": "2017-03-08T22:31:00.000+08:00",
    "end_time": "2017-03-08T22:31:00.000+08:00",
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-03-04T22:47:25.000+08:00",
    "updated_at": "2017-03-04T22:53:42.000+08:00",
    "products": [
      {
        "id": 2236,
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
        "is_deleted": true,
        "remark": "",
        "deleted_at": "2017-03-04T20:14:50.000+08:00",
        "created_at": "2017-03-04T19:52:27.000+08:00",
        "updated_at": "2017-03-04T20:14:50.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 269,
            "product_id": 2236,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00"
          },
          {
            "id": 270,
            "product_id": 2236,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00"
          }
        ],
        "compute_strategies": [
          {
            "id": 141,
            "product_id": 2236,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00",
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00"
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
      }
    ]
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

## 修改商品团购数据
```
PUT /api/v1/panic_buyings/:id
```
参数：
```
{
    "panic_buying": {
        "begin_time": "2017-03-08 22:31",
        "end_time": "2017-03-08 22:31",
        "product_ids": [
            2236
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
    "begin_time": "2017-03-08T22:31:00.000+08:00",
    "end_time": "2017-03-08T22:31:00.000+08:00",
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-03-04T22:47:25.000+08:00",
    "updated_at": "2017-03-04T22:53:42.000+08:00",
    "products": [
      {
        "id": 2236,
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
        "is_deleted": true,
        "remark": "",
        "deleted_at": "2017-03-04T20:14:50.000+08:00",
        "created_at": "2017-03-04T19:52:27.000+08:00",
        "updated_at": "2017-03-04T20:14:50.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 269,
            "product_id": 2236,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00"
          },
          {
            "id": 270,
            "product_id": 2236,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00"
          }
        ],
        "compute_strategies": [
          {
            "id": 141,
            "product_id": 2236,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": true,
            "deleted_at": "2017-03-04T20:14:51.000+08:00",
            "created_at": "2017-03-04T20:08:24.000+08:00",
            "updated_at": "2017-03-04T20:14:51.000+08:00"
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
      }
    ]
  }
}
```

***

## 删除购物车项
```
DELETE /api/v1/panic_buyings/:id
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

