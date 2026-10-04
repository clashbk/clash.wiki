# 最新 Clash Meta for Android 使用教程快速入门篇

Clash Meta For Android是基于Clash Meta(mihomo)内核的Android系统即安卓手机系统的代理工具图形客户端，功能强大且支持多种代理协议，如Shadowsocks (SS)、ShadowsocksR (SSR)、Trojan、V2Ray等科学上网代理协议。通过本文2025最新使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![Clash Meta for Android 从入门到精通](./assets/1733025885-ClashMetaforAndroid-1024x538.jpg) Clash Meta for Android 从入门到精通

## 软件简介

Clash Meta for Android是一款功能强大的Android平台上的代理工具，是继Clash for Android停更后目前还在更新的Clash Android安卓系统Clash客户端，它提供了丰富的功能，包括多种代理协议支持、自定义规则、智能路由等，用户可以轻松地管理和配置他们的网络代理设置，实现更安全和更灵活的网络连接。

## 界面预览

![Clash Meta for Android 主界面](./assets/1742442856-ClashMetaforAndroid-Interface-473x1024.jpg)

## 软件下载

### 官网下载

**Clash Meta for Android官网**下载地址：https://github.com/MetaCubeX/ClashMetaForAndroid/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

## 安装教程

安装教程很简单，下载完后获得文件为 cmfa_x-x-x.apk 文件，如通用版本 `cmfa-2.11.7-meta-universal-release.apk` ，其中后缀 .apk 为安卓系统的安装包，然后点击安装即可，十分简单。

## 节点

节点即软件中的**服务器**，在使用之前，首先需要添加一个 **Clash Meta for Android 节点** 即服务端才能使用代理上网功能。

### 免费节点

由于软件支持Shadowsocks(SS)、ShadowsocksR(SSR)、Socks、Snell、V2Ray、Trojan等代理协议，如需**免费节点**可以使用搜索引擎搜索。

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

![Clash Meta for Android 配置界面](./assets/1742442787-ClashMetaforAndroid-Config-945x1024.jpg)  

点击软件右上角的 ➕ 键，添加配置文件，图下图所示，有两种添加配置文件的方式。

![Clash Meta for Android 创建配置](./assets/1742442843-ClashMetaforAndroid-Config-Mode-473x1024.jpg)

### 添加配置文件

添加配置文件一般有如下两种方式，如上图所示：

- 文件：从文件导入，即从配置文件所在文件夹导入
- URL：从URL导入，即从节点订阅连接获取配置

一般情况下，远程订阅地址（从URL导入）及本地配置文件（从配置文件所在文件夹导入）都由节点服务商提供。

#### 远程订阅地址

远程订阅地址即从 URL 导入，从订阅连接获取配置，这也是目前最流行的方式，如下图所示。

 ![Clash Meta for Android 从 URL 导入配置文件](./assets/1742442822-ClashMetaforAndroid-Config-add-from-URL-945x1024.jpg)  

#### 本地配置文件

本地配置文件即从文件导入，从配置文件所在文件夹导入，如下图所示。

![Clash Meta for Android 从文件导入配置文件](./assets/1742442805-ClashMetaforAndroid-Config-add-from-File-945x1024.jpg)

### 启用代理

在创建完Clash配置文件之后，就可以启动系统代理了，点击软件主界面最上方的已停止按钮启动系统代理，如下图所示。

![Clash Meta for Android 启用代理](./assets/1742442734-ClashMetaforAndroid-Start-945x1024.jpg)  

成功启用系统代理后，如下图所示。

![Clash Meta for Android 成功启用代理](./assets/1742442756-ClashMetaforAndroid-Start-Success-473x1024.jpg)

### 切换代理节点

点击软件主界面的代理，进入Clash节点列表页面，选择合适的节点并选中连接，如下图所示。

![Clash Meta for Android 切换节点](./assets/1742442870-ClashMetaforAndroid-Proxy-Server-945x1024.jpg)  

### 切换代理模式

在上图中的代理页面，点击左上角的`图标`，在弹出的窗口中点击`模式`，即可切换代理模式，如下图所示。  ![Clash Meta for Android 切换代理模式](./assets/1742442768-ClashMetaforAndroid-Change-Proxy-Mode-945x1024.jpg)

Clash代理模式一共有三种，分别是直连模式、全局模式、规则模式、脚本模式。

- 直连模式：所有请求直接发往目的地，即不使用代理
- 全局模式：所有请求直接发往代理服务器
- 规则模式：所有请求根据配置文件规则进行分流

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则模式` 即可。
