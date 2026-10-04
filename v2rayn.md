# 最新 V2rayN 使用教程快速入门篇    
v2rayN是Windows系统下的代理软件客户端，功能强大且支持多种代理协议，如VMess、VLESS、Trojan、Socks、Shadowsocks等代理协议。通过本文2023最新v2rayN使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。

![v2rayN从入门到精通](./assets/4323677511bb177e05dbf43f12b455aa.jpeg)v2rayN从入门到精通

## 界面预览

![v2rayN主界面](./assets/a452eeebb991c955141866a32e2248cc.jpeg)主界面

## 下载

### 官网下载

**v2rayN官网**下载地址：https://github.com/2dust/v2rayN/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

## 安装教程

### 软件目录

下载完成后，找到合适的目录，推荐安装在非系统盘，解压压缩包，解压后的目录如下图所示。![v2rayN安装目录文件](./assets/df4fdafd5e511b879c2e489f8add5bd2.jpeg)

安装目录

单击鼠标右键以管理员身份运行 `v2rayN.exe` 即可开始使用，程序启动后会最小化到任务右小角的托盘，鼠标双击蓝色的 `V` 字小图标，即可打开软件的主界面。

### 图标说明

不同状态下软件的图标颜色是不一样的，参考下表图标颜色说明。

| 图标                                                         | 软件状态         | 说明                                                         |
| ------------------------------------------------------------ | ---------------- | ------------------------------------------------------------ |
| [![最新 v2rayN 使用教程快速入门篇](./assets/0d3d488abe55567c5f5735a8c7913caa.jpeg)](https://v2rayn100.com/wp-content/uploads/replace/0d3d488abe55567c5f5735a8c7913caa.jpeg) | 清除系统代理     | 每次启动/重启服务的时候，强制把windows系统(ie)的代理清除掉。 |
| [![最新 v2rayN 使用教程快速入门篇](./assets/4495155fec7af4d88656b4c69b755790.jpeg)](https://v2rayn100.com/wp-content/uploads/replace/4495155fec7af4d88656b4c69b755790.jpeg) | 自动配置系统代理 | 每次启动/重启服务的时候，强制设定windows系统(ie)的代理。     |
| [![最新 v2rayN 使用教程快速入门篇](./assets/859ec74e7bcf4a411ec844c646f928f2.jpeg)](https://v2rayn100.com/wp-content/uploads/replace/859ec74e7bcf4a411ec844c646f928f2.jpeg) | 不改变系统代理   | 每次启动/重启服务的时候，什么都不做。作用就是保留其他软件设定的代理。 |

图标状态说明

## 节点

节点即软件中的服务器，在使用之前，首先需要添加一个**v2rayN节点**即服务端才能使用代理上网功能。

### 免费节点

由于软件支持VMess、VLESS、Trojan、Socks、Shadowsocks等代理协议，如需[**免费节点**](https://clashgithub.com/)可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐购买：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnq

注：跳转链接可能会 **被墙** ，如多次打开失败，请使用代理打开

## 添加服务器

获取节点服务器信息后，就可以开始添加服务器了，点击软件主界面的服务器，根据不同的节点添加不同的节点服务器。

![v2rayN添加服务器主界面](./assets/95ddd8c2203c75016c386b8fc078b811.jpeg)服务器设置

### 订阅设置教程

一些代理机场往往会提供一个订阅地址，就可以使用订阅方式导入节点信息，点击软件主界面的`订阅`，`订阅设置`，在`地址（url）部分`粘贴订阅地址，点击添加，然后点击确定。

![v2rayN订阅分组](./assets/c5de0f409383061bd6bce472b3ff720b.jpeg)订阅设置

随后在弹窗的窗口中，输入别名，在`可选地址(Url)`部分粘贴订阅地址，点击添加，然后点击确定，如下图所示：

![v2rayN添加订阅分组](./assets/7a22378f9e72ec8c78f1613ac3efcc12.jpeg)

添加完成后，点击软件主界面的`订阅分组`，然后点击更新全部订阅(不通过代理)即可成功使用订阅地址添加节点信息，如下图所示：

随后在弹窗的窗口中，输入别名，在`可选地址(Url)`部分粘贴订阅地址，点击添加，然后点击确定，如下图所示：

[![v2rayN订阅分组设置](./assets/5c6354e3d8b052acae718ee0122edd1c.jpeg)](https://v2rayn100.com/wp-content/uploads/replace/5c6354e3d8b052acae718ee0122edd1c.jpeg)

### 剪贴板导入教程

首先复制节点服务器的连接地址，不同协议的地址如下所示。

- VMESS服务器即v2Ray节点地址：`vmess://`
- VLESS服务器即Xray节点地址：`vless://`
- Shadowsock服务器节点地址：`ss://`
- Socks服务器节点地址：`socks5://`
- Trojan服务器节点地址：`trojan://`

单机鼠标右键复制或者使用键盘快捷键 `Ctrl+C` 复制节点地址，注意一定要复制全。

![从剪贴板导入批量URL](./assets/0395a5e939d76bbde25a99549a297327.jpeg)从剪贴板导入批量URL

然后点击软件主界面的`服务器`，选择**从剪贴板导入批量URL**即可导入节点信息，如上图所示。

### 扫描屏幕二维码教程

首先打开服务器节点的二维码图片，然后打开软件，点击软件主界面的`服务器`，选择**扫描屏幕上的二维码**即可导入节点信息，如下图所示。

![扫描屏幕上的二维码](./assets/e06115933138eabe5bc6db9097c22938.jpeg)扫描屏幕上的二维码

### 配置V2Ray节点

点击软件主界面的`服务器`，选择 `添加[VMess]服务器`，如下图所示。

![v2rayN添加服务器添加V2Ray节点](./assets/d1f19ece9e89bd16ce2f0b5839921488.jpeg)添加V2Ray节点

在添加窗口输入V2Ray节点信息，即可配置V2Ray服务器信息，然后点击确定保存，如下图所示。

![v2rayN添加服务器添加V2Ray节点](./assets/d1f19ece9e89bd16ce2f0b5839921488.jpeg)配置V2Ray节点信息

### 配置Xray节点

点击软件主界面的`服务器`，选择 `添加[VLESS]服务器`，如下图所示。

![v2rayN添加服务器添加Xray节点](./assets/d3c2e7707a37900dff73518ddaefed81.jpeg)添加Xray节点

在添加窗口输入Xray节点信息，即可配置Xray服务器信息，然后点击确定保存，如下图所示。

![配置Xray节点信息](./assets/bde62ed87ed5aa4bb4c5223b3322dde0.jpeg)配置Xray节点信息

### 配置Shadowsocks节点

点击软件主界面的`服务器`，选择 `添加[Shadowsocks]服务器`，如下图所示。

![v2rayN添加服务器添加Shadowsocks节点](./assets/b0098999ddc474ae7456876a07128978.jpeg)添加Shadowsocks节点

在添加窗口输入Shadowsocks节点信息，即可配置Shadowsocks服务器信息，然后点击确定保存，如下图所示。

![配置Shadowsocks节点信息](./assets/25c79e982e2ba3ba36bd78fcb89cb65d.jpeg)配置Shadowsocks节点信息

### 配置Socks节点

点击软件主界面的`服务器`，选择 `添加[Socks]服务器`，如下图所示。

![v2rayN添加服务器添加Socks节点](./assets/5e3290e2eaf4cc7aceed60f0045d2e64.jpeg)添加Socks节点

在添加窗口输入Socks节点信息，即可配置Socks服务器信息，然后点击确定保存，如下图所示。

![配置Socks节点](./assets/7c0e1b8587e7d4d037878fefba3ce4d2.jpeg)配置Socks节点信息

### 配置Trojan节点

点击软件主界面的`服务器`，选择 `添加[Trojan]服务器`，如下图所示。

![v2rayN添加服务器添加Trojan节点](./assets/fc03c8b02e52a8b3e54b04abd715154f.jpeg)添加Trojan节点

在添加窗口输入Trojan节点信息，即可配置Trojan服务器信息，然后点击确定保存，如下图所示。

![配置Trojan节点信息](./assets/f86784d4dd91b5a9c70857c026121e25.jpeg)配置Trojan节点信息

### 配置Hysteria2节点

点击软件主界面的`服务器`，选择 `添加[Hysteria2]服务器`，如下图所示。

![v2rayN添加服务器添加Hysteria2节点](./assets/9451fe54d4b6e679e101801a89f92de4.jpeg)在添加窗口输入Hysteria2节点信息，即可配置Hysteria2服务器信息，然后点击确定保存，如下图所示。

### ![配置Hysteria2节点信息](./assets/4c3e0f8d7fbfc91cb638d184ed904698.jpeg)

### 配置Tuic节点

点击软件主界面的`服务器`，选择 `添加[Tuic]服务器`，如下图所示。

![v2rayN添加服务器添加Tuic节点](./assets/c61c085a26711e1f5cba90a7e20819d4.jpeg)

在添加窗口输入Tuic节点信息，即可配置Tuic服务器信息，然后点击确定保存，如下图所示。

## ![配置Tuic节点信息](./assets/cb31a198bda9c3d2bfacd29cfe5dd502.jpeg)

## 使用教程

在添加完节点信息后，开启系统代理并选择路由模式，即可开始使用代理服务器上网了，如下面**系统代理**及**路由模式**章节所述。

### 选择节点

在软件主界面选择任意节点，单击鼠标右键，在弹出的窗口中扎到设为活动服务器即可选择节点，如下图所示，然后开启系统代理即可，也可以选择任意节点，双击鼠标左键选择节点。

![v2rayN选择节点](./assets/4961ba15651b4372000fae0771856e37.jpeg)

### 系统代理

按照上面的配置教程配置完服务器（节点）后，需要设置系统代理才能让浏览器支持科学上网功能，在任务栏右下角系统托盘找到软件的图标，在图标上**单击鼠标右键**，找到**系统代理**，点击**自动配置系统代理**，此时软件的图标会标称**红色**，至此就可以开始使用了，打开 [Google](https://www.google.com/) 试试能不能访问吧。

![v2rayN自动配置系统代理](./assets/3c9de1a6ad7f4638af2f9f598df03205.jpeg)自动配置系统代理

### 路由模式

路由的功能是将入站数据按需求由不同的出站连接发出，以达到按需代理的目的。这一功能的常见用法是分流国内外流量，可以通过内部机制判断不同地区的流量，然后将它们发送到不同的出站代理，有以下三种路由模式可以选择。

- 白名单(Whitelist)模式：只是白名单内的网站通过节点服务器代理上网
- 黑名单(Blacklist)模式：除了黑名单内的网站，其余网站都通过节点服务器代理上网
- 全局(Global)模式：所有网站通过节点服务器代理上网

根据不同的需求选择合适的路由模式，一般选择白名单模式。

![v2rayN路由模式](./assets/2ebd40ced9c5dc3171b846b9bc22ac8a.jpeg)路由模式

### 开机自动启动

在点击软件主界面的`设置`，点击参数设置进入参数设置页面后，选择`v2rayN设置`标签页，勾选上开机自动启动复选框，然后点击确认，如下图所示。

![v2rayN设置参数设置](./assets/26660cdbefcbfac89e3e7364be9e9eb6.jpeg)设置开机自启动

进入参数设置后，选择`v2rayN设置`标签页，勾选上开机自动启动复选框，然后点击确认，如下图所示。

## ![v2rayN设置开机自启动](./assets/652c16a0f9756f492c71776d4384e12a.jpeg)

## 更新教程

可在线自动更新软件、v2fly-Core、Xray-Core、Geo files，通过点击软件主界面的`检查更新`进行在线更新，如下图所示。

![v2rayN检查更新](./assets/dbce9cae03ce7e0f310fc1d95bb839e8.jpeg)检查更新