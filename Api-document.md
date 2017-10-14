# api page

> url: http://***/api/

### 注册
#### 请求
> {url}register
#### HTTP请求方式
> POST
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|name |ture |用户名|
|email |true |邮件地址|
|password |true |密码|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "name": "fu",
        "email": "11111@qq.com",
        "api_token": "5d41402abc4b2a76b9719d911017c592",
        "updated_at": "2017-10-13 17:21:44",
        "created_at": "2017-10-13 17:21:44",
        "id": 8
    }
}
```

失败
```
{
    "status": "0",
    "msg": {
        "email": [
            "The email field is required."
        ],
        "password": [
            "The password field is required."
        ]
    }
}
```


### 登录
#### 请求
> {url}login
#### HTTP请求方式
> POST
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|email |true |邮件地址|
|password |true |密码|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "id": 1,
        "name": "n1",
        "email": "1@qq.com",
        "inner_password": null,
        "api_token": "e4Yq8zorVYyeP94xZsjUSEDc9QmviEt8I74c5s3X4hc9vDI21snnlbem56TP",
        "created_at": "2017-07-31 18:12:46",
        "updated_at": "2017-07-31 18:12:46"
    }
}
```

失败
```
{
    "status": "0",
    "msg": {
        "password": [
            "The password field is required."
        ]
    }
}
or
{
    "status": 0,
    "msg": "email or password error"
}
```
