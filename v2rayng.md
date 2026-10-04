# 最新 v2rayNG 使用教程快速入门篇

v2rayNG是Android系统即安卓手机系统下的代理软件客户端，功能强大且支持多种代理协议，如Fragment、Hysteria、Hysteria2、Shadow-TLS、Shadowsocks、Shadowsocks-2022、SSH、Trojan、TUIC、VLESS、VLESS-Reality、VLESS-Visison、VLESS-XTLS、VMess、WireGuard、XHTTP等代理协议。通过本文2026最新v2rayNG使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![v2rayNG从入门到精通](./assets/1656358032-v2rayNG-1024x538.jpg) v2rayNG从入门到精通

V2RayNG 是一个基于 V2Ray 内核的 Android 应用，适用于安卓手机及支持部分基于安卓TV系统的电视或者电视盒子。

## 界面预览

   ![v2rayNG Google Play 界面](./assets/1663176298-v2rayNG-Google-Play-Snapshot-1024x683.jpg)  Google Play 界面

## v2rayNG 下载

### 官网下载

**v2rayNG官网**下载地址：https://github.com/2dust/v2rayNG/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

### 谷歌应用商店下载

可以访问 Google Paly 即 Google 应用商店的朋友可以直接在商店搜索 v2rayNG 或打开应用商店地址：https://play.google.com/store/apps/details?id=com.v2ray.ang 直接下载并在线安装。

## 安装教程

安装教程很简单，如果是通过应用商店下载的，那么直接根据提示下载并安装即可，如果是通过官网下载或其他第三方下载的，下载完后获得文件为 `v2rayNG_x.x.x.apk` 文件，其中后缀 `.apk` 为安卓系统的安装包，`x.x.x` 代表版本号，然后点击安装即可，十分简单。

安装完后，打开软件进入主界面，即配置文件界面，如下图所示。

   ![v2rayNG 主界面](./assets/1707367800-v2rayNG-Interface-457x1024.jpg)  v2rayNG 主界面

## 节点

节点即软件中的**配置文件**，在使用之前，首先需要添加一个 **v2rayNG节点** 即服务端才能使用代理上网功能。

### 免费节点

由于软件支持Fragment、Hysteria、Hysteria2、Shadow-TLS、Shadowsocks、Shadowsocks-2022、SSH、Trojan、TUIC、VLESS、VLESS-Reality、VLESS-Visison、VLESS-XTLS、VMess、WireGuard、XHTTP等代理协议，如需**[免费节点](https://clashgithub.com/)**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。推荐搬瓦工官方机场 [Just My Socks](https://jmsnode.com/)支持 Shadowsocks 及 V2Ray 协议，并且有多个数据中心及套餐可选。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐购买：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】 免费20g流量，免费观看netflix、disney+、primevideo、hbomax 九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】 150G/9元/月 解锁流媒体及ChatGPT等AI 九折优惠码：3UJuVnq

注：跳转链接可能会 **被墙** ，如多次打开失败，请使用代理打开

## 添加配置文件

获得节点服务器信息后，就可以开始添加配置文件了，点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，如上图 V2rayNG 主界面所示，根据不同的节点添加不同的节点服务器配置文件。

   ![v2rayNG 添加配置文件](./assets/1707373922-v2rayNG-add-Config-File-915x1024.jpg)  添加配置文件

### 扫描二维码

首先从电脑打开服务器节点的二维码图片或者把二维码图片保存至手机，然后点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择扫描二维码，扫描电脑屏幕上的二维码或选择从手机相册打开二维码图片扫描配置文件二维码即可导入节点信息，如下图所示。

   ![v2rayNG 添加配置文件扫描二维码](./assets/1707373947-v2rayNG-add-Server-from-QRcode-915x1024.jpg)  添加配置文件扫描二维码

### 从剪贴板导入

首先复制节点服务器的连接地址，不同协议的地址如下所示。

- VMESS服务器即v2Ray节点地址：`vmess://`
- VLESS服务器即Xray节点地址：`vless://`
- Shadowsock服务器节点地址：`ss://`
- Socks服务器节点地址：`socks5://`
- Trojan服务器节点地址：`trojan://`

注意一定要复制全。

然后点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择从剪贴板导入配置文件即可，如下图所示。

   ![v2rayNG 添加配置文件从剪贴板导入](./assets/1707373987-v2rayNG-add-Server-from-Clipboard-915x1024.jpg)  添加配置文件从剪贴板导入

### 手动输入[Vmess]

配置**V2Ray节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[Vmess]`即可，如下图所示。

   ![v2rayNG 添加配置文件V2Ray 节点 Vmess 信息](./assets/1707374028-v2rayNG-add-Server-VMess-Server-915x1024.jpg)  添加配置文件V2Ray节点Vmess信息

在弹出的窗口中手动输入 V2Ray 节点信息，即可配置 V2Ray 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 V2Ray 代理服务器。

### 手动输入[VLESS]

配置**Xray节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[VLESS]`即可，如下图所示。

   ![v2rayNG 添加配置文件 Xray 节点 VLESS 信息](./assets/1707374053-v2rayNG-add-Server-VLESS-Server-915x1024.jpg)  添加配置文件Xray节点VLESS信息

在弹出的窗口中手动输入 Xray 节点信息，即可配置 Xray 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 Xray 代理服务器。

### 手动输入[Shadowsocks]

配置**Shadowsocks节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[Shadowsocks]`即可，如下图所示。

   ![v2rayNG 添加配置文件 Shadowsocks 节点信息](./assets/1707374113-v2rayNG-add-Server-Shadowsocks-Server-915x1024.jpg)  添加配置文件Shadowsocks节点信息

在弹出的窗口中手动输入 Shadowsocks 节点信息，即可配置 Shadowsocks 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 Shadowsocks 代理服务器。

### 手动输入[Socks]

配置**Socks节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[Socks]`即可，如下图所示。

   ![v2rayNG 添加配置文件 Socks 节点信息](./assets/1707374135-v2rayNG-add-Server-Socks-Server-915x1024.jpg)  添加配置文件Socks节点信息

在弹出的窗口中手动输入 Socks 节点信息，即可配置 Socks 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 Socks 代理服务器。

### 手动输入[Trojan]

配置**Trojan节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[Trojan]`即可，如下图所示。

   ![v2rayNG 添加配置文件 Trojan 节点信息](./assets/1707374158-v2rayNG-add-Server-Trojan-Server-915x1024.jpg)  添加配置文件Trojan节点信息

在弹出的窗口中手动输入 Trojan 节点信息，即可配置 Trojan 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 Trojan 代理服务器。

### 手动输入[Wireguard]

配置**Wireguard节点**，通过点击软件主界面右上角的 ➕ 号按钮即可出现添加配置文件选项，选择`手动输入[Wireguard]`即可，如下图所示。

![v2rayNG 添加配置文件 Wireguard 节点信息](./assets/1707374176-v2rayNG-add-Server-Wireguard-Server-915x1024.jpg) 添加配置文件Wireguard节点信息

在弹出的窗口中手动输入 Wireguard 节点信息，即可配置 Wireguard 服务器信息，然后点击右上角的 ✔ 按钮，即可添加 Wireguard 代理服务器。

### 订阅地址方式

软件支持直接使用机场订阅链接来添加节点信息，如下图所示点击软件主界面左上角`三道杠`按钮，在弹出窗口进入系统设置界面，然后点击订阅设置，如下图所示。

   ![v2rayNG 系统设置界面订阅分组设置](./assets/1707374197-v2rayNG-System-Subscription-915x1024.jpg)  系统设置界面订阅分组设置

在弹出的订阅设置主界面，点击右上角的 ➕ 号按钮即可出现添加订阅界面，在备注处输入自己能区分这个订阅节点的内容，然后在地址(url)处输入订阅地址，最后点击右上角的 ✔ 按钮，即可添加订阅地址，如下图所示。

   ![v2rayNG 订阅分组设置添加订阅配置文件](./assets/1707374229-v2rayNG-System-Subscription-Setting-915x1024.jpg)  订阅分组设置添加订阅配置文件

最后也是最重要的一步，返回到软件主界面，然后点击最右上角的`三束点`按钮，在弹出界面选择更新订阅，如下图所示。

   ![v2rayNG 订阅分组设置更新订阅](./assets/1707374249-v2rayNG-System-Subscription-Update-915x1024.jpg)  订阅设置更新订阅

至此，通过订阅地址方式添加代理服务器就成功了，如果是通过订阅地址添加的节点服务器，会在当前节点的列表右上角显示刚才添加订阅设置时候输入的备注，如下图所示。

   ![v2rayNG 订阅分组设置更新订阅成功](./assets/1707374269-v2rayNG-System-Subscription-Update-Success-457x1024.jpg)  订阅设置更新订阅成功

### 自定义配置

因自定义配置较为复杂，本快速入门教程不在此过多讨论。

## 使用教程

### 代理服务器

在软件的主界面中可以看到自己通过手动添加或者订阅设置添加的所有代理服务器列表，其中每一条代理服务器最右边的竖条代表选定服务器的状态，其中`灰色`代表未选中，`绿色`代表选中，如下图所示。

   ![v2rayNG 配置文件状态](./assets/1707374297-v2rayNG-Node-Status-457x1024.jpg)  配置文件状态

每一条代理服务器的操作都可以在这里进行，右边三个图标分别代表分享节点服务器、编辑节点服务器、删除节服务器，如下图所示。

   ![v2rayNG 配置文件操作](./assets/1707374319-v2rayNG-Node-Config-457x1024.jpg)  配置文件操作

#### 启动代理服务器

点击软件主界面右小角的 V 字图标启动代理，首次配置会提示是否创建代理，即软件界面中的网络链接请求，点击确定启动，如下图所示。

   ![v2rayNG 启动代理服务器](./assets/1707374344-v2rayNG-Node-Start-915x1024.jpg)  启动代理服务器

启动成功后，主界面右下角的软件图标会变色代表启动成功，如下图所示。

![v2rayNG 启动成功](./assets/1707374365-v2rayNG-Node-Start-Success-457x1024.jpg) 启动成功

#### 切换代理服务器

在有多条代理服务器的时候，只需要直接点击想要链接的那条代理服务器，即可切换代理服务器，无论是未链接状态还是已链接状态，都可以进行切换。

#### 分享代理服务器

可点击分享节点服务器图标，可直接生成二维码进行分享，也可以导出当前节点至剪切板，然后通过上面的从剪贴板操作导入节点服务器，如下图所示。

   ![v2rayNG 分享代理服务器](./assets/1707374389-v2rayNG-Node-Share-915x1024.jpg)  分享代理服务器

#### 编辑代理服务器

编辑代理服务器和添加代理服务器原理一样，就不做阐述了。

#### 删除代理服务器

点击删除节点服务器图标，即可删除代理服务器。

### 路由设置

路由设置的原理是将入站数据按需求由不同的出站链接发出，从而达到按需代理的目的。这一功能的常见用法的分流国内外流量，可以通过内部机制判断不同地区的流量，然后将他们发送到不同的出站代理，在v2rayNG中，有三种路由配置可以设置，分别是域名策略、自定义规则、预定义规则。

#### 域名策略

在域名策略中，系统一共内置了三种域名策略可以选择。

- Asls
- IPIfNonMatch
- IPOnDemand

根据不同的需求选择合适的域名策略，一般默认即可。

#### 自定义规则

在自定义规则中，可通过自定义来设置需要代理的网址或IP、直连的网址或IP、阻止的网址或IP，从而达到个性化的代理需求。

#### 预定义规则

新手推荐使用这个，在预定义规则中，系统已经内置好了不同的路由规则。

- 全局代理
- 绕过局域网地址而后代理
- 绕过大陆地址而后代理
- 绕过局域网及大陆地址而后代理
- 全局直连

根据不同的需求选择合适的预定义规则，一般选择`绕过局域网及大陆地址而后代理`。

## 常见问题

### 支持哪些代理协议？

支持Fragment、Hysteria、Hysteria2、Shadow-TLS、Shadowsocks、Shadowsocks-2022、SSH、Trojan、TUIC、VLESS、VLESS-Reality、VLESS-Visison、VLESS-XTLS、VMess、WireGuard、XHTTP等代理协议。

### 与 V2rayN 的关系？

v2rayNG 桌面版名为 v2rayN，可移步至 v2rayN 下载并查看详细教程。

更多有关软件的问题可查看常见问题。