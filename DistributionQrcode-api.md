
## 创建分销二维码
```
POST /api/v1/distribution_qrcode
```
参数：
```
{
    "parent_customer_id": 41
}
```
响应：
```
{
  "code": 0,
  "message": "successful",
  "data": "//qr.api.cli.im/qr?data=http%3A%2F%2Fwww.yiyunma.com%2F%23%2Fhome%3Fparent_id%3D1&kid=cliim&key=eccb3a5e9d9ce998ab7657a87f2d6534"
}
```

***

