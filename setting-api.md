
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

## 修改首页商品
```
PUT /api/v1/settings/:id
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
                    2264
                ]
            },
            {
                "category": 2,
                "products": [
                    2263
                ]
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
  "data": [
    {
      "id": 12,
      "setting_type": 1,
      "position": 1,
      "sort": 0,
      "is_deleted": false,
      "deleted_at": null,
      "products": [
        {
          "id": 2264,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T09:37:26.000+08:00",
          "updated_at": "2017-03-09T09:37:26.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 388,
              "product_id": 2264,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T09:37:26.000+08:00",
              "updated_at": "2017-03-09T09:37:26.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 389,
              "product_id": 2264,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T09:37:26.000+08:00",
              "updated_at": "2017-03-09T09:37:26.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 210,
              "product_id": 2264,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T09:37:26.000+08:00",
              "updated_at": "2017-03-09T09:37:26.000+08:00"
            }
          ],
          "group_buying": {
            "id": 35,
            "product_id": 2264,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T09:37:26.000+08:00",
            "updated_at": "2017-03-09T09:37:26.000+08:00"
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
      "id": 13,
      "setting_type": 1,
      "position": 2,
      "sort": 0,
      "is_deleted": false,
      "deleted_at": null,
      "products": [
        {
          "id": 2263,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T09:29:31.000+08:00",
          "updated_at": "2017-03-09T09:29:31.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 386,
              "product_id": 2263,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T09:29:31.000+08:00",
              "updated_at": "2017-03-09T09:29:31.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 387,
              "product_id": 2263,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T09:29:31.000+08:00",
              "updated_at": "2017-03-09T09:29:31.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 209,
              "product_id": 2263,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T09:29:31.000+08:00",
              "updated_at": "2017-03-09T09:29:31.000+08:00"
            }
          ],
          "group_buying": {
            "id": 34,
            "product_id": 2263,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T09:29:31.000+08:00",
            "updated_at": "2017-03-09T09:29:31.000+08:00"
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
  ]
}
```

***

## 删除首页商品设置（软删除）
```
DELETE /api/v1/settings/:id
```
参数：
```
{
  "setting_type": 1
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

## 查询首页商品设置列表
```
GET /api/v1/settings?setting_type=1
```
参数：
```
setting_type: 固定传1
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": [
    {
      "id": 14,
      "setting_type": 1,
      "position": 1,
      "sort": 0,
      "is_deleted": false,
      "deleted_at": null,
      "products": [
        {
          "id": 2265,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T11:13:15.000+08:00",
          "updated_at": "2017-03-09T11:13:15.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 390,
              "product_id": 2265,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 391,
              "product_id": 2265,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 211,
              "product_id": 2265,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00"
            }
          ],
          "group_buying": {
            "id": 36,
            "product_id": 2265,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T11:13:15.000+08:00",
            "updated_at": "2017-03-09T11:13:15.000+08:00"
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
        },
        {
          "id": 2266,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T11:19:45.000+08:00",
          "updated_at": "2017-03-09T11:19:45.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 392,
              "product_id": 2266,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 393,
              "product_id": 2266,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 212,
              "product_id": 2266,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00"
            }
          ],
          "group_buying": {
            "id": 37,
            "product_id": 2266,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T11:19:45.000+08:00",
            "updated_at": "2017-03-09T11:19:45.000+08:00"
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
      "id": 15,
      "setting_type": 1,
      "position": 2,
      "sort": 0,
      "is_deleted": false,
      "deleted_at": null,
      "products": [
        {
          "id": 2265,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T11:13:15.000+08:00",
          "updated_at": "2017-03-09T11:13:15.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 390,
              "product_id": 2265,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 391,
              "product_id": 2265,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 211,
              "product_id": 2265,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T11:13:15.000+08:00",
              "updated_at": "2017-03-09T11:13:15.000+08:00"
            }
          ],
          "group_buying": {
            "id": 36,
            "product_id": 2265,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T11:13:15.000+08:00",
            "updated_at": "2017-03-09T11:13:15.000+08:00"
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
        },
        {
          "id": 2266,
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
          "is_deleted": false,
          "remark": "",
          "deleted_at": null,
          "created_at": "2017-03-09T11:19:45.000+08:00",
          "updated_at": "2017-03-09T11:19:45.000+08:00",
          "category_id": 1,
          "group_id": null,
          "unit": null,
          "amount": null,
          "prices": [
            {
              "id": 392,
              "product_id": 2266,
              "price": 1,
              "real_price": 1,
              "unit": 1,
              "is_default": true,
              "remark": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            },
            {
              "id": 393,
              "product_id": 2266,
              "price": 2,
              "real_price": 2,
              "unit": 2,
              "is_default": false,
              "remark": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00",
              "display_quantity": 2,
              "display_unit": 0,
              "is_deleted": false,
              "deleted_at": null
            }
          ],
          "compute_strategies": [
            {
              "id": 212,
              "product_id": 2266,
              "classify": 2,
              "average_quantity": 1,
              "average_unit": 1,
              "remark": 0,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2017-03-09T11:19:45.000+08:00",
              "updated_at": "2017-03-09T11:19:45.000+08:00"
            }
          ],
          "group_buying": {
            "id": 37,
            "product_id": 2266,
            "current_number": 0,
            "completion_rate": 0,
            "target_amount": 100.2,
            "current_amount": 0,
            "begin_time": "2017-03-04T16:51:00.000+08:00",
            "end_time": "2017-03-08T16:51:00.000+08:00",
            "limit_min": 1,
            "limit_max": 2,
            "is_deleted": false,
            "deleted_at": null,
            "created_at": "2017-03-09T11:19:45.000+08:00",
            "updated_at": "2017-03-09T11:19:45.000+08:00"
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
  ]
}
```

***