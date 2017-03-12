# orders api
## 指定买家的所有订单
```
GET /api/v1/orders?buyer_type=x&buyer_id=x
GET /api/v1/orders?status=1
GET /api/v1/orders?begin_time=xxx&end_time=xxx
GET /api/v1/orders?page=1&per_page=25  
GET /api/v1/orders?pay_away=1  
GET /api/v1/orders?type=untreated  查询所有未处理订单（包含：已支付订单，和货到付款的未支付订单）
备注： buyer_type,buyer_id为原子参数，begin_time,end_time为原子参数，page,per_page为原子参数，必须成对出现；  
以上三种类型参数可以自由组合：?status=4&buyer_type=Customer&buyer_id=1&page=1&per_page=25  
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
    "total_count": 10,
    "orders": [
      {
        "id": 2,
        "order_number": "0000220170211160921",
        "status": 4,
        "total_price": 128,
        "buyer_id": 1,
        "buyer_type": "Customer",
        "estimate": null,
        "remark": "",
        "is_deleted": null,
        "deleted_at": null,
        "created_at": "2016-12-24T11:46:09.000+08:00",
        "updated_at": "2017-02-11T16:09:21.000+08:00",
        "pay_away": 1,
        "time_start": "2016-12-24T19:46:09.000+08:00",
        "time_expire": "2016-12-24T19:46:09.000+08:00",
        "consignee_name": "张伟",
        "consignee_phone": "18161893245",
        "consignee_address": "重庆市沙坪坝区ffighting收货人 ：tt收货人电话 tt",
        "pay_price": 276.99,
        "shipping_type": null,
        "shipping_number": null,
        "payment_time": null,
        "order_details": [
          {
            "id": 2,
            "order_id": 2,
            "product_id": 2144,
            "quantity": null,
            "price": null,
            "is_default": null,
            "remark": null,
            "created_at": "2016-12-24T11:46:09.000+08:00",
            "updated_at": "2016-12-24T11:46:09.000+08:00",
            "product": {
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
              "is_collected": false
            }
          }
        ]
      },
      {
        "id": 3,
        "order_number": "0000320170211160921",
        "status": 4,
        "total_price": 128,
        "buyer_id": 1,
        "buyer_type": "Customer",
        "estimate": null,
        "remark": "",
        "is_deleted": null,
        "deleted_at": null,
        "created_at": "2016-12-24T11:46:12.000+08:00",
        "updated_at": "2017-02-11T16:09:21.000+08:00",
        "pay_away": 1,
        "time_start": "2016-12-24T19:46:12.000+08:00",
        "time_expire": "2016-12-24T19:46:12.000+08:00",
        "consignee_name": "张伟",
        "consignee_phone": "18161893245",
        "consignee_address": "重庆市沙坪坝区ffighting收货人 ：tt收货人电话 tt",
        "pay_price": 128,
        "shipping_type": null,
        "shipping_number": null,
        "payment_time": null,
        "order_details": [
          {
            "id": 3,
            "order_id": 3,
            "product_id": 2144,
            "quantity": null,
            "price": null,
            "is_default": null,
            "remark": null,
            "created_at": "2016-12-24T11:46:12.000+08:00",
            "updated_at": "2016-12-24T11:46:12.000+08:00",
            "product": {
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
              "is_collected": false
            }
          }
        ]
      }
    ]
  }
}
```

***
## 查询单个订单
```
GET /api/v1/orders/:id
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
    "id": 1,
    "uuid": null,
    "product_id": 1,
    "unit_price": 1999,
    "amount": 10,
    "status": 0,
    "total_price": 19990,
    "buyer_id": 1,
    "buyer_type": "Store",
    "seller_id": 1,
    "seller_type": "Store",
    "estimate": 0,
    "remark": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-01T10:41:42.000Z"
  }
}
```

***

## 创建订单
```
POST /api/v1/orders
```
参数：
```
{
    "order": {
        "total_price": 12.4,
        "buyer_id": 1,
        "buyer_type": "Customer",
        "pay_away": 1,
        "delivery_time": "2017-03-11 14:14:00",
        "shopping_cart_ids": [
            110
        ],
        "address_id": 463
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "order": {
      "code": 0,
      "message": "successful",
      "data": {
        "id": 64,
        "order_number": "0000120170311141424",
        "status": 1,
        "total_price": 24,
        "buyer_id": 1,
        "buyer_type": "Customer",
        "estimate": null,
        "remark": null,
        "is_deleted": null,
        "deleted_at": null,
        "created_at": "2017-03-11T14:14:24.000+08:00",
        "updated_at": "2017-03-11T14:14:24.000+08:00",
        "pay_away": 1,
        "time_start": "2017-03-11T14:14:24.000+08:00",
        "time_expire": "2017-03-11T14:14:24.000+08:00",
        "consignee_name": "zhangwei",
        "consignee_phone": "18012346547",
        "consignee_address": "西安市雁塔区丈八西路东滩5排1号",
        "pay_price": 24,
        "shipping_type": null,
        "shipping_number": null,
        "payment_time": null,
        "delivery_time": "2017-03-11T14:14:00.000+08:00",
        "order_details": [
          {
            "id": 110,
            "property": 1,
            "product_id": 2167,
            "price_id": 249,
            "amount": 10,
            "order_id": 64,
            "owner_id": 1,
            "total_price": 12,
            "is_deleted": true,
            "owner_type": "Customer",
            "remark": "xxx",
            "deleted_at": "2017-03-07T15:34:14.000+08:00",
            "created_at": "2017-02-27T10:47:41.000+08:00",
            "updated_at": "2017-03-11T14:14:24.000+08:00",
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
                "2": [],
                "3": []
              },
              "is_collected": false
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
                "parent_id": 110,
                "id": 111,
                "property": 1,
                "product_id": 2168,
                "price_id": 249,
                "amount": 10,
                "order_id": null,
                "owner_id": null,
                "total_price": 12,
                "is_deleted": false,
                "owner_type": null,
                "remark": "xxx",
                "deleted_at": null,
                "created_at": "2017-02-27T10:47:41.000+08:00",
                "updated_at": "2017-02-27T10:47:41.000+08:00",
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
                    "2": [],
                    "3": []
                  },
                  "is_collected": false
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
        ]
      }
    },
    "prepay_data": {
      "return_code": "FAIL",
      "return_msg": "appid参数长度有误",
      "result_code": null,
      "err_code": null,
      "err_code_des": null
    }
  }
}
```

***

## 修改订单
```
PUT /api/v1/orders/:id
```
参数：
```
{
    "order": {
        "amount": "100000"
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
    "amount": 100000,
    "uuid": null,
    "product_id": 2,
    "unit_price": 4.5,
    "status": 0,
    "total_price": null,
    "buyer_id": 1,
    "buyer_type": "Store",
    "seller_id": 4,
    "seller_type": "Customer",
    "estimate": null,
    "remark": "",
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-04T04:11:09.000Z",
    "updated_at": "2016-12-04T04:29:26.000Z"
  }
}
```

***

## 删除订单
```
DELETE /api/v1/orders/:id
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
    "id": 1,
    "name": "小米666",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "remark": null,
    "uuid": null,
    "store_id": null,
    "is_deleted": null,
    "deleted_at": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-03T08:11:27.000Z",
    "category_id": null
  }
}
```

***

## 打印订单清单
```
POST /api/v1/orders/:order_id/print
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
        "responseCode": 0,
        "msg": "服务器接收订单成功",
        "orderindex": "xxxxxxxxxxxxxxxxxx"
    }
}
```
