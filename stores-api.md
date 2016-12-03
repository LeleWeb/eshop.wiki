# stores api
## 查询所有商家
```
GET /api/v1/accounts/:account_id/stores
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
      "account_id": null,
      "name": "环球捕手",
      "description": "微商城",
      "property": null,
      "address": "西安高新",
      "mobile_number": "18112345678",
      "remark": null,
      "created_at": "2016-12-01T10:41:42.000Z",
      "updated_at": "2016-12-03T06:21:26.000Z"
    }
  ]
}
```

***
## 查询单个账户
```
GET /api/v1/accounts/:account_id/stores/:id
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
    "account_id": null,
    "name": "环球捕手",
    "description": "微商城",
    "property": null,
    "address": "西安高新",
    "mobile_number": "18112345678",
    "remark": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-03T06:21:26.000Z"
  }
}
```

***

## 创建账户
```
POST /api/v1/accounts/:account_id/stores
```
参数：
```
{
    "store": {
        "name": "环球捕手",
        "description": "网购平台",
        "property": 1,
        "address": "西安",
        "mobile_number": "xxx",
        "remark": "备注"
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
    "account_id": 1,
    "name": "环球捕手",
    "description": "网购平台",
    "property": 1,
    "address": "西安",
    "mobile_number": "xxx",
    "remark": "备注",
    "created_at": "2016-12-03T06:21:26.000Z",
    "updated_at": "2016-12-03T06:21:26.000Z"
  }
}
```

***

## 修改账户
```
PUT /api/v1/accounts/:account_id/stores/:id
```
参数：
```
{
    "store": {
        "name": "环球捕手1",
        "description": "网购平台",
        "property": 1,
        "address": "西安",
        "mobile_number": "xxx",
        "remark": "备注"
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
    "name": "环球捕手1",
    "description": "网购平台",
    "property": 1,
    "address": "西安",
    "mobile_number": "xxx",
    "remark": "备注",
    "account_id": 1,
    "created_at": "2016-12-03T06:21:26.000Z",
    "updated_at": "2016-12-03T06:36:55.000Z"
  }
}
```

***

## 删除账户
```
DELETE /api/v1/accounts/:account_id/stores/:id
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
    "id": 2,
    "name": "环球捕手1",
    "description": "网购平台",
    "property": 1,
    "address": "西安",
    "mobile_number": "xxx",
    "remark": "备注",
    "account_id": 1,
    "created_at": "2016-12-03T06:21:26.000Z",
    "updated_at": "2016-12-03T06:36:55.000Z"
  }
}
```

***