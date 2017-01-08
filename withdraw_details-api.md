# withdraw_details api
## 查询指定买家的所有体现记录
备注： 默认倒叙排列
```
GET /api/v1/withdraw_details?customer_id=x&limit=10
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
      "customer_id": 1,
      "store_id": 1,
      "sum": 1,
      "operate_time": null,
      "status": null,
      "remark": null,
      "created_at": "2016-12-30T10:50:36.000+08:00",
      "updated_at": "2016-12-30T10:50:36.000+08:00"
    },
    {
      "id": 2,
      "customer_id": 1,
      "store_id": 1,
      "sum": 1,
      "operate_time": "2016-12-30T10:56:11.000+08:00",
      "status": 0,
      "remark": null,
      "created_at": "2016-12-30T10:56:11.000+08:00",
      "updated_at": "2016-12-30T10:56:11.000+08:00"
    }
  ]
}
```

***
## 查询单个体现记录
```
GET /api/v1/withdraw_details/:id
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
    "customer_id": 1,
    "store_id": 1,
    "sum": 1,
    "operate_time": null,
    "status": null,
    "remark": null,
    "created_at": "2016-12-30T10:50:36.000+08:00",
    "updated_at": "2016-12-30T10:50:36.000+08:00"
  }
}
```

***

## 创建指定用户的提现申请
```
POST /api/v1/withdraw_details
```
参数：
```
{
    "withdraw_detail": {
        "sum": "xxx"
    },
    "customer_id": 1,
    "store_id": 1
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "customer_id": 1,
    "store_id": 1,
    "sum": 1,
    "operate_time": "2016-12-30T10:56:11.000+08:00",
    "status": 0,
    "remark": null,
    "created_at": "2016-12-30T10:56:11.000+08:00",
    "updated_at": "2016-12-30T10:56:11.000+08:00"
  }
}
```

***

## 删除提现记录
```
DELETE /api/v1/withdraw_details/:id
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
