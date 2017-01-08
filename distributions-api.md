# distributions api

## 创建分销关系
```
POST /api/v1/distributions 
```
参数：
```
{
    "distribution": {
        "owner_type": "Customer",
        "owner_id": "1",
        "parent_id": "1",
        "parent_type": "Store"
    },
    "store_id": "1"
}

store_id: 分销的商家id
备注：创建商家的一级分销商时，
"parent_id": "store_id",
"parent_type": "Store"
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": {
    "id": 2,
    "owner_type": "Customer",
    "owner_id": 1,
    "remark": null,
    "parent_id": 1,
    "lft": 2,
    "rgt": 3,
    "depth": 1,
    "children_count": 0,
    "created_at": "2016-12-28T17:56:21.000Z",
    "updated_at": "2016-12-28T17:56:21.000Z"
  }
}
```

## 查询指定分销用户的账户余额
```
GET /api/v1/distributions/commission?customer_id=1 
```
参数：
```
customer_id: 查询分销者customer id
```
响应：
```
{
    "code": 0,
    "message": "successful",
    "data": {
        "commission": 0,
        "usable_commission": 0,
        "descendants": 1
    }
}
```

## 查询指定分销用户的是否有分销权限
```
GET /api/v1/distributions/authority?store_id=1&owner_type=Customer&owner_id=1
```
参数：
```
store_id: 商家id
owner_type：Customer
owner_id： customer id
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": true
}
```