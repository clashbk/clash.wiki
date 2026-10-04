# 最新 Clash Verge Rev 使用教程快速入门篇

Clash Verge Rev是代理工具Clash在Windows系统的图形客户端，同时还支持Windows、Linux、macOS三大系统，功能强大且支持多种代理协议，如Shadowsocks(SS)、ShadowsocksR(SSR)、Socks、Snell、V2Ray、Trojan等代理协议。通过本文2025最新Clash Verge Rev使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![Clash Verge Rev 从入门到精通](./assets/1729598110-Clash-Verge-Rev-1024x538.jpg) Clash Verge Rev 从入门到精通

## Clash Verge Rev 简介

Clash Verge Rev 是 Clash Verge 的延续版本，基于 Tauri 的 Clash Meta(mihomo) 内核 GUI 代理客户端工具，由原 Clash Verge 作者 zzzgydi 及其团队原班人马开发并持续更新，支持Windows、macOS、Linux系统平台，分流规则功能强大且支持多种代理协议，如V2Ray、Trojan、Shadowsocks(R)、Socks等协议。

软件支持最新且持续更新的 Clash Meta(mihomo) 内核，其内核及客户端均持续更新维护，因此不受2023年11月 Clash 删库事件影响，可放心使用！

## 界面预览

![Clash Verge Rev 主界面](./assets/1730106844-Clash-Verge-Rev-interface-cn.jpg)主界面

## 下载

### 官网下载

**Clash Verge Rev官网**下载地址：https://github.com/clash-verge-rev/clash-verge-rev/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

### 如何选择版本？

在官网下载地址中，有众多版本可供下载，如下表所示，其中文件名当中的数字为版本号，版本号之后跟着的是平台名称及包名称。

|                                                              |                                                              |                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Latest Version                                               | Description                                                  | GitHub                                                       |
| [Clash.Verge-2.4.2-1.aarch64.rpm](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.aarch64.rpm) | Linux Ubuntu 系统 64位 安装包                                | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.aarch64.rpm |
| [Clash.Verge-2.4.2-1.armhfp.rpm](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.armhfp.rpm) | Linux Ubuntu 系统 armv7 安装包                               | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.armhfp.rpm |
| [Clash.Verge-2.4.2-1.x86_64.rpm](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.x86_64.rpm) | Linux Ubuntu 系统 x64 安装包                                 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge-2.4.2-1.x86_64.rpm |
| [Clash.Verge_2.4.2_aarch64.dmg](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_aarch64.dmg) | macOS ARM64位 (M1) 系统 安装包                               | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_aarch64.dmg |
| [Clash.Verge_2.4.2_amd64.deb](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_amd64.deb) | Linux Debian 系统 x64 安装包                                 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_amd64.deb |
| [Clash.Verge_2.4.2_arm64-setup.exe](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64-setup.exe) | Windows ARM64 系统 exe 安装包                                | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64-setup.exe |
| [Clash.Verge_2.4.2_arm64-setup.exe.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64-setup.exe.sig) | Windows ARM64 系统 exe 安装包 签名文件                       | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64-setup.exe.sig |
| [Clash.Verge_2.4.2_arm64.deb](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64.deb) | Linux Debian 系统 arm64 安装包                               | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64.deb |
| [Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe) | Windows ARM64 系统 内置Webview2版 exe 安装包                 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe |
| [Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe.sig) | Windows ARM64 系统 内置Webview2版 exe 安装包 压缩包 签名文件 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_arm64_fixed_webview2-setup.exe.sig |
| [Clash.Verge_2.4.2_armhf.deb](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_armhf.deb) | Linux Debian 系统 armv7 安装包                               | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_armhf.deb |
| [Clash.Verge_2.4.2_x64-setup.exe](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64-setup.exe) | Windows 64位 系统 exe 安装包                                 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64-setup.exe |
| [Clash.Verge_2.4.2_x64-setup.exe.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64-setup.exe.sig) | Windows 64位 系统 exe 安装包 签名文件                        | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64-setup.exe.sig |
| [Clash.Verge_2.4.2_x64.dmg](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64.dmg) | macOS 64位 系统 安装包                                       | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64.dmg |
| [Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe) | Windows 64位系统 内置Webview2版 系统 exe 安装包              | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe |
| [Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe.sig) | Windows 64位 系统 内置Webview2版 exe 安装包 签名文件         | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_2.4.2_x64_fixed_webview2-setup.exe.sig |
| [Clash.Verge_aarch64.app.tar.gz](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_aarch64.app.tar.gz) | macOS ARM64位 (M1) 系统 安装包 压缩包                        | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_aarch64.app.tar.gz |
| [Clash.Verge_aarch64.app.tar.gz.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_aarch64.app.tar.gz.sig) | macOS ARM64位 (M1) 系统 安装包 压缩包 签名文件               | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_aarch64.app.tar.gz.sig |
| [Clash.Verge_x64.app.tar.gz](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_x64.app.tar.gz) | macOS 64位 系统 安装包 压缩包                                | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_x64.app.tar.gz |
| [Clash.Verge_x64.app.tar.gz.sig](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_x64.app.tar.gz.sig) | macOS 64位 系统 安装包 压缩包 签名文件                       | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/Clash.Verge_x64.app.tar.gz.sig |
| [latest.json](https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/latest.json) | 版本说明文件                                                 | https://github.com/clash-verge-rev/clash-verge-rev/releases/download/v2.4.2/latest.json |
| [Source code (zip)](https://github.com/clash-verge-rev/clash-verge-rev/archive/refs/tags/v2.4.2.zip) | 源文件 压缩包 zip 版本                                       | https://github.com/clash-verge-rev/clash-verge-rev/archive/refs/tags/v2.4.2.zip |
| [Source code (tar.gz)](https://github.com/clash-verge-rev/clash-verge-rev/archive/refs/tags/v2.4.2.tar.gz) | 源文件 压缩包 tar.gz 版本                                    | https://github.com/clash-verge-rev/clash-verge-rev/archive/refs/tags/v2.4.2.tar.gz |

## 安装教程

软件的安装教程和一般安软件没什么不同，一般按照默认的选项直接安装即可。

## 服务器节点

节点即软件中的服务器，在使用之前，首先需要添加一个**Clash Verge Rev节点**即服务端才能使用代理上网功能。

### 免费节点

由于软件支持V2Ray、Trojan、Shadowsocks、ShadowsocksR、Socks等代理协议，如需**免费节点**可以使用搜索引擎搜索。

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

### 添加配置文件

添加配置文件一般有如下两种方式：

- Remote Profile 远程订阅地址
- Local Profile 本地配置文件

一般情况下，远程订阅地址（URL导入）及本地配置文件（本地文件拖拽导入）都由机场节点服务商提供。

#### 远程订阅地址

远程订阅地址即通过 URL 链接导入，一般的服务商都会直接提供Clash节点地址，直接复制服务商提供的节点订阅地址即可，如下图所示：

![Clash订阅地址界面一](./assets/1731241598-Subscription-Interface-Example-02.jpg)

然后点击界面左侧菜单`订阅`，在顶部输入框填入刚才复制的 URL 连接地址并点击`导入`即可，下载完成后点击对应的配置文件即可添加配置文件，如下图所示。

![Clash Verge Rev 远程订阅地址](./assets/1731407821-ClashVergeRev-Profiles-Download.jpg)

#### 本地配置文件

本地配置文件即通过本地文件拖拽导入，一般为无法通过远程订阅地址导入的情况下使用，可尝试在浏览器中下载配置文件后，点击左侧菜单`订阅`，点击`新建`按钮，如下图所示。

![Clash Verge Rev 本地配置文件](./assets/1731407826-ClashVergeRev-Profiles-Import-01.jpg)

在弹窗的选项卡中选择`Local`即本地配置文件，如下图所示。

![Clash Verge Rev 本地配置文件](./assets/1731407835-ClashVergeRev-Profiles-Import-02.jpg)

输入配置文件名称后点击`选择文件`按钮选择本地配置文件，最后点击`保存`添加本地配置文件，如下图所示。

![Clash Verge Rev 本地配置文件](./assets/1731407771-ClashVergeRev-Profiles-Import-03.jpg)

#### 成功导入配置文件

无论是远程配置文件方式导入节点还是本地配置文件方式导入节点，成功导入节点配置文件后如下图所示，然后点击配置文件启用该配置文件。

![Clash Verge Rev 成功导入配置文件](./assets/1731407781-ClashVergeRev-Profiles-Success.jpg)

#### 选择代理节点

在添加完订阅地址之后，需要选择一个代理节点使用，点击软件主界面左侧的`代理`选项卡，软件右上角代理规则处默认保持`规则`即可，代理模式主要有以下三种：

- 规则：所有请求根据配置文件规则进行分流
- 全局：所有请求直接发往代理服务器
- 直连：所有请求直接发往目的地，即不使用代理

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择`规则`即可。

然后在展开的节点组之中任意单击鼠标左键选择一个节点即可，如下图所示。

![Clash Verge Rev 选择代理节点](./assets/1731407801-ClashVergeRev-Proxies-Choose.jpg)

### 启用代理

启用系统代理，需要点击界面左侧菜单`设置`选项卡，找到`系统代理`并开启开关即可，开启状态下按钮状态为蓝色，如下图所示为开启状态。

![Clash Verge Rev 启动代理](./assets/1731407816-ClashVergeRev-Settings-System-Proxy.jpg)



### 设置开机自动启动

设置开机自启动，需要点击界面左侧菜单`设置`选项卡，找到`开机自启`并开启开关即可，开启状态下按钮状态为蓝色，如下图所示为开启状态。

![Clash Verge Rev 开机自动启动](./assets/1731407811-ClashVergeRev-Settings-Start-with-Windows.jpg)

### 更新配置文件

点击界面左侧菜单`订阅`，点击`更新图标`即可更新配置文件，如下图所示。

 ![Clash Verge Rev 更新配置文件](./assets/1731407791-ClashVergeRev-Profiles-Update-All.jpg)

​		 							
