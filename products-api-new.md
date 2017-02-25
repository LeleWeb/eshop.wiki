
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
  "code": 0,
  "message": "successful",
  "data": [
    {
      "category": {
        "id": 8,
        "name": "鲜果系",
        "parent_id": 1,
        "lft": 12,
        "rgt": 13,
        "depth": 1,
        "children_count": 0,
        "created_at": "2016-12-02T01:45:38.000Z",
        "updated_at": "2016-12-02T02:54:44.000Z",
        "picture": {
          "id": 82,
          "name": "fruit01.jpg",
          "url": "/images/huanqiubushou/categories/fruit01.jpg",
          "imageable_id": 8,
          "imageable_type": "Category",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2016-12-04T11:23:33.000Z",
          "updated_at": "2016-12-04T11:23:33.000Z"
        }
      },
      "products": [
        {
          "id": 19,
          "uuid": null,
          "store_id": null,
          "name": "美国嘎啦果",
          "description": "果皮光泽鲜艳  浓甜芳香",
          "detail": "进口嘎啦果4斤装",
          "stock": 841,
          "price": 89,
          "real_price": 89,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "苹果",
          "deleted_at": null,
          "created_at": "2016-12-04T09:13:28.000Z",
          "updated_at": "2016-12-04T09:13:28.000Z",
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": []
        },
        {
          "id": 20,
          "uuid": null,
          "store_id": null,
          "name": "海南超级菠萝蜜",
          "description": "海南三亚热带新鲜水果 香脆有弹性 果肉香脆爽滑",
          "detail": "海南三亚热带新鲜水果菠萝蜜20斤 果园现摘 礼盒装",
          "stock": 0,
          "price": 288,
          "real_price": 79.9,
          "status": 0,
          "property": 0,
          "is_deleted": null,
          "remark": "菠萝蜜",
          "deleted_at": null,
          "created_at": "2016-12-04T09:21:14.000Z",
          "updated_at": "2016-12-04T09:21:14.000Z",
          "category_id": 8,
          "cagetory": "鲜果系",
          "pictures": [
            {
              "id": 20,
              "name": "boluo_01.png",
              "url": "/images/huanqiubushou/products/apple/boluo_01.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:23:33.000Z",
              "updated_at": "2016-12-04T09:23:33.000Z"
            },
            {
              "id": 21,
              "name": "boluo_03.png",
              "url": "/images/huanqiubushou/products/apple/boluo_03.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:11.000Z",
              "updated_at": "2016-12-04T09:24:11.000Z"
            },
            {
              "id": 22,
              "name": "boluo_05.png",
              "url": "/images/huanqiubushou/products/apple/boluo_05.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:22.000Z",
              "updated_at": "2016-12-04T09:24:22.000Z"
            },
            {
              "id": 23,
              "name": "boluo_07.png",
              "url": "/images/huanqiubushou/products/apple/boluo_07.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:33.000Z",
              "updated_at": "2016-12-04T09:24:33.000Z"
            },
            {
              "id": 24,
              "name": "boluo_08.png",
              "url": "/images/huanqiubushou/products/apple/boluo_08.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:48.000Z",
              "updated_at": "2016-12-04T09:24:48.000Z"
            },
            {
              "id": 25,
              "name": "boluo_09.png",
              "url": "/images/huanqiubushou/products/apple/boluo_09.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:24:59.000Z",
              "updated_at": "2016-12-04T09:24:59.000Z"
            },
            {
              "id": 27,
              "name": "boluo_10.png",
              "url": "/images/huanqiubushou/products/apple/boluo_10.png",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:25:26.000Z",
              "updated_at": "2016-12-04T09:25:26.000Z"
            },
            {
              "id": 31,
              "name": "small.jpg",
              "url": "/images/huanqiubushou/products/apple/small.jpg",
              "imageable_id": 20,
              "imageable_type": "Product",
              "remark": null,
              "is_deleted": null,
              "deleted_at": null,
              "created_at": "2016-12-04T09:26:41.000Z",
              "updated_at": "2016-12-04T09:26:41.000Z"
            }
          ]
        }
      ]
    }
  ]
}
```