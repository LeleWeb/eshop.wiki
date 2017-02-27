## 创建计算
```
POST /api/v1/computes
```
参数：
备注：category取值 SINGLE_SETMEAL: 0， PERSONAL_SETMEAL: 1， TEAM_SETMEAL: 2 。(目前只支持TEAM_SETMEAL，固定传2)
```
{
    "compute": {
        "category": 2,
        "params": {
            "money": 100,
            "number": 10
        }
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
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 90
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 90
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 120
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 100
    },
    {
      "plans": [
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 70
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 90
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 110
    },
    {
      "plans": [
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 80
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 120
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 96,
          "product_id": 2221,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:15:14.000+08:00",
          "updated_at": "2017-02-25T22:15:14.000+08:00",
          "product": "西瓜",
          "quantity": 10,
          "price": 60
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 120
    },
    {
      "plans": [
        {
          "id": 130,
          "product_id": 2209,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T23:48:33.000+08:00",
          "updated_at": "2017-02-26T23:48:33.000+08:00",
          "product": "白心火龙果",
          "quantity": 10,
          "price": 10
        },
        {
          "id": 102,
          "product_id": 2224,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:19:59.000+08:00",
          "updated_at": "2017-02-25T22:19:59.000+08:00",
          "product": "新疆库尔勒香梨",
          "quantity": 10,
          "price": 10
        },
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
          "updated_at": "2017-02-25T22:31:32.000+08:00",
          "product": "个人水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 106,
          "product_id": 2226,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-25T22:31:10.000+08:00",
          "updated_at": "2017-02-25T22:31:10.000+08:00",
          "product": "团队水果混搭",
          "quantity": 10,
          "price": 30
        },
        {
          "id": 129,
          "product_id": 2230,
          "classify": 2,
          "average_quantity": 1,
          "average_unit": 1,
          "remark": 0,
          "is_deleted": null,
          "deleted_at": null,
          "created_at": "2017-02-26T22:54:51.000+08:00",
          "updated_at": "2017-02-26T22:54:51.000+08:00",
          "product": "繁花·混合鲜花月套餐",
          "quantity": 10,
          "price": 10
        }
      ],
      "total_price": 90
    }
  ]
}
```

***