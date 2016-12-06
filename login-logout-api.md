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
            "mobile_number": "18161803333",
            "authentication_token": "/lGgPKauVRij+ca2fnB0e9R0q5aoycY2RVPoyapbv+wWE2wu0g89lx6WgfEm5jnZYmRPFfskdxTKbHVs4EDFZQ=="
        },
        "customer": {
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
        },
        "stores": [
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