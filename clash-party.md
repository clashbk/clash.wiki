# 最新 Clash Party 使用教程快速入门篇

Clash Party是基于Mihomo内核Windows系统、macOS系统苹果电脑、Linux系统平台下一款多平台网络代理软件客户端，支持翻墙协议有Shadowsocks (SS)、ShadowsocksR (SSR)、Trojan、V2Ray、Hysteria等科学上网协议。通过本文2025最新Clash Party使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![Clash Party 从入门到精通](./assets/Clash-Party-1024x538.jpg) Clash Party 从入门到精通

## 简介

Clash Party是基于Mihomo内核Windows系统、macOS系统苹果电脑、Linux系统平台下一款多平台网络代理软件客户端，支持翻墙协议有Shadowsocks (SS)、ShadowsocksR (SSR)、Trojan、V2Ray、Hysteria等科学上网协议。

## 界面预览

![Clash Party 主界面](./assets/ClashParty-Interface-cn.jpg)

## 下载

### 官网下载

**Clash Party官网**下载地址：https://github.com/mihomo-party-org/clash-party/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

### 如何选择版本？

在官网下载地址中，有众多版本可供下载，如下表所示，其中文件名当中的数字为版本号，版本号之后跟着的是平台名称及包名称。

|                                                              |                                     |                                                              |
| ------------------------------------------------------------ | ----------------------------------- | ------------------------------------------------------------ |
| Latest Version                                               | Description                         | GitHub                                                       |
| [clash-party-catalina-1.8.8-arm64.pkg](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-catalina-1.8.8-arm64.pkg) | macOS 10.15+ ARM 64位 安装包        | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-catalina-1.8.8-arm64.pkg |
| [clash-party-catalina-1.8.8-x64.pkg](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-catalina-1.8.8-x64.pkg) | macOS 10.15+ 64位 安装包            | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-catalina-1.8.8-x64.pkg |
| [clash-party-linux-1.8.8-aarch64.rpm](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-aarch64.rpm) | Linux RPM ARM 64位 安装包           | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-aarch64.rpm |
| [clash-party-linux-1.8.8-amd64.deb](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-amd64.deb) | Linux DEB 64位 安装包               | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-amd64.deb |
| [clash-party-linux-1.8.8-arm64.deb](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-arm64.deb) | Linux DEB ARM 64位 安装包           | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-arm64.deb |
| [clash-party-linux-1.8.8-x86_64.rpm](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-x86_64.rpm) | Linux RPM 64位 安装包               | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-linux-1.8.8-x86_64.rpm |
| [clash-party-macos-1.8.8-arm64.pkg](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-macos-1.8.8-arm64.pkg) | macOS 11+ ARM 64位 安装包           | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-macos-1.8.8-arm64.pkg |
| [clash-party-macos-1.8.8-x64.pkg](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-macos-1.8.8-x64.pkg) | macOS 11+ 64位 安装包               | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-macos-1.8.8-x64.pkg |
| [clash-party-win7-1.8.8-ia32-portable.7z](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-ia32-portable.7z) | Windows7/8 32位 便捷版 压缩包       | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-ia32-portable.7z |
| [clash-party-win7-1.8.8-ia32-setup.exe](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-ia32-setup.exe) | Windows7/8 32位 安装版              | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-ia32-setup.exe |
| [clash-party-win7-1.8.8-x64-portable.7z](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-x64-portable.7z) | Windows7/8 64位 便捷版 压缩包       | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-x64-portable.7z |
| [clash-party-win7-1.8.8-x64-setup.exe](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-x64-setup.exe) | Windows7/8 64位 安装版              | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-win7-1.8.8-x64-setup.exe |
| [clash-party-windows-1.8.8-arm64-portable.7z](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-arm64-portable.7z) | Windows10/11 ARM 64位 便捷版 压缩包 | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-arm64-portable.7z |
| [clash-party-windows-1.8.8-arm64-setup.exe](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-arm64-setup.exe) | Windows10/11 ARM 64位 安装版        | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-arm64-setup.exe |
| [clash-party-windows-1.8.8-ia32-portable.7z](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-ia32-portable.7z) | Windows10/11 32位 便捷版 压缩包     | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-ia32-portable.7z |
| [clash-party-windows-1.8.8-ia32-setup.exe](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-ia32-setup.exe) | Windows10/11 32位 安装版            | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-ia32-setup.exe |
| [clash-party-windows-1.8.8-x64-portable.7z](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-x64-portable.7z) | Windows10/11 64位 便捷版 压缩包     | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-x64-portable.7z |
| [clash-party-windows-1.8.8-x64-setup.exe](https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-x64-setup.exe) | Windows10/11 64位 安装版            | https://github.com/mihomo-party-org/clash-party/releases/download/v1.8.8/clash-party-windows-1.8.8-x64-setup.exe |
| [Source code(zip)](https://github.com/mihomo-party-org/clash-party/archive/refs/tags/v1.8.8.zip) | 源文件 压缩包 zip 版本              | https://github.com/mihomo-party-org/clash-party/archive/refs/tags/v1.8.8.zip |
| [Source code(tar.gz)](https://github.com/mihomo-party-org/clash-party/archive/refs/tags/v1.8.8.tar.gz) | 源文件 压缩包 tar.gz 版本           | https://github.com/mihomo-party-org/clash-party/archive/refs/tags/v1.8.8.tar.gz |

## 安装教程

软件的安装教程和一般安软件没什么不同，一般按照默认的选项直接安装即可。

## 服务器节点

节点即软件中的服务器，在使用之前，首先需要添加一个**Clash Party节点**即服务端才能使用代理上网功能。

### 免费节点

由于软件支持Shadowsocks (SS)、ShadowsocksR (SSR)、Trojan、V2Ray、Hysteria等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnqS

注：跳转链接可能会 **被墙** ，如多次打开失败，请先使用代理打开


### 自己搭建节点

如果对稳定性要求高且有一定的技术基础，推荐自己搭建节点，速度有保证且安全性也最高，具体搭建教程可参考下面的链接。

## 使用教程

### 添加配置文件

添加配置文件一般有如下两种方式：

- 远程订阅地址
- 本地配置文件

一般情况下，远程订阅地址（URL导入）及本地配置文件（本地文件拖拽导入）都由机场节点服务商提供。

#### 远程订阅地址

远程订阅地址即通过 URL 链接导入，一般的服务商都会直接提供Clash节点地址，直接复制服务商提供的节点订阅地址即可，如下图所示：

 ![Clash订阅地址界面一](./assets/Subscription-Interface-Example-02.jpg)![Clash订阅地址界面二](./assets/Subscription-Interface-Example-01.jpg)

然后点击界面左侧菜单`空白配置`，在顶部输入框填入刚才复制的 URL 连接地址并点击`导入`即可，下载完成后点击对应的配置文件即可添加配置文件，如下图所示。

![Clash Party 远程订阅地址](./assets/ClashParty-Add-Profile-URL.jpg)

#### 本地配置文件

本地配置文件即通过本地文件拖拽导入，一般为无法通过远程订阅地址导入的情况下使用，可尝试在浏览器中下载配置文件后，点击左侧菜单`空白配置`，点击`➕`按钮，如下图所示，选择打开随后在弹出的窗口选择本地配置文件即可。

![Clash Party 本地配置文件](./assets/ClashParty-Add-Profile-Local.jpg)

#### 成功导入配置文件

无论是远程配置文件方式导入节点还是本地配置文件方式导入节点，成功导入节点配置文件后如下图所示，然后点击配置文件启用该配置文件。

![Clash Party 成功导入配置文件](./assets/ClashParty-ProfileManagement-cn.jpg)

#### 选择代理节点

在添加完订阅地址之后，需要选择一个代理节点使用，点击软件主界面左侧的`代理组`选项卡，软件右上角代理规则处默认保持`规则`即可，代理模式主要有以下三种：

- 规则：所有请求根据配置文件规则进行分流
- 全局：所有请求直接发往代理服务器
- 直连：所有请求直接发往目的地，即不使用代理

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择`规则`即可。

然后在展开的节点组之中任意单击鼠标左键选择一个节点即可，如下图所示。

![Clash Party 选择代理节点](https://clash-party.org/wp-content/uploads/2025/10/ClashParty-ProxyGrp-Choose.jpg)

### 启用代理

启用系统代理，需要点击界面左侧菜单`系统代理`选项卡并开启开关即可，开启状态下按钮状态为蓝色，如下图所示为开启状态。

![Clash Party 启用代理](./assets/ClashParty-SysProxy-ON.jpg)

### 设置开机自动启动

设置开机自启动，需要点击界面左侧菜单`齿轮图标`，找到`开机自启`并开启开关即可，开启状态下按钮状态为蓝色，如下图所示为开启状态。

![Clash Party 开机自动启动](./assets/ClashParty-StartWithSystem.jpg)

### 更新配置文件

点击界面左侧菜单`配置文件`，点击`更新图标`即可更新配置文件，如下图所示。

![Clash Party 更新配置文件](./assets/ClashParty-Add-Profile-Update.jpg)



