# 最新 Clash for Android 使用教程快速入门篇

Clash for Android是Android系统即安卓手机系统下的代理软件客户端，是代理工具Clash在Android系统的图形客户端，功能强大且支持多种代理协议，如Shadowsocks(SS)、ShadowsocksR(SSR)、Socks、Snell、V2Ray、Trojan等代理协议。通过本文2025最新Clash for Android使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。

![Clash for Android 从入门到精通](./assets/1663502297-ClashforAndroid-1024x538.jpg) Clash for Android 从入门到精通

## 简介

Clash for Android是一个使用Go语言编写，基于规则的跨平台代理软件核心程序。

Clash for Android是安卓系统上的一款Clash客户端。

## 界面预览

![Clash for Android 主界面](./assets/1707401888-ClashforAndroid-Interface-457x1024.jpg)

### 主要特性

- 具有/不具有身份验证的本地HTTP / HTTPS / SOCKS服务器。
- VMess，Shadowsocks，Trojan（实验性），Snell协议支持远程连接。支持UDP。
- 内置DNS服务器旨在最大程度地减少DNS污染攻击，并支持上游DoH / DoT。还支持伪IP。
- 基于域，GEOIP，IP CIDR或端口的规则，以将数据包转发到其他代理。
- 远程组允许用户实施功能强大的规则。支持自动回退，负载平衡或基于延迟的自动选择代理。
- 远程提供程序，允许用户远程获取代理/规则列表，而不是在配置中进行硬编码。

## 下载

### 官网下载

**Clash for Android官网**下载地址：https://github.com/Kr328/ClashForAndroid/releases 目前已删库，可至本站下载页面下载备份文件，新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本，可进入本站 [最新版 Clash for Adnroid 下载](https://github.com/clashbk/clash_for_android/releases/tag/2.5.12)页面获取更详细的信息。

#### 如何选择版本？

在官网下载地址中，有众多版本可供下载，以本文修改截止日为止最新稳定版本 `v 2.5.9` 为例，如下表所示，其中文件名当中的 `2.5.9` 为版本号，`.apk` 为Android安卓系统的安装包文件名，安装包文件名之前的是平台名称及包名称。

|                                           |                              |
| ----------------------------------------- | ---------------------------- |
| 文件名                                    | 说明                         |
| cfa-2.5.9-foss-arm64-v8a-release.apk      | 开源核心版 ARMv7 版本        |
| cfa-2.5.9-foss-armeabi-v7a-release.apk    | 开源核心版 ARMv8 版本        |
| cfa-2.5.9-foss-universal-release.apk      | 开源核心版 通用版本          |
| cfa-2.5.9-foss-x86-release.apk            | 开源核心版 X86 版本          |
| cfa-2.5.9-foss-x86_64-release.apk         | 开源核心版 X86 64位 版本     |
| cfa-2.5.9-premium-arm64-v8a-release.apk   | Android P 核心 ARMv8 版本    |
| cfa-2.5.9-premium-armeabi-v7a-release.apk | Android P 核心 ARMv7 版本    |
| cfa-2.5.9-premium-universal-release.apk   | Android P 核心 通用版本      |
| cfa-2.5.9-premium-x86-release.apk         | Android P 核心  X86 版本     |
| cfa-2.5.9-premium-x86_64-release.apk      | Android P 核心 X86 64位 版本 |
| Source code (zip)                         | 源文件压缩包 zip 版本        |
| Source code (tar.gz)                      | 源文件压缩包 tar.gz 版本     |

文件名中包含 `foss` 的为开源的，可以对软件进行二次编译，文件名中包含 `premium` 的为不开源的，无法对软件进行二次编译，一般使用下载 `foss` 通用版本即可。

### 谷歌应用商店下载

可以访问 Google Paly 即 Google 应用商店的朋友可以直接在商店搜索 `Clash for Android` 或打开应用商店地址：https://play.google.com/store/apps/details?id=com.github.kr328.clash 直接下载并在线安装。

![Clash for Android Google Play 界面](./assets/1681834570-Clash-for-Android-Google-Play-Snapshot-1024x683.jpg)

## 安装教程

安装教程很简单，如果是通过应用商店下载的，那么直接根据提示下载并安装即可，如果是通过官网下载或其他第三方下载的，下载完后获得文件为 cfa_x-x-x.apk 文件，其中后缀 .apk 为安卓系统的安装包，然后点击安装即可，十分简单。

## 节点

节点即软件中的**服务器**，在使用之前，首先需要添加一个 ***\*Clash for Android\**** **节点** 即服务端才能使用代理上网功能。

### 免费节点

由于软件支持Shadowsocks、ShadowsocksR、Socks、Snell、V2Ray、Trojan等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnqS

注：跳转链接可能会 **被墙** ，如多次打开失败，请先使用代理打开


### 自己搭建节点

如果对稳定性要求高且有一定的技术基础，推荐自己搭建节点，速度有保证且安全性也最高。

## 使用教程

软件安装完成后，启动即可进入软件主界面，点击`配置`进入配置界面，如下图所示。

![Clash for Android 配置界面](./assets/1707402973-ClashforAndroid-Config-915x1024.jpg)

点击软件右上角的 ➕ 键，添加配置文件，图下图所示，有两种添加配置文件的方式。

![Clash for Android 创建配置](./assets/1707403094-ClashforAndroid-Config-Mode-457x1024.jpg)

### 添加配置文件

添加配置文件一般有如下两种方式，如上图所示：

- 文件：从文件导入，即从配置文件所在文件夹导入
- URL：从URL导入，即从节点订阅连接获取配置

一般情况下，远程订阅地址（从URL导入）及本地配置文件（从配置文件所在文件夹导入）都由节点服务商提供。

#### 远程订阅地址

远程订阅地址即从 URL 导入，从订阅连接获取配置，这也是目前最流行的方式，如下图所示。

![Clash for Android 从 URL 导入配置文件](./assets/1707403131-ClashforAndroid-Config-add-from-URL-915x1024.jpg)

#### 本地配置文件

本地配置文件即从文件导入，从配置文件所在文件夹导入，如下图所示。

![Clash for Android 从文件导入配置文件](./assets/1707403154-ClashforAndroid-Config-add-from-File-915x1024.jpg)

### 启用代理

在创建完Clash配置文件之后，就可以启动系统代理了，点击软件主界面最上方的已停止按钮启动系统代理，如下图所示。

![Clash for Android 启用代理](./assets/1707403401-ClashforAndroid-Start-915x1024.jpg)

### 切换代理节点

点击软件主界面的代理，进入Clash节点列表页面，选择合适的节点并选中连接，如下图所示。

![Clash for Android 切换节点](./assets/1707404080-ClashforAndroid-Proxy-Server-915x1024.jpg)

### 切换代理模式

在上图中的代理页面，点击左上角的`图标`，在弹出的窗口中点击`模式`，即可切换代理模式，如下图所示。

![Clash for Android 切换代理模式](./assets/1707406117-ClashforAndroid-Change-Proxy-Mode-915x1024.jpg)

Clash代理模式一共有四种，分别是直连模式、全局模式、规则模式、脚本模式。

- 规则模式：所有请求根据配置文件规则进行分流
- 全局模式：所有请求直接发往代理服务器
- 直连模式：所有请求直接发往目的地，即不使用代理
- 脚本模式：所有请求根据脚本文件规则进行分流

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则模式` 即可。