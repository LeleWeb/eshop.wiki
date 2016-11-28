## 登录
```
POST   /api/v1/login
```
参数：
```
{
    "username": "phone_number/email",
    "password": "xxxx"
}
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "type": "值待定",
        "mobile_number": "18112345678",
        "email": "xxx",
        "level": "1",
        "customer": {
            "nick_name": "",
            "heard_url": ""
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
    "message": "success"
}
```

***