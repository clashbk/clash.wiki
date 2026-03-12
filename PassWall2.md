# 最新 PassWall2 使用教程快速入门篇

PassWall2 是 OpenWrt 软路由系统下的科学上网代理软件客户端，OpenWrt安装包名为 passwall2 ，相比较 PassWall 功能更强大且支持多种代理协议，如 HTTP、Hysteria、Hysteria2、Shadowsocks (SS)、ShadowsocksR (SSR)、sing-box、Socks5、Trojan、TUIC、V2Ray、WireGuard、Xray 等代理协议。通过本文2026最新 PassWall2 使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![PassWall2 从入门到精通](./assets/PassWall2-1024x538.jpg) PassWall2 从入门到精通

## 简介

PassWall2 是 OpenWrt 软路由系统下的科学上网代理软件客户端，OpenWrt软件包名为：`luci-app-passwall2`。

## 界面预览

[   ![PassWall2 主界面](./assets/1708669249-PassWall2-Interface-1024x683.jpg)  ](https://passwall2.org/wp-content/uploads/2024/02/1708669249-PassWall2-Interface.jpg)PassWall2 主界面

## PassWall2下载

### 官网下载

**PassWall2官网**下载地址：https://github.com/xiaorouji/openwrt-passwall2/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

## 节点服务器

节点服务器即软件中的节点列表(单台服务器)和节点订阅(订阅地址链接)，在使用之前，首先需要添加一个 PassWall2节点 即服务端才能使用代理上网功能，更多节点可参考[免费节点](https://github.com/free-nodes/v2rayfree)。

### 免费节点

由于软件支持HTTP、Hysteria、Hysteria2、Shadowsocks (SS)、ShadowsocksR (SSR)、sing-box、Socks5、Trojan、TUIC、V2Ray、WireGuard、Xray等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用，机场推荐购买：【 [ORYMI（点击注册）](https://orymi.net/#/register?code=rDsEp8Hf)】  免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay

## 添加节点

作为快速入门篇教程，本文主要讲述从节点订阅地址方式添加节点，一个有三个步骤，分别是复制节点订阅地址、导入节点订阅地址、开启系统代理。

### 步骤一：复制节点订阅地址

一般主流的服务商都会直接提供节点订阅地址链接，直接复制服务商提供的地址即可，如下图所示：

![1708674227 Subscription Interface Example 01](./assets/1708674227-Subscription-Interface-Example-01-1773281291279-3.jpg)

![1708674229 Subscription Interface Example 02](./assets/1708674229-Subscription-Interface-Example-02.jpg)

### 步骤二：导入节点订阅地址

点击菜单栏的`节点订阅`，随后在最底部点击`添加`按钮，如下图所示：

[   ![PassWall2 添加节点订阅地址链接](./assets/1708683359-passwall2-add-subscription-1024x856.jpg)  ](https://passwall2.org/wp-content/uploads/2024/02/1708683359-passwall2-add-subscription.jpg)添加节点订阅地址链接

在添加节点订阅页面，在`订阅备注`处输入机场名称，在`订阅网址`处粘贴从步骤一复制的节点订阅地址，开启自动更新订阅打【✔】随后点击保存并应用，如下图所示：

[   ![PassWall2 填写具体节点订阅信息](./assets/1708683408-passwall2-add-subscription-detail-1024x856.jpg)  ](https://passwall2.org/wp-content/uploads/2024/02/1708683408-passwall2-add-subscription-detail.jpg)填写具体节点订阅信息

### 步骤三：开启系统代理

点击主菜单的`节点列表`，可以看到之前添加的所有服务器列表，选择一个合适的服务器节点，点击使用即可，如下图所示：

[   ![PassWall 节点服务器列表](./assets/1708684553-passwall2-add-subscription-success-1024x856.jpg)  ](https://passwall2.org/wp-content/uploads/2024/02/1708684553-passwall2-add-subscription-success.jpg)节点服务器列表

最后点击主菜单的基本设置，可以看到Core显示运行中，节点服务器就是上图选择的节点，代表开启系统代理成功，如下图所示：

[   ![PassWall2 系统代理状态](./assets/1708684653-passwall2-status-ok-1024x856.jpg)  ](https://passwall2.org/wp-content/uploads/2024/02/1708684653-passwall2-status-ok.jpg)系统代理状态

开启系统代理后，打开浏览器，先打开一个无痕窗口（排除插件干扰）访问一下 Google 看能否正常访问。如果 Google 访问正常那说明代理配置没问题，至此就可以开始正式使用代理来进行上网了。

- Google地址：https://www.google.com/