# 最新 Surge 使用教程快速入门篇

Surge是iOS及macOS平台下一款网络代理软件客户端，同时支持苹果电视操作系统Apple TV OS，支持翻墙协议有HTTP、HTTPS、Hysteria2、Shadowsocks (SS)、Snell、Socks5、Socks5 Over TLS、SSH、Trojan、TUIC、TUIC V5、V2Ray、WireGuard等科学上网协议。通过本文2026最新Surge使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![Surge 从入门到精通](./assets/1760937696-Surge-1024x538.jpg) Surge 从入门到精通

## 简介

Surge是iOS及macOS平台下一款网络代理软件客户端，同时支持苹果电视操作系统Apple TV OS，支持翻墙协议有HTTP、HTTPS、Hysteria2、Shadowsocks (SS)、Snell、Socks5、Socks5 Over TLS、SSH、Trojan、TUIC、TUIC V5、V2Ray、WireGuard等科学上网协议。

## 界面预览

![Surge 主界面](./assets/1761463936-Surge-Interface-cn-471x1024.jpg)主界面

## 下载

### 官网下载

**Surge官网**下载地址：https://apps.apple.com/us/app/surge-5/id1442620678 ，也可使用非大陆区苹果 Apple Store 直接下载，推荐使用美区 Apple ID 登录后在美区 Apple Store 下载，自己动手注册即可，无须付费购买账户，详见[免费美区 Apple ID 申请注册教程](https://clashgithub.com/usa-apple-id.html)。

![Surge App Store 页面](./assets/1761371148-Surge-Apple-Store-Snapshot.jpg)App Store 页面

### 购买价格

| 区域           | 价格          | 直达                                                         |
| -------------- | ------------- | ------------------------------------------------------------ |
| 美区 App Store | USD 0.00 免费 | [美区 App Store 下载 Surge](https://apps.apple.com/us/app/surge-5/id1442620678) |
| 港区 App Store | HKD 0.00 免费 | [港区 App Store 下载 Surge](https://apps.apple.com/hk/app/surge-5/id1442620678) |

不同区域应用商店购买 Surge 价格

### 免费共享账号

[点击前往](https://idshare001.me/goso.html)   **如因自己操作不当，导致的任何损失，由用户自行承担。 **

## 安装教程

直接使用外区 Apple ID 登录 App Store 后，使用搜索功能找到软件直接购买下载安装即可，如下图所示。

![Surge App Store 购买下载安装界面](./assets/1761372626-Surge-Apple-Store-Snapshot-Buy-471x1024.jpg)App Store 购买下载安装界面

## 服务器节点

在使用之前，首先需要添加一个 **Surge节点** 即服务端才能使用代理上网功能，更多节点可点击进入：[免费节点](https://github.com/free-nodes/v2rayfree)。

### 免费节点

由于软件支持HTTP、HTTPS、Hysteria2、Shadowsocks (SS)、Snell、Socks5、Socks5 Over TLS、SSH、Trojan、TUIC、TUIC V5、V2Ray、WireGuard等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐购买：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnq

注：跳转链接可能会 **被墙** ，如多次打开失败，请使用代理打开

## 使用教程

### 配置列表

点击软件右上角的图标进入配置列表，如下图所示：

![Surge 配置列表](./assets/1761556847-Surge-Profiles-Enter-471x1024.jpg)配置列表

在配置列表页面，点击`从URL下载配置`导入配置文件，如下图所示：

 ![Surge 从URL下载配置](./assets/1761556853-Surge-Profiles-Enter-Import-Download-Profile-from-URL-471x1024.jpg)从URL下载配置

在弹出的窗口中输入配置链接即节点订阅链接即可，如下图所示：

![Surge 输入节点订阅链接](./assets/1761556859-Surge-Profiles-Enter-Import-Download-Profile-from-URL-Enter-471x1024.jpg)输入节点订阅链接

成功导入配置文件后如下图所示，可以重命名为好记的文件，如下图所示：

![Surge 重命名配置文件](./assets/1761556864-Surge-Profiles-Enter-Rename-471x1024.jpg)重命名配置文件

### 启用代理

在成功添加导入配置列表并选择配置列表之后，点击软件主最底部`首页`选项卡，可以看到最左上角已启用刚刚添加的配置文件，直接点击右边的`启动`按钮即可启用代理，如下图所示：

![Surge 启用代理](./assets/1761556830-Surge-Start-Proxy-471x1024.jpg)启用代理

### 出站模式

在软件`首页`选项卡，可以在最顶部看到出站模式，默认为规则模式，在成功启动并连接代理服务器后，直接点击`出站模式`就可以进行切换，如下图所示：

![Surge 出站模式](./assets/1761556841-Surge-Outbound-Mode-471x1024.jpg)出站模式

软件一共支持三种出站模式，分别是规则模式、全局模式、直连模式。

- 直接连接：所有请求直接发往目的地，即不使用代理
- 全局代理：所有请求直接发往代理服务器
- 规则模式：所有请求根据配置文件规则进行分流

全局代理可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则模式` 即可。

### 切换代理

点击出站模式下`的代理服务器`按钮，如下图所示：

![Surge 代理服务器](./assets/1761556878-Surge-Proxy-Server-471x1024.jpg)代理服务器

可以看到有很多节点，点击任意节点即可切换代理节点服务器，如下图所示：

![Surge 切换代理节点服务器](./assets/1761556871-Surge-Proxy-Group-471x1024.jpg)切换代理节点服务器





