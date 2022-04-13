# 介绍

一键安装Trojan Panel，一键安装Trojan-gfw+Caddy+Web+TLS，一键安装Trojan-go+Caddy+Web+TLS+Websocket，支持数据库版节点集群和单机版节点。

# 架构设计

所有服务基于Docker，容器化方便管理，服务包括Trojan-gfw/Trojan-go、Trojan Panel前端/后端、MariaDB、Caddy。

Trojan Panel后端采用Go开发，Trojan Panel前端采用Vue.js。使用MariaDB而不是MySQL，为了占更少的内存，而且功能也足够用。Caddy可以自动申请/续签证书。综上，这是占内存最小而且不需要自己手动申请/续签证书的轻量级方案。实测，把所有服务器都部署完，1H1G的服务器足够用。

# 相关视频

[推荐一块开源免费的Trojan控制面板+详细安装教程](https://www.youtube.com/watch?v=GpYL79lT8Eg)

[推荐一个跨平台客户端 支持SS/SSR/Trojan/Trojan-go节点](https://www.youtube.com/watch?v=GpYL79lT8Eg)

[这个开源免费的Trojan控制面板又更新了](https://www.youtube.com/watch?v=IxK-CUk7ais)