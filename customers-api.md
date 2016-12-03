# customers api
## 查询所有分类
```
GET /api/v1/accounts/:account_id/customers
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
      "id": 2,
      "account_id": null,
      "wechat_id": "1",
      "mobile_number": "18161803190",
      "nick_name": "bluesky",
      "heard_url": null,
      "real_name": "大卫",
      "gender": "男",
      "age": 20,
      "address": "西安",
      "is_wechat_focus": true,
      "level": 0,
      "integral": 0,
      "remark": "备注",
      "created_at": "2016-12-03T03:48:26.000Z",
      "updated_at": "2016-12-03T03:48:26.000Z"
    }
  ]
}
```

***
## 查询单个分类
```
GET /api/v1/accounts/:account_id/customers/:id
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
    "id": 3,
    "account_id": null,
    "wechat_id": "1",
    "mobile_number": "18161803190",
    "nick_name": "bluesky",
    "heard_url": null,
    "real_name": "大卫",
    "gender": "男",
    "age": 20,
    "address": "西安",
    "is_wechat_focus": true,
    "level": 0,
    "integral": 0,
    "remark": "备注",
    "created_at": "2016-12-03T04:09:38.000Z",
    "updated_at": "2016-12-03T04:09:38.000Z"
  }
}
```

***

## 创建分类
```
POST /api/v1/accounts/:account_id/customers
```
参数：
```
{
    "customer": {
        "wechat_id": "1",
        "mobile_number": "18161803190",
        "nick_name": "bluesky",
        "real_name": "大卫",
        "gender": "男",
        "age": "20",
        "address": "西安",
        "is_wechat_focus": true,
        "level": 0,
        "integral": 0,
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
    "id": 3,
    "account_id": null,
    "wechat_id": "1",
    "mobile_number": "18161803190",
    "nick_name": "bluesky",
    "heard_url": null,
    "real_name": "大卫",
    "gender": "男",
    "age": 20,
    "address": "西安",
    "is_wechat_focus": true,
    "level": 0,
    "integral": 0,
    "remark": "备注",
    "created_at": "2016-12-03T04:09:38.000Z",
    "updated_at": "2016-12-03T04:09:38.000Z"
  }
}
```

***

## 修改分类
```
PUT /api/v1/accounts/:account_id/customers/:id
```
参数：
```
{
    "customer": {
        "wechat_id": "1",
        "mobile_number": "18161803190",
        "nick_name": "bluesky",
        "real_name": "zhangsanf",
        "gender": "男",
        "age": "20",
        "address": "西安",
        "is_wechat_focus": true,
        "level": 0,
        "integral": 0,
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
    "id": 1,
    "wechat_id": "1",
    "mobile_number": "18161803190",
    "nick_name": "bluesky",
    "real_name": "zhangsanf",
    "gender": "男",
    "age": 20,
    "address": "西安",
    "is_wechat_focus": true,
    "level": 0,
    "integral": 0,
    "remark": "备注",
    "account_id": 1,
    "heard_url": null,
    "created_at": "2016-12-01T10:41:42.000Z",
    "updated_at": "2016-12-03T03:59:18.000Z"
  }
}
```

***

## 删除分类
```
DELETE /api/v1/accounts/:account_id/customers/:id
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
    "id": 3,
    "account_id": null,
    "wechat_id": "1",
    "mobile_number": "18161803190",
    "nick_name": "bluesky",
    "heard_url": null,
    "real_name": "大卫",
    "gender": "男",
    "age": 20,
    "address": "西安",
    "is_wechat_focus": true,
    "level": 0,
    "integral": 0,
    "remark": "备注",
    "created_at": "2016-12-03T04:09:38.000Z",
    "updated_at": "2016-12-03T04:09:38.000Z"
  }
}
```

***