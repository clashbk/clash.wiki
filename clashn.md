# 最新 clashN 使用教程快速入门篇

clashN是著名魔法上网梯子工具v2rayN作者开发的基于Clash内核及Clash Meta内核开发的Windows系统平台Clash GUI图形客户端，分流规则功能强大且支持多种代理协议，如V2Ray、Xray、Trojan、Shadowsocks、ShadowsocksR、Socks等协议，通过本文2025最新clashN使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![ClashN 从入门到精通](./assets/1714796918-ClashN-1024x538.jpg) clashN 从入门到精通



## clashN 简介

clashN 是一个适用于 Windows 的 Clash 客户端，支持 Clash core 和 Clash.Meta core。

## 界面预览

![clashN 主界面](./assets/1730107341-clashN-interface-cn.jpg)

## 下载

### 官网下载

**clashN官网**下载地址：https://github.com/2dust/clashN/releases 新手使用建议下载稳定版本，即版本号后标记为 `Latest` 的版本。

### 如何选择版本？

在官网下载地址中，有众多版本可供下载，如下表所示，其中文件名当中的数字为版本号，版本号之后跟着的是平台名称及包名称。

|                                                              |                          |                                                              |
| ------------------------------------------------------------ | ------------------------ | ------------------------------------------------------------ |
| Latest Version                                               | Description              | GitHub                                                       |
| [clashN.zip](https://github.com/2dust/clashN/releases/download/2.22/clashN.zip) | Windows 系统安装文件     | https://github.com/2dust/clashN/releases/download/2.22/clashN.zip |
| [Source code (zip)](https://github.com/2dust/clashN/archive/refs/tags/2.22.zip) | 源文件压缩包 zip 版本    | https://github.com/2dust/clashN/archive/refs/tags/2.22.zip   |
| [Source code (tar.gz)](https://github.com/2dust/clashN/archive/refs/tags/2.22.tar.gz) | 源文件压缩包 tar.gz 版本 | https://github.com/2dust/clashN/archive/refs/tags/2.22.tar.gz |

## 安装教程

### 软件目录

下载完成后，找到合适的目录，推荐安装在非系统盘，解压压缩包，解压后的目录如下图所示。

![clashN安装目录文件](./assets/1730619630-clashN-Floder.jpg)

找到软件主程序 `clashN.exe` 双击鼠标左键即可开始使用，如上图安装目录所示，程序启动后会最小化到任务右小角的托盘，鼠标双击蓝色的 `C` 字小图标，即可打开软件的主界面。

### 托盘图标说明

| 图标 | 软件状态         | 说明                                                         |
| ---- | ---------------- | ------------------------------------------------------------ |
|      | 清除系统代理     | 每次启动/重启服务的时候，强制把windows系统(ie)的代理清除掉。 |
|      | 自动配置系统代理 | 每次启动/重启服务的时候，强制设定windows系统(ie)的代理。     |
|      | 不改变系统代理   | 每次启动/重启服务的时候，什么都不做。作用就是保留其他软件设定的代理。 |

图标状态说明

## 服务器节点

节点即软件中的服务器，在使用之前，首先需要添加一个**clashN节点**即服务端才能使用代理上网功能。

### 免费节点

由于软件支持V2Ray、Xray、Trojan、Shadowsocks、ShadowsocksR、Socks等代理协议，如需**免费节点**可以使用搜索引擎搜索。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐：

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

![Clash订阅地址界面一](./assets/1731241589-Subscription-Interface-Example-02.jpg)

![Clash订阅地址界面二](./assets/1731241600-Subscription-Interface-Example-01.jpg)

然后点击界面左侧菜单`配置文件`，点击`添加配置文件`，如下图所示。

![clashN 添加配置文件](./assets/1731822332-clashN-Profiles-add-configuration-file.jpg)

随后在弹出的窗口中输入配置文件名称，即软件中的`备注`，在`订阅网址`处输入之前复制的节点订阅地址，最后点击`确定`，如下图所示。

![clashN 设置配置文件](./assets/1731822461-clashN-Profiles-add-configuration-file-add.jpg)

#### 成功添加配置文件

成功导入节点配置文件后如下图所示，然后点击配置文件启用该配置文件。

![clashN 成功导入配置文件](./assets/1731822574-clashN-Profiles-Success.jpg)

#### 选择代理节点

在添加完订阅地址之后，需要选择一个代理节点使用，点击软件主界面左侧的`当前代理`选项卡，`规则模式`选择`规则`即可，规则模式主要有以下三种：

- 规则：所有请求根据配置文件规则进行分流
- 全局：所有请求直接发往代理服务器
- 直连：所有请求直接发往目的地，即不使用代理

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择`规则`即可。

然后在展开的节点组之中任意单击鼠标左键选择一个节点即可，如下图所示。

![clashN 选择代理节点](./assets/1731823887-clashN-Proxies-Rule.jpg)

### 启用代理

启用系统代理，需要点击界面左侧菜单`当前代理`选项卡，找到`系统代理`并在下来菜单中选择`自动配置系统代理`即可，如下图所示。

![clashN 启用代理](./assets/1731824264-clashN-Proxies-Start.jpg)

### 设置开机自动启动

设置开机自启动，需要点击界面左侧菜单`参数设置`选项卡，随后点击`ClashN设置`，找到`开机启动`并开启开关即可，开启状态下按钮状态为蓝色，如下图所示为开启状态。

![clashN 开机自动启动](./assets/1731824405-clashN-Settings-Start-on-boot.jpg)

### 更新配置文件

点击界面左侧菜单`配置文件`，点击`更新订阅`即可更新配置文件，如下图所示。

![clashN 更新配置文件](./assets/1731824628-clashN-Profiles-Update.jpg)