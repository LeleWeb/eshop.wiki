## 创建账户
```
POST /api/v1/session
```
参数：
```
{
    "type": "customer",
    "mobile_number": "18112345678",
    "email": "xxx",
    "password": "xxxx"
}
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "uuid": "uuid",
        "type": "",
        "mobile_number": "18112345678",
        "email": "xxx",
        "level": "1",
        "created_at": "",
        "updated_at": ""
    }
}
```

***

## 删除账户
```
DELETE /api/v1/session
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