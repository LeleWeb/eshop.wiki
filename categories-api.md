# accounts api
## 查询所有分类
```
GET /api/v1/categories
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
## 查询单个分类
```
GET /api/v1/categories/:id
```
参数：
```
id: account id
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

## 创建分类
```
POST /api/v1/categories
```
参数：
```
{
    "category": {
        "name": "环球捕手",
        "type": "root",
        "parent_id": ""
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "parent_id": null,
    "id": 2,
    "depth": 0,
    "name": "root",
    "lft": 3,
    "rgt": 4,
    "children_count": 0,
    "created_at": "2016-12-02T01:38:32.000Z",
    "updated_at": "2016-12-02T01:38:32.000Z"
  }
}
```

***

## 修改分类
```
PUT /api/v1/categories/:id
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

## 删除分类
```
DELETE /api/v1/categories/:id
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