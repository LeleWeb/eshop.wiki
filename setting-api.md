
## 创建设置（目前只支持设置首页商品）
```
POST /api/v1/settings
```
参数：
```
{
    "setting": {
        "setting_type": 1,
        "data": [
            {
                "category": 1,
                "products": [
                    2265,
                    2266
                ]
            },
            {
                "category": 2,
                "products": [
                    2265,
                    2266
                ]
            }
        ]
    }
}
备注：setting_type为设置类型，1：首页商品设置
category：为商品类型，对应首页需要显示的分类呈现，取值定义同 product表的category字段；
```
响应：
```
{
    "code": 0,
    "message": "successful",
    "data": {
        "1": [
            {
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
                    "limit_min": 1,
                    "limit_max": 2
                }
            }
        ],
        "2": [
            {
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
                    "limit_min": 1,
                    "limit_max": 2
                }
            }
        ]
    }
}
```

***

## 修改广告信息
```
PUT /api/v1/adverts/:id
```
参数：
备注： product_ids为可选参数。  
```
{
    "advert": {
        "title": "三八节首页轮播广告",
        "description": "广告描述",
        "status": 1,
        "category": 1,
        "remark": "xxx",
        "product_ids": [
            1,
            2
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
    "id": 12,
    "title": "三八节首页轮播广告222333",
    "description": "广告描述222233333",
    "status": 2,
    "category": 2,
    "remark": "2222",
    "store_id": null,
    "created_at": "2017-02-21T14:57:15.000+08:00",
    "updated_at": "2017-02-21T14:57:56.000+08:00",
    "is_deleted": false,
    "deleted_at": null,
    "products": [
      {
        "id": 2148,
        "uuid": null,
        "store_id": null,
        "name": "繁花·混合鲜花月套餐",
        "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
        "detail": null,
        "stock": 1000,
        "price": 159,
        "real_price": 172,
        "status": null,
        "property": null,
        "is_deleted": true,
        "remark": null,
        "deleted_at": null,
        "created_at": "2017-02-12T23:18:59.000+08:00",
        "updated_at": "2017-02-12T23:22:51.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": "斤",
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
          "2": [
            {
              "id": 113,
              "image_id": 79,
              "document": {
                "url": "/uploads/document/document/113/1378060-364fb5899d9d784b.jpg"
              },
              "created_at": "2017-02-12T23:19:04.000+08:00",
              "updated_at": "2017-02-12T23:19:04.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false,
        "prices": []
      }
    ]
  }
}
```

***

## 删除广告（软删除）
```
DELETE /api/v1/adverts/:id
```
参数：
```
{
    "products_delete": true
}

```
响应：
```
{
  "code": 0,
  "message": "successful"
}
```

***

## 查询广告详情
```
GET /api/v1/adverts/:id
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
    "id": 8,
    "store_id": null,
    "title": "三八节首页轮播广告222333",
    "description": "广告描述222233333",
    "status": 2,
    "category": 2,
    "remark": "2222",
    "created_at": "2017-02-20T20:52:50.000+08:00",
    "updated_at": "2017-02-21T13:57:37.000+08:00",
    "is_deleted": true,
    "deleted_at": "2017-02-21T13:57:37.000+08:00",
    "products": [
      {
        "id": 2148,
        "uuid": null,
        "store_id": null,
        "name": "繁花·混合鲜花月套餐",
        "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
        "detail": null,
        "stock": 1000,
        "price": 159,
        "real_price": 172,
        "status": null,
        "property": null,
        "is_deleted": true,
        "remark": null,
        "deleted_at": null,
        "created_at": "2017-02-12T23:18:59.000+08:00",
        "updated_at": "2017-02-12T23:22:51.000+08:00",
        "category_id": 1,
        "group_id": null,
        "unit": "斤",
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
          "2": [
            {
              "id": 113,
              "image_id": 79,
              "document": {
                "url": "/uploads/document/document/113/1378060-364fb5899d9d784b.jpg"
              },
              "created_at": "2017-02-12T23:19:04.000+08:00",
              "updated_at": "2017-02-12T23:19:04.000+08:00"
            }
          ],
          "3": []
        },
        "is_collected": false,
        "prices": []
      }
    ]
  }
}
```

***

## 查询广告列表
```
GET /api/v1/adverts
```
参数：
```
按照广告关联的产品：GET /api/v1/adverts?product=xxx
按照广告分类：GET /api/v1/adverts?category=2
按照广告状态：GET /api/v1/adverts?status=xxx
分页请求参数： GET /api/v1/adverts?page=1&per_page=50   

实例： GET /api/v1/adverts?status=1&category=1&page=1&per_page=10  
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "total_count": 3,
    "adverts": [
      {
        "id": 6,
        "store_id": null,
        "title": "三八节首页轮播广告",
        "description": "广告描述",
        "status": 1,
        "category": 1,
        "remark": "xxx",
        "created_at": "2017-02-20T20:51:34.000+08:00",
        "updated_at": "2017-02-20T20:51:34.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
        "products": [
          {
            "id": 2144,
            "uuid": null,
            "store_id": null,
            "name": "繁花·混合鲜花月套餐",
            "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
            "detail": null,
            "stock": 1000,
            "price": 159,
            "real_price": 172,
            "status": null,
            "property": null,
            "is_deleted": null,
            "remark": null,
            "deleted_at": null,
            "created_at": "2017-02-12T22:18:26.000+08:00",
            "updated_at": "2017-02-12T22:18:26.000+08:00",
            "category_id": 1,
            "group_id": null,
            "unit": "斤",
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
              "1": [
                {
                  "id": 93,
                  "image_id": 66,
                  "document": {
                    "url": "/uploads/document/document/93/1378060-275ef4fbd48dbef0.jpg"
                  },
                  "created_at": "2017-02-12T22:18:49.000+08:00",
                  "updated_at": "2017-02-12T22:18:49.000+08:00"
                }
              ],
              "2": [
                {
                  "id": 94,
                  "image_id": 67,
                  "document": {
                    "url": "/uploads/document/document/94/1378060-2a5b804101c90da2.jpg"
                  },
                  "created_at": "2017-02-12T22:19:14.000+08:00",
                  "updated_at": "2017-02-12T22:19:14.000+08:00"
                },
                {
                  "id": 95,
                  "image_id": 67,
                  "document": {
                    "url": "/uploads/document/document/95/1378060-275ef4fbd48dbef0.jpg"
                  },
                  "created_at": "2017-02-12T22:19:14.000+08:00",
                  "updated_at": "2017-02-12T22:19:14.000+08:00"
                }
              ],
              "3": [
                {
                  "id": 96,
                  "image_id": 68,
                  "document": {
                    "url": "/uploads/document/document/96/1378060-275ef4fbd48dbef0.jpg"
                  },
                  "created_at": "2017-02-12T22:19:56.000+08:00",
                  "updated_at": "2017-02-12T22:19:56.000+08:00"
                },
                {
                  "id": 97,
                  "image_id": 68,
                  "document": {
                    "url": "/uploads/document/document/97/1378060-364fb5899d9d784b.jpg"
                  },
                  "created_at": "2017-02-12T22:19:56.000+08:00",
                  "updated_at": "2017-02-12T22:19:56.000+08:00"
                }
              ]
            },
            "is_collected": false,
            "prices": []
          },
          {
            "id": 2145,
            "uuid": null,
            "store_id": null,
            "name": "繁花·混合鲜花月套餐",
            "description": "一周一花，每月4次，精选3-5种当季花材，品种随机",
            "detail": null,
            "stock": 1000,
            "price": 159,
            "real_price": 172,
            "status": null,
            "property": null,
            "is_deleted": true,
            "remark": null,
            "deleted_at": null,
            "created_at": "2017-02-12T22:55:05.000+08:00",
            "updated_at": "2017-02-12T23:15:43.000+08:00",
            "category_id": 1,
            "group_id": null,
            "unit": "斤",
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
              "1": [
                {
                  "id": 110,
                  "image_id": 76,
                  "document": {
                    "url": "/uploads/document/document/110/1378060-a5b41b0855ec0ce5.jpg"
                  },
                  "created_at": "2017-02-12T23:07:37.000+08:00",
                  "updated_at": "2017-02-12T23:07:37.000+08:00"
                }
              ],
              "2": [
                {
                  "id": 98,
                  "image_id": 69,
                  "document": {
                    "url": "/uploads/document/document/98/1378060-364fb5899d9d784b.jpg"
                  },
                  "created_at": "2017-02-12T22:55:19.000+08:00",
                  "updated_at": "2017-02-12T22:55:19.000+08:00"
                }
              ],
              "3": [
                {
                  "id": 109,
                  "image_id": 75,
                  "document": {
                    "url": "/uploads/document/document/109/1378060-364fb5899d9d784b.jpg"
                  },
                  "created_at": "2017-02-12T23:07:24.000+08:00",
                  "updated_at": "2017-02-12T23:07:24.000+08:00"
                }
              ]
            },
            "is_collected": false,
            "prices": []
          }
        ]
      },
      {
        "id": 9,
        "store_id": null,
        "title": "三八节首页轮播广告",
        "description": "广告描述",
        "status": 1,
        "category": 1,
        "remark": "xxx",
        "created_at": "2017-02-21T13:57:19.000+08:00",
        "updated_at": "2017-02-21T13:57:19.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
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
            "status": null,
            "property": null,
            "is_deleted": true,
            "remark": null,
            "deleted_at": null,
            "created_at": "2017-02-12T23:17:49.000+08:00",
            "updated_at": "2017-02-12T23:18:06.000+08:00",
            "category_id": 1,
            "group_id": null,
            "unit": "斤",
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
            "is_collected": false,
            "prices": []
          }
        ]
      },
      {
        "id": 10,
        "store_id": null,
        "title": "三八节首页轮播广告",
        "description": "广告描述",
        "status": 1,
        "category": 1,
        "remark": "xxx",
        "created_at": "2017-02-21T13:59:30.000+08:00",
        "updated_at": "2017-02-21T13:59:30.000+08:00",
        "is_deleted": false,
        "deleted_at": null,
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
            "status": null,
            "property": null,
            "is_deleted": true,
            "remark": null,
            "deleted_at": null,
            "created_at": "2017-02-12T23:17:49.000+08:00",
            "updated_at": "2017-02-12T23:18:06.000+08:00",
            "category_id": 1,
            "group_id": null,
            "unit": "斤",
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
            "is_collected": false,
            "prices": []
          }
        ]
      }
    ]
  }
}
```

***