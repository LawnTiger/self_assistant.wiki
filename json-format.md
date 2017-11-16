## 发送
### 0.初始化
> 连接成功时发送
```
{
  "code": "init",
  "data": {
    "id": 1 // 自己的id
  }
}
```
> 返回离线时接收到的消息
```
{
  "code": "response",
  "data": [
    "{\"code\":\"msg\",\"data\":{\"chatType\":\"p2p\",\"id\":\"1\",\"time\":1510814537,\"content\":{\"contentType\":\"txt\",\"body\":\"1111\"}}}",
    "{\"code\":\"msg\",\"data\":{\"chatType\":\"p2p\",\"id\":\"1\",\"time\":1510814539,\"content\":{\"contentType\":\"txt\",\"body\":\"2222\"}}}"
  ]
}
```

### 1.发消息
```
{
  "code": "msg",
  "data": {
    "chatType": "p2p", // p2p: 私聊, group: 群聊
    "id": 2, // 接收的好友或群id
    "time": 1510038368,
    "content": {
      "contentType": "txt", // txt: 文本, audio: 音频, video: 视频
      "body": "hello"
    }
  }
}
```
### 2.发请求
#### 2.1请求加好友
```
{
  "code": "notice",
  "data": {
    "type": "addFriend",
    "id": 2, // 请求的人的id
    "content": "我可以加你好友吗",
    "time": 1510038368
  }
}
```
#### 2.2同意或拒绝好友
```
{
  "code": "notice",
  "data": {
    "type": "responseFriend",
    "isAccept": 0, // 1同意，0拒绝
    "id": 2, // 请求的好友id
    "content": "拒绝",
    "time": 1510038368
  }
}
```

## 接收
### 聊天消息
```
{
  "code": "msg",
  "data": {
    "chatType": "group", // p2p: 私聊, group: 群聊
    "groupId": 1, // 为0则为私聊
    "userId": 2, // 发送者id
    "userName": "我是谁", // 发送者名 
    "groupName": "我是群名", // 发送的群名
    "time": 1510038368,
    "content": {
      "contentType": "txt", // txt: 文本, audio: 音频, video: 视频
      "body": "hello"
    }
  }
}
```
### 好友请求
```
{
  "code": "notice",
  "data": {
    "type": "addFriend",
    "id": 2, // 加你的人的id
    "name": 2, // 加你的人的用户名
    "content": "我可以加你好友吗",
    "time": 1510038368
  }
}
```
### 同意或拒绝好友请求
```
{
  "code": "notice",
  "data": {
    "type": "responseFriend",
    "isAccept": 0, // 1同意，0拒绝
    "id": 2, // 拒绝你的人的id
    "name": 2, // 拒绝你的人的用户名
    "content": "你这个小贱人",
    "time": 1510038368
  }
}
```

### 其它消息