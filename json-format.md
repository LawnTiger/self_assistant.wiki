### 发消息
```
{
  "code": "msg",
  "data": {
    "chatType": "p2p", // p2p: 私聊, group: 群聊
    "to": 2, // 接收者的id
    "content": {
      "contentType": "txt", // txt: 文本, audio: 音频, video: 视频
      "body": "hello"
    }
  }
}
```