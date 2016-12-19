# accounts api
## 查询所有账户
```
GET /api/v1/accounts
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
            "uuid": "123",
            "mobile_number": "18161803190",
            "email": "719048757@qq.com",
            "created_at": "2016-11-29T07:53:32.000Z",
            "updated_at": "2016-11-29T09:14:26.000Z",
            "authentication_token": "kWjTYg/DKr3mJp+6/ucQHnMa8qcMVbU55Q2UuM8UYiyrO4QCookE+gsYHAciux6J9fNrogZQowzF2gGmF5ucEw==",
            "password_digest": "$2a$10$ZVZttsG0cmbc.GpYAzVOEu5gNjDpSORhcbNkLHrgsx9c.MFx5R1nK"
        }
    ]
}
```

***
## 查询单个账户
```
GET /api/v1/accounts/:id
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
    "account": {
      "id": 1,
      "mobile_number": "18161803190",
      "authentication_token": "/j73wQ4tan0JJmrCzl7yOWRzUANqL2iWea2WQ+nl4oF+1rqETV//RYVTX0yAUedyrFuroSgLfrGEu1hOiAs64g=="
    },
    "customer": {
      "id": 5,
      "account_id": 1,
      "mobile_number": "18161803190",
      "real_name": "大卫",
      "gender": "男",
      "age": 20,
      "address": "西安",
      "level": 0,
      "integral": 0,
      "remark": "备注",
      "created_at": "2016-12-03T06:59:20.000Z",
      "updated_at": "2016-12-03T06:59:20.000Z",
      "access_token": null,
      "expires_in": null,
      "refresh_token": null,
      "openid": null,
      "scope": null,
      "unionid": null,
      "nickname": null,
      "sex": null,
      "province": null,
      "city": null,
      "country": null,
      "headimgurl": null,
      "privilege": null,
      "language": null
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

## 创建账户
```
POST /api/v1/accounts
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

## 修改账户
```
PUT /api/v1/accounts/:id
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
DELETE /api/v1/accounts/:id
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