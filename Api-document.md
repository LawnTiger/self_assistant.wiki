# api page

> url: http://***/api/

## 目录
[注册](#注册)

[登录](#登录)

[好友列表](#好友列表)

[好友请求列表](#好友请求列表)

[添加好友](#添加好友)

[同意or拒绝成为好友](#同意or拒绝成为好友)

[删除好友](#删除好友)

[群聊列表](#群聊列表)

[新建群聊](#新建群聊)

[入群](#入群)

[查看群成员](#查看群成员)

[七牛token](#七牛token)

[发朋友圈](#发朋友圈)

[朋友圈列表](#朋友圈列表)

[删除一条朋友圈](#删除一条朋友圈)

***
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
    "msg": "The name field is required."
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
        "id": 4,
        "name": "n4",
        "email": "4@qq.com",
        "api_token": "f9992ea5d1125dc9b031c1fd6255e79f"
    }
}
```
失败
```
{
    "status": 0,
    "msg": "email or password error"
}
```

### 好友列表
#### 请求
> {url}friends
#### HTTP请求方式
> GET
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|

#### 返回
成功
```
{
    "status": 1,
    "data": [
        {
            "id": 48, // 列表id
            "friend_id": 2, // 好友id
            "email": "2@qq.com",
            "name": "n2"
        },
        {
            "id": 28,
            "friend_id": 3,
            "email": "3@qq.com",
            "name": "n3"
        }
    ]
}
```

### 好友请求列表
#### 请求
> {url}friends
#### HTTP请求方式
> GET
#### 请求参数

|参数|必选|说明|值|
|:----- |:--------|----- |----- |
|api_token |true |登录时获取| |
|status |true | |waiting|

#### 返回
成功
```
{
    "status": 1,
    "data": [
        {
            "id": 51,
            "friend_id": 9,
            "email": "tjd@qq.com",
            "name": "tjd"
        }
    ]
}
```

### 添加好友
#### 请求
> {url}friends
#### HTTP请求方式
> POST
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|email |true |好友邮箱|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "add_id": 4
    }
}
```
失败
```
{
    "status": 0,
    "msg": "未找到用户"
}
```

### 同意or拒绝成为好友
#### 请求
> {url}friends/{id}
#### HTTP请求方式
> PUT
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|id |true |好友id|
|type |true |1-同意，0-残忍拒绝|

#### 返回
成功
```
{
    "status": 1,
    "data": []
}
```

### 删除好友
#### 请求
> {url}friends/{id}
#### HTTP请求方式
> DELETE
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|id |true |好友id|

#### 返回
成功
```
{
    "status": 1,
    "data": []
}
```

### 群聊列表
#### 请求
> {url}groups
#### HTTP请求方式
> GET
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|

#### 返回
成功
```
{
    "status": 1,
    "data": [
        {
            "group_id": 4,
            "group": {
                "id": 4,
                "name": "new",
                "created_at": "2017-09-30 16:37:43",
                "updated_at": "2017-09-30 16:37:43"
            }
        },
        {
            "group_id": 5,
            "group": {
                "id": 5,
                "name": "8848",
                "created_at": "2017-10-10 12:15:43",
                "updated_at": "2017-10-10 12:15:43"
            }
        }
    ]
}
```

### 新建群聊
#### 请求
> {url}groups
#### HTTP请求方式
> POST
#### 请求参数

|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|name |true |群名|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "id": 9
    }
}
```

### 入群
#### 请求
> {url}groups/{id}
#### HTTP请求方式
> PUT
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|id |true |要进群的人的id|
|group_id |true |群id|

#### 返回
成功
```
{
    "status": 1,
    "data": []
}
```

### 查看群成员
#### 请求
> {url}groups/{id}
#### HTTP请求方式
> GET
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|id |true |群id|

#### 返回
成功
```
{
    "status": 1,
    "data": [
        {
            "id": 13, // 列表id
            "group_id": 9,
            "user_id": 1,
            "user": {
                "id": 1,
                "name": "n1",
                "email": "1@qq.com"
            }
        },
        {
            "id": 14,
            "group_id": 9,
            "user_id": 2,
            "user": {
                "id": 2,
                "name": "n2",
                "email": "2@qq.com"
            }
        }
    ]
}
```

### 七牛token
#### 请求
> {url}data/qiniu/token
#### HTTP请求方式
> GET
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "token": ":y576EQ72kzWAITu8qBO-TlhAfkU=:eyJzY29wZSI6bnVsbCwiZGVhZGxpbmUiOjE1MTA4MjY1OTJ9"
    }
}
```

### 发朋友圈
#### 请求
> {url}moments
#### HTTP请求方式
> POST
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|contents |true |内容|
|pictures |false |图片地址，数组形式|

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "user_id": 1,
        "content": "test",
        "pictures": [
            "http://oduhh49qe.bkt.clouddn.com/favicon.ico",
            "http://oduhh49qe.bkt.clouddn.com/favicon1.ico"
        ],
        "created_at": "2017-11-25 17:56:07",
        "id": 1
    }
}
```

### 朋友圈列表
> 暂时只能看自己发了的
#### 请求
> {url}moments
#### HTTP请求方式
> GET
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|type |true | mine-看自己的 |

#### 返回
成功
```
{
    "status": 1,
    "data": {
        "current_page": 1,
        "data": [
            {
                "id": 1,
                "user_id": 1,
                "pictures": [
                    "http://oduhh49qe.bkt.clouddn.com/favicon.ico",
                    "http://oduhh49qe.bkt.clouddn.com/favicon.ico"
                ],
                "content": "test",
                "created_at": "2017-11-27 11:27:48"
            },
            {
                "id": 2,
                "user_id": 1,
                "pictures": [
                    ""
                ],
                "content": "testtesttesttesttesttesttesttesttesttsttesttest",
                "created_at": "2017-11-27 11:42:41"
            }
        ],
        "from": 1,
        "last_page": 2,
        "next_page_url": "http://192.168.10.10:8282/api/moments?page=2",
        "path": "http://192.168.10.10:8282/api/moments",
        "per_page": 2,
        "prev_page_url": null,
        "to": 2,
        "total": 4
    }
}
```
 
### 删除一条朋友圈 
#### 请求
> {url}moments/{id}
#### HTTP请求方式
> DELETE
#### 请求参数
|参数|必选|说明|
|:----- |:--------|----- |
|api_token |true |登录时获取|
|id |true | 该条朋友圈的id |

#### 返回
```
{
    "status": 1,
    "data": []
}
```