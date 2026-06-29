# 网络通信 {#networking}

服务器与客户端之间的通信是成功实现模组的基础。

网络通信有两个主要目标：

1. 确保客户端视图与服务器视图“同步”
    - 坐标 (X, Y, Z) 处的花刚刚生长了
2. 给客户端一种方式，告诉服务器玩家身上发生了某些变化
    - 玩家按下了某个按键

完成这些目标最常见的方式是在客户端和服务器之间传递消息。这些消息通常是结构化的，以特定排列包含数据，便于发送和接收。

NeoForge 提供了一种主要基于 [netty][] 构建的技术来促进通信。
可以通过监听 `RegisterPayloadHandlerEvent` 事件来使用该技术，然后向 registrar 注册特定类型的 [payload][payloads]、其读取器以及处理函数。

[netty]: https://netty.io "Netty 网站"
[payloads]: ./payload.md "注册自定义 Payload"
