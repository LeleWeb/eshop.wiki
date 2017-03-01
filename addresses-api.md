# address api
## 查询指定买家的所有收货地址
```
GET /api/v1/addresses?customer_id=x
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
      "id": 463,
      "customer_id": 1,
      "is_default": false,
      "remark": null,
      "created_at": "2017-02-15T15:11:27.000+08:00",
      "updated_at": "2017-03-01T18:36:26.000+08:00",
      "phone": "18012346547",
      "address": "西安市雁塔区丈八西路东滩5排1号",
      "name": "zhangwei"
    },
    {
      "id": 467,
      "customer_id": 1,
      "is_default": true,
      "remark": null,
      "created_at": "2017-03-01T18:36:26.000+08:00",
      "updated_at": "2017-03-01T19:21:32.000+08:00",
      "phone": "18132144569",
      "address": "华为新基地南门11",
      "name": "中文11"
    },
    {
      "id": 468,
      "customer_id": 1,
      "is_default": false,
      "remark": null,
      "created_at": "2017-03-01T19:21:18.000+08:00",
      "updated_at": "2017-03-01T19:21:32.000+08:00",
      "phone": "18132144569",
      "address": "华为新基地南门",
      "name": "中文"
    }
  ]
}
```

***
## 查询单个收货地址
```
GET /api/v1/addresses/:id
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
    "id": 467,
    "customer_id": 1,
    "is_default": true,
    "remark": null,
    "created_at": "2017-03-01T18:36:26.000+08:00",
    "updated_at": "2017-03-01T19:21:32.000+08:00",
    "phone": "18132144569",
    "address": "华为新基地南门11",
    "name": "中文11"
  }
}
```

***

## 创建指定用户的收货地址
```
POST /api/v1/addresses
```
参数：
```
{
    "address": {
        "name": "中文",
        "phone": "18132144569",
        "address": "华为新基地南门",
        "is_default": true,
        "customer_id": 1
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 468,
    "customer_id": 1,
    "is_default": true,
    "remark": null,
    "created_at": "2017-03-01T19:21:18.000+08:00",
    "updated_at": "2017-03-01T19:21:18.000+08:00",
    "phone": "18132144569",
    "address": "华为新基地南门",
    "name": "中文"
  }
}
```

***

## 修改收货地址
```
PUT /api/v1/addresses/:id
```
参数：
```
{
    "address": {
        "name": "中文11",
        "phone": "18132144569",
        "address": "华为新基地南门11",
        "is_default": true,
        "customer_id": 1
    }
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 467,
    "customer_id": 1,
    "name": "中文11",
    "phone": "18132144569",
    "address": "华为新基地南门11",
    "is_default": true,
    "remark": null,
    "created_at": "2017-03-01T18:36:26.000+08:00",
    "updated_at": "2017-03-01T19:21:32.000+08:00"
  }
}
```

***

## 删除收货地址
```
DELETE /api/v1/addresses/:id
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

