# address api
## 查询指定买家的所有收货地址
```
GET /api/v1/addresses?customer_id=x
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
      "customer_id": 22,
      "mobile_number": "22",
      "detailed_address": "",
      "is_default": true,
      "remark": null,
      "created_at": "2016-12-22T18:03:05.000Z",
      "updated_at": "2016-12-22T18:05:20.000Z"
    }
  ]
}
```

***
## 查询单个收货地址
```
GET /api/v1/addresses/:id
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
    "customer_id": 22,
    "mobile_number": "22",
    "detailed_address": "",
    "is_default": true,
    "remark": null,
    "created_at": "2016-12-22T18:03:05.000Z",
    "updated_at": "2016-12-22T18:05:20.000Z"
  }
}
```

***

## 创建指定用户的收货地址
```
POST /api/v1/addresses
```
参数：
```
{
    "address": {
        "mobile_number": "11",
        "detailed_address": "",
        "is_default": true
    },
    "customer_id": 1
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "customer_id": 22,
    "mobile_number": "11",
    "detailed_address": "",
    "is_default": true,
    "remark": null,
    "created_at": "2016-12-22T18:03:05.000Z",
    "updated_at": "2016-12-22T18:03:05.000Z"
  }
}
```

***

## 修改收货地址
```
PUT /api/v1/addresses/:id
```
参数：
```
{
    "address": {
        "mobile_number": "22",
        "detailed_address": "",
        "is_default": true
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 1,
    "mobile_number": "22",
    "detailed_address": "",
    "is_default": true,
    "customer_id": 22,
    "remark": null,
    "created_at": "2016-12-22T18:03:05.000Z",
    "updated_at": "2016-12-22T18:05:20.000Z"
  }
}
```

***

## 删除收货地址
```
DELETE /api/v1/addresses/:id
```
参数：
```
id: account id
```
响应：
```
{
  "code": 0,
  "message": "successful"
}
```

***

