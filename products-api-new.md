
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
        "property": 1,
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
        ],
        "group_buying": {
            "target_amount": 100.2,
            "begin_time": "2017-03-04 16:51:00",
            "end_time": "2017-03-08 16:51:00",
            "limit_min": 1.0,
            "limit_max": 2.0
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

## 批量查询商品接口
```
GET /api/v1/accounts/:account_id/stores/:store_id/products
```
参数：
```
按照商品属性查询：GET /api/v1/accounts/:account_id/stores/:store_id/products?property=1
按照商品分类查询：GET /api/v1/accounts/:account_id/stores/:store_id/products?category=2
分页请求参数： GET /api/v1/accounts/:account_id/stores/:store_id/products?page=1&per_page=50   

实例： GET /api/v1/accounts/:account_id/stores/:store_id/products?property=1&category=1&page=1&per_page=10  
```
响应：
```

```

***

## 首页所有数据查询接口
```
GET /api/v1/accounts/:account_id/stores/:store_id/products?tpye=home&customer=1
```
参数：
```
无
```
响应：
```
{
  "adverts": [
    {
      "advert": {
        "id": 21,
        "store_id": null,
        "title": "秒杀单品",
        "description": "美味可口苹果",
        "status": 1,
        "category": 1,
        "remark": null,
        "created_at": "2017-02-25T22:22:01.000+08:00",
        "updated_at": "2017-02-25T22:22:13.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "products": [],
        "pictures": [
          {
            "id": 347,
            "image_id": 192,
            "document": {
              "url": "/uploads/document/document/347/575cbe41Na48c2306.jpg"
            },
            "created_at": "2017-02-25T22:22:02.000+08:00",
            "updated_at": "2017-02-25T22:22:02.000+08:00"
          }
        ]
      },
      "products": [
        {
          "id": 2196,
          "uuid": null,
          "store_id": null,
          "name": "正宗陕西洛川红富士",
          "description": "【自营水果 】【洛川苹果 产地直采】【97%好评】自营团队深入洛川产区，甜——我们认为是必须的！",
          "detail": null,
          "stock": 100,
          "price": null,
          "real_price": null,
          "status": 1,
          "property": 1,
          "is_deleted": false,
          "remark": null,
          "deleted_at": null,
          "created_at": "2017-02-24T23:03:16.000+08:00",
          "updated_at": "2017-03-18T20:44:11.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 429,
              "product_id": 2196,
              "price": 5,
              "real_price": 3.5,
              "unit": 0,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-18T20:44:11.000+08:00",
              "updated_at": "2017-03-18T20:44:11.000+08:00",
              "display_quantity": 2,
              "display_unit": 2,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 235,
              "product_id": 2196,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-18T20:44:11.000+08:00",
              "updated_at": "2017-03-18T20:44:11.000+08:00"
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
            "1": [
              {
                "id": 177,
                "image_id": 115,
                "document": {
                  "url": "/uploads/document/document/177/58a15868N6b5c84a3.jpg"
                },
                "created_at": "2017-02-24T23:05:30.000+08:00",
                "updated_at": "2017-02-24T23:05:30.000+08:00"
              },
              {
                "id": 178,
                "image_id": 115,
                "document": {
                  "url": "/uploads/document/document/178/575cbe3fN3d5a9357.jpg"
                },
                "created_at": "2017-02-24T23:05:30.000+08:00",
                "updated_at": "2017-02-24T23:05:30.000+08:00"
              },
              {
                "id": 179,
                "image_id": 115,
                "document": {
                  "url": "/uploads/document/document/179/575cbe41N0e11320d.jpg"
                },
                "created_at": "2017-02-24T23:05:30.000+08:00",
                "updated_at": "2017-02-24T23:05:30.000+08:00"
              },
              {
                "id": 180,
                "image_id": 115,
                "document": {
                  "url": "/uploads/document/document/180/575cbe41N9fd89130.jpg"
                },
                "created_at": "2017-02-24T23:05:30.000+08:00",
                "updated_at": "2017-02-24T23:05:30.000+08:00"
              }
            ],
            "2": [
              {
                "id": 373,
                "image_id": 210,
                "document": {
                  "url": "/uploads/document/document/373/d7590a5167d6ef9b000ac9781c758d40ba00b0932fd69-83p7ai_fw658.jpg"
                },
                "created_at": "2017-03-17T20:57:15.000+08:00",
                "updated_at": "2017-03-17T20:57:15.000+08:00"
              }
            ],
            "3": [
              {
                "id": 181,
                "image_id": 116,
                "document": {
                  "url": "/uploads/document/document/181/578d8d2eN9094bed7.jpg"
                },
                "created_at": "2017-02-24T23:05:40.000+08:00",
                "updated_at": "2017-02-24T23:05:40.000+08:00"
              },
              {
                "id": 182,
                "image_id": 116,
                "document": {
                  "url": "/uploads/document/document/182/578d8d15Nbc11bf96.jpg"
                },
                "created_at": "2017-02-24T23:05:40.000+08:00",
                "updated_at": "2017-02-24T23:05:40.000+08:00"
              },
              {
                "id": 183,
                "image_id": 116,
                "document": {
                  "url": "/uploads/document/document/183/578d8d21N79b947bc.jpg"
                },
                "created_at": "2017-02-24T23:05:40.000+08:00",
                "updated_at": "2017-02-24T23:05:40.000+08:00"
              }
            ]
          },
          "is_collected": false
        }
      ]
    },
    {
      "advert": {
        "id": 28,
        "store_id": null,
        "title": "三八节首页轮播广告",
        "description": "广告描述",
        "status": 1,
        "category": 1,
        "remark": "xxx",
        "created_at": "2017-03-06T23:25:09.000+08:00",
        "updated_at": "2017-03-08T22:24:28.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "products": [],
        "pictures": [
          {
            "id": 363,
            "image_id": 200,
            "document": {
              "url": "/uploads/document/document/363/Tulips.jpg"
            },
            "created_at": "2017-03-08T22:24:19.000+08:00",
            "updated_at": "2017-03-08T22:24:19.000+08:00"
          }
        ]
      },
      "products": [
        {
          "id": 2146,
          "uuid": null,
          "store_id": null,
          "name": "繁花·混合鲜花月套餐",
          "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
          "detail": null,
          "stock": 1000,
          "price": 159,
          "real_price": 172,
          "status": 1,
          "property": 1,
          "is_deleted": true,
          "remark": null,
          "deleted_at": null,
          "created_at": "2017-02-12T23:17:49.000+08:00",
          "updated_at": "2017-02-12T23:18:06.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": "斤",
          "amount": null,
          "prices": [],
          "compute_strategies": [],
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
            "2": [
              {
                "id": 111,
                "image_id": 77,
                "document": {
                  "url": "/uploads/document/document/111/1378060-364fb5899d9d784b.jpg"
                },
                "created_at": "2017-02-12T23:17:55.000+08:00",
                "updated_at": "2017-02-12T23:17:55.000+08:00"
              }
            ],
            "3": []
          },
          "is_collected": false
        }
      ]
    }
  ],
  "panic_buying": {
    "id": 10,
    "begin_time": "2017-03-01T06:30:00.000+08:00",
    "end_time": "2017-03-24T19:50:00.000+08:00",
    "is_deleted": false,
    "deleted_at": null,
    "created_at": "2017-03-05T22:29:18.000+08:00",
    "updated_at": "2017-03-17T21:32:46.000+08:00",
    "products": [
      {
        "id": 2247,
        "uuid": null,
        "store_id": null,
        "name": "灯塔",
        "description": "灯塔，灯塔",
        "detail": null,
        "stock": 100,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 4,
        "is_deleted": false,
        "remark": "",
        "deleted_at": null,
        "created_at": "2017-03-07T17:42:04.000+08:00",
        "updated_at": "2017-03-13T21:26:40.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 418,
            "product_id": 2247,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-13T21:26:40.000+08:00",
            "updated_at": "2017-03-13T21:26:40.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 419,
            "product_id": 2247,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-13T21:26:40.000+08:00",
            "updated_at": "2017-03-13T21:26:40.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 229,
            "product_id": 2247,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-13T21:26:40.000+08:00",
            "updated_at": "2017-03-13T21:26:40.000+08:00"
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
          "2": [
            {
              "id": 368,
              "image_id": 205,
              "document": {
                "url": "/uploads/document/document/368/Lighthouse.jpg"
              },
              "created_at": "2017-03-13T21:26:20.000+08:00",
              "updated_at": "2017-03-13T21:26:20.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false
      },
      {
        "id": 2248,
        "uuid": null,
        "store_id": null,
        "name": "洛川红富士",
        "description": "沙漠，精绝古城",
        "detail": null,
        "stock": 100,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 4,
        "is_deleted": false,
        "remark": "",
        "deleted_at": null,
        "created_at": "2017-03-08T09:59:39.000+08:00",
        "updated_at": "2017-03-13T21:28:01.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 422,
            "product_id": 2248,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-13T21:28:01.000+08:00",
            "updated_at": "2017-03-13T21:28:01.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 423,
            "product_id": 2248,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-13T21:28:01.000+08:00",
            "updated_at": "2017-03-13T21:28:01.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 231,
            "product_id": 2248,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-13T21:28:01.000+08:00",
            "updated_at": "2017-03-13T21:28:01.000+08:00"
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
          "2": [
            {
              "id": 369,
              "image_id": 206,
              "document": {
                "url": "/uploads/document/document/369/Desert.jpg"
              },
              "created_at": "2017-03-13T21:27:04.000+08:00",
              "updated_at": "2017-03-13T21:27:04.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false
      },
      {
        "id": 2249,
        "uuid": null,
        "store_id": null,
        "name": "考拉",
        "description": "憨厚老实，爱睡觉，慵懒。",
        "detail": null,
        "stock": 100,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 4,
        "is_deleted": false,
        "remark": "",
        "deleted_at": null,
        "created_at": "2017-03-08T10:05:43.000+08:00",
        "updated_at": "2017-03-13T21:25:29.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 412,
            "product_id": 2249,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-13T21:25:29.000+08:00",
            "updated_at": "2017-03-13T21:25:29.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 413,
            "product_id": 2249,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-13T21:25:29.000+08:00",
            "updated_at": "2017-03-13T21:25:29.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 226,
            "product_id": 2249,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-13T21:25:29.000+08:00",
            "updated_at": "2017-03-13T21:25:29.000+08:00"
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
          "2": [
            {
              "id": 367,
              "image_id": 204,
              "document": {
                "url": "/uploads/document/document/367/Koala.jpg"
              },
              "created_at": "2017-03-13T21:24:30.000+08:00",
              "updated_at": "2017-03-13T21:24:30.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false
      },
      {
        "id": 2250,
        "uuid": null,
        "store_id": null,
        "name": "南极企鹅",
        "description": "可爱，肥美",
        "detail": null,
        "stock": 100,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 4,
        "is_deleted": false,
        "remark": "",
        "deleted_at": null,
        "created_at": "2017-03-08T10:08:37.000+08:00",
        "updated_at": "2017-03-13T21:25:52.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 414,
            "product_id": 2250,
            "price": 111,
            "real_price": 111,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-13T21:25:52.000+08:00",
            "updated_at": "2017-03-13T21:25:52.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 415,
            "product_id": 2250,
            "price": 222,
            "real_price": 222,
            "unit": 2,
            "is_default": false,
            "remark": null,
            "created_at": "2017-03-13T21:25:52.000+08:00",
            "updated_at": "2017-03-13T21:25:52.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 227,
            "product_id": 2250,
            "classify": 2,
            "average_quantity": 333,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-13T21:25:52.000+08:00",
            "updated_at": "2017-03-13T21:25:52.000+08:00"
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
          "2": [
            {
              "id": 366,
              "image_id": 203,
              "document": {
                "url": "/uploads/document/document/366/Penguins.jpg"
              },
              "created_at": "2017-03-13T21:19:03.000+08:00",
              "updated_at": "2017-03-13T21:19:03.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false
      }
    ]
  },
  "team_setmeal": [
    {
      "id": 2246,
      "uuid": null,
      "store_id": null,
      "name": "洛川红富士",
      "description": "脆甜可口，不打蜡",
      "detail": null,
      "stock": 100,
      "price": null,
      "real_price": null,
      "status": 1,
      "property": 3,
      "is_deleted": false,
      "remark": "",
      "deleted_at": null,
      "created_at": "2017-03-07T17:40:02.000+08:00",
      "updated_at": "2017-03-13T22:42:45.000+08:00",
      "category_id": 1,
      "group_id": null,
      "unit": null,
      "amount": null,
      "prices": [
        {
          "id": 426,
          "product_id": 2246,
          "price": 111,
          "real_price": 111,
          "unit": 1,
          "is_default": true,
          "remark": null,
          "created_at": "2017-03-13T23:24:44.000+08:00",
          "updated_at": "2017-03-13T23:24:44.000+08:00",
          "display_quantity": 2,
          "display_unit": 0,
          "is_deleted": false,
          "deleted_at": null
        },
        {
          "id": 427,
          "product_id": 2246,
          "price": 222,
          "real_price": 222,
          "unit": 2,
          "is_default": false,
          "remark": null,
          "created_at": "2017-03-13T23:24:44.000+08:00",
          "updated_at": "2017-03-13T23:24:44.000+08:00",
          "display_quantity": 2,
          "display_unit": 0,
          "is_deleted": false,
          "deleted_at": null
        }
      ],
      "compute_strategies": [
        {
          "id": 233,
          "product_id": 2246,
          "classify": 2,
          "average_quantity": 333,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-03-13T23:24:44.000+08:00",
          "updated_at": "2017-03-13T23:24:44.000+08:00"
        }
      ],
      "group_buying": {
        "id": 44,
        "product_id": 2246,
        "current_number": 0,
        "completion_rate": 0,
        "target_amount": 444,
        "current_amount": 0,
        "begin_time": "2017-03-05T16:51:00.000+08:00",
        "end_time": "2017-03-08T16:16:51.000+08:00",
        "limit_min": 0,
        "limit_max": 9,
        "is_deleted": false,
        "deleted_at": null,
        "created_at": "2017-03-13T23:24:44.000+08:00",
        "updated_at": "2017-03-13T23:24:44.000+08:00"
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
        "1": [
          {
            "id": 371,
            "image_id": 208,
            "document": {
              "url": "/uploads/document/document/371/Penguins.jpg"
            },
            "created_at": "2017-03-13T23:24:43.000+08:00",
            "updated_at": "2017-03-13T23:24:43.000+08:00"
          }
        ],
        "2": [
          {
            "id": 370,
            "image_id": 207,
            "document": {
              "url": "/uploads/document/document/370/Tulips.jpg"
            },
            "created_at": "2017-03-13T23:24:29.000+08:00",
            "updated_at": "2017-03-13T23:24:29.000+08:00"
          }
        ],
        "3": [
          {
            "id": 372,
            "image_id": 209,
            "document": {
              "url": "/uploads/document/document/372/Lighthouse.jpg"
            },
            "created_at": "2017-03-13T23:24:43.000+08:00",
            "updated_at": "2017-03-13T23:24:43.000+08:00"
          }
        ]
      },
      "is_collected": false
    }
  ],
  "products": {
    "single_setmeal": [
      {
        "id": 2196,
        "uuid": null,
        "store_id": null,
        "name": "正宗陕西洛川红富士",
        "description": "【自营水果 】【洛川苹果 产地直采】【97%好评】自营团队深入洛川产区，甜——我们认为是必须的！",
        "detail": null,
        "stock": 100,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 1,
        "is_deleted": false,
        "remark": null,
        "deleted_at": null,
        "created_at": "2017-02-24T23:03:16.000+08:00",
        "updated_at": "2017-03-18T20:44:11.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 429,
            "product_id": 2196,
            "price": 5,
            "real_price": 3.5,
            "unit": 0,
            "is_default": true,
            "remark": null,
            "created_at": "2017-03-18T20:44:11.000+08:00",
            "updated_at": "2017-03-18T20:44:11.000+08:00",
            "display_quantity": 2,
            "display_unit": 2,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 235,
            "product_id": 2196,
            "classify": 2,
            "average_quantity": 1,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-03-18T20:44:11.000+08:00",
            "updated_at": "2017-03-18T20:44:11.000+08:00"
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
          "1": [
            {
              "id": 177,
              "image_id": 115,
              "document": {
                "url": "/uploads/document/document/177/58a15868N6b5c84a3.jpg"
              },
              "created_at": "2017-02-24T23:05:30.000+08:00",
              "updated_at": "2017-02-24T23:05:30.000+08:00"
            },
            {
              "id": 178,
              "image_id": 115,
              "document": {
                "url": "/uploads/document/document/178/575cbe3fN3d5a9357.jpg"
              },
              "created_at": "2017-02-24T23:05:30.000+08:00",
              "updated_at": "2017-02-24T23:05:30.000+08:00"
            },
            {
              "id": 179,
              "image_id": 115,
              "document": {
                "url": "/uploads/document/document/179/575cbe41N0e11320d.jpg"
              },
              "created_at": "2017-02-24T23:05:30.000+08:00",
              "updated_at": "2017-02-24T23:05:30.000+08:00"
            },
            {
              "id": 180,
              "image_id": 115,
              "document": {
                "url": "/uploads/document/document/180/575cbe41N9fd89130.jpg"
              },
              "created_at": "2017-02-24T23:05:30.000+08:00",
              "updated_at": "2017-02-24T23:05:30.000+08:00"
            }
          ],
          "2": [
            {
              "id": 373,
              "image_id": 210,
              "document": {
                "url": "/uploads/document/document/373/d7590a5167d6ef9b000ac9781c758d40ba00b0932fd69-83p7ai_fw658.jpg"
              },
              "created_at": "2017-03-17T20:57:15.000+08:00",
              "updated_at": "2017-03-17T20:57:15.000+08:00"
            }
          ],
          "3": [
            {
              "id": 181,
              "image_id": 116,
              "document": {
                "url": "/uploads/document/document/181/578d8d2eN9094bed7.jpg"
              },
              "created_at": "2017-02-24T23:05:40.000+08:00",
              "updated_at": "2017-02-24T23:05:40.000+08:00"
            },
            {
              "id": 182,
              "image_id": 116,
              "document": {
                "url": "/uploads/document/document/182/578d8d15Nbc11bf96.jpg"
              },
              "created_at": "2017-02-24T23:05:40.000+08:00",
              "updated_at": "2017-02-24T23:05:40.000+08:00"
            },
            {
              "id": 183,
              "image_id": 116,
              "document": {
                "url": "/uploads/document/document/183/578d8d21N79b947bc.jpg"
              },
              "created_at": "2017-02-24T23:05:40.000+08:00",
              "updated_at": "2017-02-24T23:05:40.000+08:00"
            }
          ]
        },
        "is_collected": false
      }
    ],
    "personal_setmeal": [
      {
        "id": 2225,
        "uuid": null,
        "store_id": null,
        "name": "个人水果混搭",
        "description": "个人水果混搭",
        "detail": null,
        "stock": 222,
        "price": null,
        "real_price": null,
        "status": 1,
        "property": 1,
        "is_deleted": false,
        "remark": null,
        "deleted_at": null,
        "created_at": "2017-02-25T22:25:03.000+08:00",
        "updated_at": "2017-02-25T22:31:32.000+08:00",
        "category_id": 2,
        "group_id": null,
        "unit": null,
        "amount": null,
        "prices": [
          {
            "id": 176,
            "product_id": 2225,
            "price": 5,
            "real_price": 3,
            "unit": 1,
            "is_default": true,
            "remark": null,
            "created_at": "2017-02-25T22:31:32.000+08:00",
            "updated_at": "2017-02-25T22:31:32.000+08:00",
            "display_quantity": 0.5,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 177,
            "product_id": 2225,
            "price": 8,
            "real_price": 5,
            "unit": 1,
            "is_default": false,
            "remark": null,
            "created_at": "2017-02-25T22:31:32.000+08:00",
            "updated_at": "2017-02-25T22:31:32.000+08:00",
            "display_quantity": 1,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          },
          {
            "id": 178,
            "product_id": 2225,
            "price": 10,
            "real_price": 8,
            "unit": 1,
            "is_default": false,
            "remark": null,
            "created_at": "2017-02-25T22:31:32.000+08:00",
            "updated_at": "2017-02-25T22:31:32.000+08:00",
            "display_quantity": 2,
            "display_unit": 0,
            "is_deleted": false,
            "deleted_at": null
          }
        ],
        "compute_strategies": [
          {
            "id": 107,
            "product_id": 2225,
            "classify": 2,
            "average_quantity": 1,
            "average_unit": 1,
            "remark": 0,
            "is_deleted": null,
            "deleted_at": null,
            "created_at": "2017-02-25T22:31:32.000+08:00",
            "updated_at": "2017-02-25T22:31:32.000+08:00"
          }
        ],
        "group_buying": null,
        "categories": [
          {
            "id": 2,
            "name": "首页",
            "parent_id": 1,
            "lft": 13,
            "rgt": 14,
            "depth": 0,
            "children_count": 0,
            "created_at": "2016-12-23T14:52:30.000+08:00",
            "updated_at": "2017-01-02T22:21:34.000+08:00"
          }
        ],
        "pictures": {
          "1": [
            {
              "id": 348,
              "image_id": 193,
              "document": {
                "url": "/uploads/document/document/348/TB2.IPvdduO.eBjSZFCXXXULFXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:37.000+08:00",
              "updated_at": "2017-02-25T22:26:37.000+08:00"
            },
            {
              "id": 349,
              "image_id": 193,
              "document": {
                "url": "/uploads/document/document/349/TB2g8PAdk5M.eBjSZFrXXXPgVXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:37.000+08:00",
              "updated_at": "2017-02-25T22:26:37.000+08:00"
            },
            {
              "id": 350,
              "image_id": 193,
              "document": {
                "url": "/uploads/document/document/350/TB2GrnudfOM.eBjSZFqXXculVXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:37.000+08:00",
              "updated_at": "2017-02-25T22:26:37.000+08:00"
            }
          ],
          "2": [
            {
              "id": 354,
              "image_id": 195,
              "document": {
                "url": "/uploads/document/document/354/TB2GrnudfOM.eBjSZFqXXculVXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:27:08.000+08:00",
              "updated_at": "2017-02-25T22:27:08.000+08:00"
            }
          ],
          "3": [
            {
              "id": 351,
              "image_id": 194,
              "document": {
                "url": "/uploads/document/document/351/TB2.IPvdduO.eBjSZFCXXXULFXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:42.000+08:00",
              "updated_at": "2017-02-25T22:26:42.000+08:00"
            },
            {
              "id": 352,
              "image_id": 194,
              "document": {
                "url": "/uploads/document/document/352/TB2g8PAdk5M.eBjSZFrXXXPgVXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:42.000+08:00",
              "updated_at": "2017-02-25T22:26:42.000+08:00"
            },
            {
              "id": 353,
              "image_id": 194,
              "document": {
                "url": "/uploads/document/document/353/TB2GrnudfOM.eBjSZFqXXculVXa___2026242341.jpg"
              },
              "created_at": "2017-02-25T22:26:42.000+08:00",
              "updated_at": "2017-02-25T22:26:42.000+08:00"
            }
          ]
        },
        "is_collected": false
      }
    ],
    "group_buyings": []
  },
  "customer_carts": {
    "total_count": 0,
    "carts": []
  }
}
```