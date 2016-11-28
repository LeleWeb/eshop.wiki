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
    "id": 1,
    "mobile_number": "18161803333",
    "authentication_token": "/lGgPKauVRij+ca2fnB0e9R0q5aoycY2RVPoyapbv+wWE2wu0g89lx6WgfEm5jnZYmRPFfskdxTKbHVs4EDFZQ=="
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