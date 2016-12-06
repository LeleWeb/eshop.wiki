## 登录
```
POST   /api/v1/login
```
参数：
```
{
    "username": "phone_number",
    "password": "xxxx"
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "account": {
      "id": 1,
      "mobile_number": "18161803190",
      "authentication_token": "8Vs3g2j8lp5dSGqFz1OlxT35vPpzj//VDJuL+moMAv8KPgC2Tr73DBtR7mbRpAKNYVwYGeZv/qoz1uz88Ni8jw=="
    },
    "customer": {
      "id": 5,
      "account_id": 1,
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
      "created_at": "2016-12-03T06:59:20.000Z",
      "updated_at": "2016-12-03T06:59:20.000Z"
    },
    "store": {
      "id": 3,
      "account_id": 1,
      "name": "环球捕手",
      "description": "网购平台",
      "property": 1,
      "address": "西安",
      "mobile_number": "xxx",
      "remark": "备注",
      "created_at": "2016-12-03T06:51:18.000Z",
      "updated_at": "2016-12-03T06:51:18.000Z"
    }
  }
}
```

***

## 登出
```
POST   /api/v1/logout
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