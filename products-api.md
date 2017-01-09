# products api

## 按照分类查询商品信息
```
GET /api/v1/accounts/:account_id/stores/:store_id/products?search=水果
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

## 按照分类查询商品信息
```
GET /api/v1/accounts/:account_id/stores/:store_id/products?category=all&limit=10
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

## 查询商家所有商品
```
GET /api/v1/accounts/:account_id/stores/:store_id/products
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
      "id": 1,
      "uuid": null,
      "store_id": null,
      "name": "小米4",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "is_deleted": null,
      "remark": null,
      "deleted_at": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-01T10:41:42.000Z",
      "category_id": null
    }
  ]
}
```

***
## 查询商品详情
```
GET /api/v1/accounts/:account_id/stores/:store_id/products/:id?customer_id=1
```
参数：
```
customer_id: 如果存在该参数，表示需要返回该参数指定的customer对于该商品是否已经添加收藏；  
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2023,
    "uuid": "3fb1265fb81b1cb6eb3b1f516421ee04",
    "store_id": null,
    "name": "阿克苏苹果",
    "description": "新疆阿克苏冰糖心苹果 新鲜水果红富士丑苹果精选大果10斤包邮阿克苏冰糖心 产自阿克苏 甜脆可口 能带皮吃",
    "detail": "500g/件 包邮",
    "stock": 6714,
    "price": 100,
    "real_price": 100,
    "status": 1,
    "property": null,
    "is_deleted": false,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-24T03:09:41.000+08:00",
    "updated_at": "2017-01-06T09:40:18.000+08:00",
    "category_id": 3,
    "categories": [
      {
        "id": 3,
        "name": "鲜果",
        "parent_id": 1,
        "lft": 15,
        "rgt": 16,
        "depth": 0,
        "children_count": 0,
        "created_at": "2016-12-23T14:53:07.000+08:00",
        "updated_at": "2017-01-02T22:21:34.000+08:00"
      }
    ],
    "pictures": {
      "轮播": [
        {
          "id": 17214,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_3.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 1
        },
        {
          "id": 17215,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_1.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 1
        },
        {
          "id": 17216,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_2.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 1
        }
      ],
      "方正": [
        {
          "id": 17211,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_4.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 2
        }
      ],
      "详情": [
        {
          "id": 17213,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_9.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 3
        }
      ],
      "全尺寸": [
        {
          "id": 17212,
          "name": null,
          "url": "/images/huanqiubushou/products/xianguo/apple7/apple7_5.jpg",
          "imageable_id": 2023,
          "imageable_type": "Product",
          "remark": null,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-01-06T02:00:35.000+08:00",
          "updated_at": "2017-01-06T02:00:35.000+08:00",
          "category": 4
        }
      ]
    },
    "is_collected": true
  }
}
```

***

## 创建账户
```
POST /api/v1/accounts/:account_id/stores/:store_id/products
```
参数：
```
{
    "product": {
        "uuid": null,
        "name": "小米5555",
        "description": "屌丝神器",
        "detail": "商品详情",
        "stock": 100,
        "price": 1999,
        "real_price": 999.12,
        "status": 0,
        "property": null,
        "remark": null,
        "details": [
            {
                "detail_item_id": 1,
                "content": "小米"
            },
            {
                "detail_item_id": 2,
                "content": "5寸"
            }
        ],
        "category_id": 1
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "uuid": null,
    "store_id": null,
    "name": "小米5555",
    "description": "屌丝神器",
    "detail": "商品详情",
    "stock": 100,
    "price": 1999,
    "real_price": 999.12,
    "status": 0,
    "property": null,
    "is_deleted": null,
    "remark": null,
    "deleted_at": null,
    "created_at": "2016-12-03T08:09:17.000Z",
    "updated_at": "2016-12-03T08:09:17.000Z",
    "category_id": null
  }
}
```

***

## 修改账户
```
PUT /api/v1/accounts/:account_id/stores/:store_id/products/:id
```
参数：
```
 {
      "uuid": null,
      "name": "小米666",
      "description": "屌丝神器",
      "detail": "商品详情",
      "stock": 100,
      "price": 1999,
      "real_price": 999.12,
      "status": 0,
      "property": null,
      "remark": null
 }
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

## 删除账户
```
DELETE /api/v1/accounts/:account_id/stores/:store_id/products/:id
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