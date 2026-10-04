# 最新 sing-box 使用教程快速入门篇

sing-box 是一款全平台的网络代理软件客户端，在 Windows、iOS、Android、macOS都有相应的图形客户端，支持多种代理协议，如 Hysteria, Shadowsocks (SS), Trojan 等代理协议。通过本文 2026 最新 sing-box 使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。

![sing-box](./assets/1704389038-sing-box-1024x538-1780405128982-1-1780406841662-1.jpg)sing-box从入门到精通

## sing-box 简介

Sing Box 是一款新兴的网络代理工具，被誉为网络代理平台的“瑞士军刀”。它与其他知名的网络代理工具如 v2ray 和 clash 相比较，提供了更加丰富的协议支持和灵活的配置选项。Sing-Box 是 iOS 平台上少数免费的代理应用。

### 优势

- 丰富的协议支持：Sing-Box支持众多协议，包括但不限于Shadowsocks、Vmess、Trojan、Naive、Hysteria、ShadowTLS、Tun、Redirect、TProxy、Socks、HTTP等。
- 易于安装与管理：Sing-Box提供了一键安装的便利，可以通过简单的命令行操作快速部署和管理服务。
- 高度定制的路由功能：Sing-Box允许用户根据需要设置复杂的路由规则，有效地管理网络流量。比如可以配置特定的规则来控制DNS流量或阻止广告。
- 适用于多种平台：Sing-Box提供了对多个操作系统的支持，包括macOS、Windows、Linux、Android和iOS平台，这使得它能够满足不同用户的需求。
- 图形界面客户端：为了方便用户操作，Sing-Box提供了图形界面客户端，简化了配置和管理过程。
- 强大的性能和灵活性：Sing-Box的设计旨在为用户提供强大的网络代理性能，同时保持高度的灵活性和自定义能力，使其在各种网络环境中都能高效运作。

## 节点服务器

节点即软件中的服务器，在使用之前，首先需要添加一个**sing-box节点**即服务端才能使用代理上网功能。

### 免费节点

由于软件支持VMess、VLESS、Trojan、Socks、Shadowsocks等代理协议，如需[**免费节点**](https://clashgithub.com/)可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐购买：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnq

注：跳转链接可能会 **被墙** ，如多次打开失败，请使用代理打开

## 使用教程：windows系统

注意：目前已知会影响singbox客户端正常工作的软件有：360桌面助手/虚拟桌面、卡巴斯基及其他VPN代理工具，配置前请退出此类软件。

另外：360会提示是否阻止设置系统代理，请选择允许；部分版本的360和Windows defender会报毒误杀，请提前关闭、退出或加白名单。

客户端更新时间：2025/11/14，早于此日期安装的用户请从下面链接重新下载并配置。2025/11/14前安装的客户端可能会出现点击“启动/start”后无反应的现象

### 下载客户端

[SingBox-windows-amd64.zip](https://github.com/GUI-for-Cores/GUI.for.SingBox/releases/download/v1.24.1/GUI.for.SingBox-darwin-amd64.zip)

将客户端解压至文件夹中，运行singBox.exe(必须解压后再运行，直接双击运行会导致后续步骤失败)

![img](./assets/open-1780406841664-4.webp)

备注：此版本要求cpu至少为64位

### 导入订阅地址

从客户端中选择“快速开始”，将订阅地址粘贴进Remote Url框中，点击保存。

![img](./assets/paste-1780406841664-3.webp)

<details><summary><span>注意：保存后如出现以下subscription update fail黄色错误信息请手动更新订阅</span></summary><div><img src="./assets/error.webp" class="full-width" style="max-width: 100%; height: auto; width: 700px;"><p></p><img src="./assets/update.webp" class="full-width" style="max-width: 100%; height: auto; width: 700px;"></div></details>

### 启动

点击启动连接

360等程序提示有程序正在修改系统代理时，请务必选择“允许”

![img](./assets/start-1780406841664-2.webp)

连接成功

![img](./assets/success-1780406841664-5.webp)

<details><summary><span>常见问题：启动内核失败时，可能的解决方案</span></summary><div><ol style="list-style-type: decimal;"><li><p>确保已更新到最新的客户端版本</p></li><li><p>转到”订阅”标签页手动更新订阅成功后再尝试启动</p></li></ol><img src="./assets/update.webp" class="full-width" style="max-width: 100%; height: auto; width: 700px;"></div></details>

