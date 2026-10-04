# 最新 ClashX Meta 使用教程快速入门篇

ClashX Meta是基于Clash Meta(mihomo)内核macOS平台下一款网络代理软件客户端，功能强大且支持多种代理协议，如Shadowsocks (SS)、ShadowsocksR (SSR)、Trojan、V2Ray等科学上网代理协议。通过本文2025最新使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![ClashX Meta 从入门到精通](./assets/1732959097-clashxmeta-1024x538.jpg) ClashX Meta 从入门到精通

## 软件简介

ClashX Meta是一款功能强大的Mac平台上的代理工具，是继ClashX停更后目前还在更新的Clash Mac苹果电脑Clash客户端，它提供了丰富的功能，包括多种代理协议支持、自定义规则、智能路由等，用户可以轻松地管理和配置他们的网络代理设置，实现更安全和更灵活的网络连接。

## 界面预览

![ClashX Meta 概览](./assets/1742445371-ClashXMeta-Interface-Overview-1024x646.jpg)

![ClashX Meta 代理](./assets/1742445379-ClashXMeta-Interface-Proxies-1024x657.jpg)



## 软件下载

### 官网下载

**ClashX Meta官网**下载地址：https://github.com/MetaCubeX/ClashX.Meta/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本，也可至本站[最新版ClashX Meta下载](https://clashxmeta.org/clashx-meta-download/)，下载列表中文件名为 `clashx.meta.zip` 的文件即是macOS系统的安装包文件，解压后得到安装文件 `ClashX Meta.app`，文件列表中其余两个文件为软件的源代码压缩包，分别为 `zip` 格式和 `tar.gz` 格式。

## 安装教程

软件的安装过程十分简单，在得到解压后的安装文件之后，直接将文件拖入`访达`的`应用程序`即可，如打开提示无法打开应用程序，如下图所示。

![ClashX Meta 无法打开提示](./assets/1742445483-ClashXMeta-Install-Notice.jpg)

点击控制台的`系统设置`，找到`隐私与安全性`，可以发现`已阻止使用“ClashX Meta.app”，因为来自身份不明的开发者。`提示，点击`仍要打开`，接下来输入系统密码即可，如下图所示。

![macOS 系统设置隐私与安全性](./assets/1742445397-ClashXMeta-Mac-Privacy-and-Security-1024x895.jpg)

接下来再次点击软件，在弹出的窗口点击`传统安装`，如下图所示。

![ClashX Meta 安装软件](./assets/1742445488-ClashXMeta-Install-Start.jpg)

安装过程中会让你输入系统密码，输入密码后即可安装成功，如下图所示。

![ClashX Meta 安装输入系统密码](./assets/1742445502-ClashXMeta-Install-Start-PassWord.jpg)

安装完成后会有提示更新，勾选`自动下载并安装更新`，然后点击`自动核查`即可，如下图所示。

![ClashX Meta 自动核查更新](./assets/1742445496-ClashXMeta-Install-Start-OK-Update.jpg)

随后菜单栏会出现软件的图标，如下图所示。

![ClashX Meta 状态栏图标](./assets/1742445411-ClashXMeta-Menu-Icon.jpg)

点击图标即可出现软件主菜单，如下图所示。

![ClashX Meta 主菜单](./assets/1742445416-ClashXMeta-Menu-Icon-Open.jpg)

## 节点

节点即软件中的**服务器**，在使用之前，首先需要添加一个 **ClashX Meta 节点** 即服务端才能使用代理上网功能。

### 免费节点

由于软件支持Shadowsocks(SS)、ShadowsocksR(SSR)、Socks、Snell、V2Ray、Trojan等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐购买：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnqS

注：跳转链接可能会 **被墙** ，如多次打开失败，请先使用代理打开


### 自己搭建节点

如果对稳定性要求高且有一定的技术基础，推荐自己搭建节点，速度有保证且安全性也最高。

## 使用教程

在使用之前，确认已经获得了 Clash 节点订阅地址或者托管的配置文件。

### Clash节点订阅地址设置教程

启动软件，点击状态栏中的小猫咪软件图标，打开【主菜单】 -> 【配置】 -> 【托管配置】 -> 【管理】，如下图所示。

![ClashX Meta 配置文件管理](./assets/1742445422-ClashXMeta-Node-Manage-1024x841.jpg)

随后在弹出的`托管的配置文件`窗口中，点击`添加`按钮，如下图所示。

![ClashX Meta 托管的配置文件](./assets/1742454821-ClashXMeta-Node-Manage-Main.jpg)

在弹出的添加托管配置文件窗口中，在 `Url` 处输入Clash节点订阅地址，在 `Config Name` 处输入配置文件名称，点击确定按钮即可完成机场订阅的添加，如下图所示。

![ClashX Meta 添加托管配置文件](./assets/1742445429-ClashXMeta-Node-Manage-Add.jpg)

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【配置】，选择刚刚添加的配置文件，如下图所示。

![ClashX Meta 添加托管配置文件](./assets/1742445429-ClashXMeta-Node-Manage-Add-1762776172478-25.jpg)

点击状态栏中的小猫咪软件图标，打开【主菜单】可以看到出站模式下有国外流量等选项，选择任意节点即可选择系统代理，如下图所示。

![ClashX Meta 选择代理节点](./assets/1742445462-ClashXMeta-Choose-Node-834x1024.jpg)

### 开启系统代理

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【设置为系统代理】，即可启动软件代理，启动后【设置为系统代理】前会出现【**√**】如下图所示。

![ClashX Meta 设置为系统代理](./assets/1742445472-ClashXMeta-Choose-System-Proxy-679x1024.jpg)

此时状态栏小喵咪图标的颜色会变色，同时使用代理上网会显示实时速率，至此Clash节点订阅地址设置完成，即可开始科学上网了。

### 出站模式

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【出站模式】，即可选择出站模式，如下图所示。

![ClashX Meta 出站模式](./assets/1742445450-ClashXMeta-Choose-Mode-857x1024.jpg)

软件一共有三种出站模式，分别是全局连接、规则判断、直接连接。

- 全局连接：所有请求直接发往代理服务器
- 规则判断：所有请求根据配置文件规则进行分流
- 直连连接：所有请求直接发往目的地，即不使用代理

全局连接可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则判断的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则判断` 即可。
