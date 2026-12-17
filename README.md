# 基于 Reactor 模型的 C/S 通信框架

一个用 C++ 写的网络通信 Demo，服务端和客户端都在同一局域网内跑。核心是自己实现了一个 Reactor 风格的事件循环，用来处理多客户端连接和消息分发。

## 结构

```
reactor_server_demo_cpp/   服务端
  event_loop.cpp           事件循环（epoll 封装）
  acceptor.cpp             监听和接受新连接
  client_session.cpp       单个客户端的会话处理
  room_manager.cpp         房间管理
  udp_relay.cpp            UDP 转发
  protocol_message.cpp     自定义消息协议
reactor_client_demo_cpp/   客户端（Qt6 图形界面）
```

服务端启动后监听端口，用 epoll 管理所有连接的读写事件。客户端连上来之后可以创建房间、加入房间、在房间内互相发消息。消息体走自定义的 `protocol_message` 协议，文本和媒体数据分开处理。

## 构建

- 服务端：进入 `reactor_server_demo_cpp`，用 CMake 编译
- 客户端：进入 `reactor_client_demo_cpp`，用 Qt6 + CMake 编译

先启动服务端，再启动客户端。

## 说明

这是用来练手 Reactor 模型的项目，重点在事件循环和消息分发，不在功能完整性上。README 早期写过「视频通话」，实际代码里视频流转发只做了一部分，没有做完，所以这里就不按视频通话来介绍了。
