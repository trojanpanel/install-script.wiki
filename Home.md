# 介绍

Trojan Panel一键安装脚本，目前支持Trojan-gfw+Caddy+Web+TLS，并配有Web控制面板，支持数据库版节点集群和单机版节点。

所有服务基于Docker，容器化方便管理，服务包括Trojan-gfw，Trojan Panel前端/后端，MariaDB，Caddy。

Caddy是Go开发，可以自动申请证书。使用MariaDB而不是MySQL，也是为了占更少的内存，而且功能也足够用。Trojan Panel后端采用Go开发，Trojan Panel前端采用Vue.js，Trojan-gfw是C++开发。综上所述，这是占内存最小而且不需要自己续费证书的轻量级方案。实测，把所有服务器都部署完，1H1G的服务器足够用。

![ram](https://github.com/trojanpanel/install-script/blob/main/images/ram.png)

![trojan-panel-docker](https://github.com/trojanpanel/install-script/blob/main/images/trojan-panel-docker.png)