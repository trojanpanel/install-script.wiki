# 介绍

一键安装Trojan Panel，一键安装Trojan-gfw+Caddy+Web+TLS，一键安装Trojan-go+Caddy+Web+TLS+Websocket，并配有Web控制面板，支持数据库版节点集群和单机版节点。

# 架构设计

所有服务基于Docker，容器化方便管理，服务包括Trojan-gfw/Trojan-go，Trojan Panel前端/后端，MariaDB，Caddy。

Caddy可以自动申请/续签证书。使用MariaDB而不是MySQL，为了占更少的内存，而且功能也足够用。Trojan Panel后端采用Go开发，Trojan Panel前端采用Vue.js。综上，这是占内存最小而且不需要自己申请/续签证书的轻量级方案。实测，把所有服务器都部署完，1H1G的服务器足够用。

![trojan-panel-docker](https://github.com/trojanpanel/install-script/blob/main/static/images/trojan-panel-docker.png)

# 性能测试

![ram](https://github.com/trojanpanel/install-script/blob/main/static/images/ram.png)

![free](https://github.com/trojanpanel/install-script/blob/main/static/images/free.png)