# 最新 ClashX Pro 使用教程快速入门篇

ClashX Pro是MacOS系统即苹果电脑系统下的代理软件客户端，是代理工具Clash在MacOS系统的图形客户端，功能强大且支持多种代理协议，如Shadowsocks(SS)、ShadowsocksR(SSR)、Socks、Snell、V2Ray、Trojan等代理协议。通过本文2025最新ClashX Pro使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![ClashX Pro 从入门到精通](./assets/1688053101-ClashX-Pro-1024x538.jpg) ClashX Pro 从入门到精通

对于苹果电脑 Mac 系统用户来说，可用的 ClashX 有两个版本，一个是直接在 Github 上下载的 ClashX 开源版本，另外一个是通过 App Center 安装的 ClashX Pro 闭源版本，那么 ClashX Pro 与 ClashX 有什么区别呢？



## ClashX Pro 与 ClashX

ClashX Pro 与 ClashX 都是免费软件，其中的区别在于 ClashX 使用开源的 Clash 内核，而 ClashX Pro 使用的是 Clash Premium 闭源内核，两者之间对比的话 ClashX Pro 相比较 ClashX 功能更强大。

一般来说，建议 Mac 用户使用 [ClashX](https://github.com/clashbk/clash/wiki/clashx) 版本即可，操作使用相对简单。

## 界面预览

![ClashX Pro 主界面](./assets/1707538991-ClashX_Pro-Interface-1024x646.jpg)

## ClashX Pro 下载

### 官网下载

**ClashX Pro官网**下载地址为：https://install.appcenter.ms/users/clashx/apps/clashx-pro/distribution_groups/public 因Clash删库事件目前已经失效，本站备份了最后版本安装文件，可至[最新版下载](https://clashxpro.org/clashx-pro-download/)页面下载，新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本，下载列表中文件名为 `ClashX.dmg` 的文件即是macOS系统的安装包文件。

## 安装教程

安装过程十分简单，和别的离线下载的软件一样，双击下载的 `ClashX.dmg` 文件，如何判断下载哪个版本，查看本站[最新版下载](https://github.com/clashbk/clashx_pro/releases/tag/1.97.0.4)页面当中的说明，然后根据提示将 `ClashX.app` 拖拽到 `Applications` 文件夹当中，就算完成了安装工作，如下图所示。

![ClashX Pro 安装包安装教程](./assets/1707539008-ClashX_Pro-Installer-Open-1024x655.jpg)

安装后软件会出现下图提示，点击`安装`，然后在弹出的窗口中输入电脑的账号和密码。

![ClashX Pro 首次打开设置系统代理](./assets/1707539134-ClashX_Pro-Installer-Open.jpg)

打开启动台，找到软件图标，单击启动软件。首次打开的时候会有安全提示，如下图所示，点击`打开`继续。

![ClashX Pro 首次打开安全提示](./assets/1707539147-ClashX_Pro-Installer-Open-Notice.jpg)

点击状态栏的图标，是一只猫咪图标，如下图所示。

![ClashX Pro 状态栏图标](./assets/1707496788-ClashX_Pro-bar-Icon.jpg)

即可出现软件主菜单，如下图所示。

![ClashX Pro 主菜单](./assets/1707539160-ClashX_Pro-Menu.jpg)

## Clash节点

节点即科学上网代理软件中的服务器，在使用之前，首先需要添加一个 ClashX Pro 节点 即服务端才能使用代理上网功能。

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

在使用之前，确认已经获得了 Clash 节点订阅地址或者托管的配置文件。

### Clash节点订阅地址设置教程

启动软件，点击状态栏中的小猫咪软件图标，打开【主菜单】 -> 【配置】 -> 【托管配置】 -> 【管理】，如下图所示。

![ClashX Pro 配置文件管理](./assets/1707498638-ClashX_Pro-Node-Manage-1024x853.jpg)

随后在弹出的`托管的配置文件`窗口中，点击`添加`按钮，如下图所示。

![ClashX Pro 托管的配置文件](./assets/1707539242-ClashX_Pro-Node-Manage-Add.jpg)

在弹出的添加托管配置文件窗口中，在 `Url` 处输入Clash节点订阅地址，在 `Config Name` 处输入配置文件名称，点击确定按钮即可完成机场订阅 的添加，如下图所示。

![ClashX Pro 添加托管配置文件](./assets/1707539254-ClashX_Pro-Node-Manage-Add-Node.jpg)

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【配置】，选择刚刚添加的配置文件，如下图所示。

![ClashX Pro 选择配置文件](./assets/1707498720-ClashX_Pro-Node-Choose-Node-853x1024.jpg)

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【设置为系统代理】，即可启动软件代理，启动后【启动为系统代理】前会出现【**√**】如下图所示。

![ClashX Pro 设置系统代理](./assets/1707498745-ClashX_Pro-set-System-Proxy-569x1024.jpg)

此时状态栏小喵咪图标的颜色会变色，同时使用代理上网会显示实时速率，至此Clash节点订阅地址设置完成，即可开始科学上网了。

### 出站模式

点击状态栏中的小猫咪软件图标，打开【主菜单】 ->【出站模式】，即可选择出站模式，软件一共有四种出站模式，分别是全局连接、规则判断、脚本模式、直接连接。

- 全局连接：所有请求直接发往代理服务器
- 规则判断：所有请求根据配置文件规则进行分流
- 脚本模式：所有请求根据脚本文件规则进行分流
- 直连连接：所有请求直接发往目的地，即不使用代理

全局连接可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则判断的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则判断` 即可。