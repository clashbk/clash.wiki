# 最新 Clash Verge 使用教程快速入门篇

Clash Verge是代理工具Clash内核的GUI图形客户端，支持Windows、Linux、macOS系统，分流规则功能强大且支持多种代理协议，如V2Ray、Trojan、Shadowsocks、ShadowsocksR、Socks等协议，使用方法和功能和Clash for Windows类似，可以完美代替Clash for Windows使用，通过本文2025最新Clash Verge使用教程快速入门篇所掌握的技巧，能快速方便配置代理协议进行代理访问。



![Clash Verge 从入门到精通](./assets/1689482676-Clash-Verge-1024x538.jpg) Clash Verge 从入门到精通

## Clash简介

Clash是一个跨平台的基于规则的代理工具，在网络和应用层运行，它已被互联网用户广泛采用。无论如何，任何想要改善其 Internet 体验的人都可以使用Clash。

目前 Clash 主要包含三个版本：

- Clash： 发布于 GitHub 的开源版本
- Clash Premium： 具有 TUN 和更多支持的专有内核
- Clash Meta： 基于 Clash 内核进行二次开发的版本

## Clash Verge简介

自从各 Clash 删库之后，目前 Clash Verge 是少数还可以直接从官网下载的Clash客户端之一，同时支持 Windows、Linux、macOS 三大操作系统，内置集成中文版，直接可以上手使用。

## 界面预览

![Clash Verge 主界面](./assets/1706234614-ClashVerge-Proxies.jpg)

## 下载安装

### 官网下载

Clash Verge官网下载地址：https://github.com/zzzgydi/clash-verge/releases ，新手用户建议下载稳定版本，即版本号后标记为 Laest 的版本，目前截止本文修改日期最新稳定版本为 `v1.3.8` 为例，如下表所示，其中文件名当中的 `1.3.8 `为版本号，版本号之后跟着的是平台名称及软件包名称。

|                                             |                                                     |
| ------------------------------------------- | --------------------------------------------------- |
| Latest Version                              | Description                                         |
| clash-verge_1.3.8_amd64.AppImage            | Linux 系统 安装包                                   |
| clash-verge_1.3.8_amd64.AppImage.tar.gz     | Linux 系统 安装包 压缩包                            |
| clash-verge_1.3.8_amd64.AppImage.tar.gz.sig | Linux 系统 安装包 压缩包 签名文件                   |
| clash-verge_1.3.8_amd64.deb                 | Debian 系统 安装包                                  |
| Clash.Verge.aarch64.app.tar.gz              | macOS ARM64位 (M1) 系统 安装包 压缩包               |
| Clash.Verge.aarch64.app.tar.gz.sig          | macOS ARM64位 (M1) 系统 安装包 压缩包 签名文件      |
| Clash.Verge_1.3.8_aarch64.dmg               | macOS ARM64位 (M1) 系统 安装包                      |
| Clash.Verge_1.3.8_x64-setup.exe             | Windows 64位 系统 exe 安装包                        |
| Clash.Verge_1.3.8_x64-setup.nsis.zip        | Windows 64位 系统 exe 安装包 压缩包                 |
| Clash.Verge_1.3.8_x64-setup.nsis.zip.sig    | Windows 64位 系统 exe 安装包 压缩包 签名文件        |
| Clash.Verge_1.3.8_x64.dmg                   | macOS 64位 系统 安装包                              |
| Clash.Verge_1.3.8_x64_en-US.msi             | Windows 64位 系统 msi 英语版 安装包                 |
| Clash.Verge_1.3.8_x64_en-US.msi.zip         | Windows 64位 系统 msi 英语版 安装包 压缩包          |
| Clash.Verge_1.3.8_x64_en-US.msi.zip.sig     | Windows 64位 系统 msi 英语版 安装包 压缩包 签名文件 |
| Clash.Verge_1.3.8_x64_portable.zip          | Windows 64位 系统 绿色 免安装版                     |
| Clash.Verge_1.3.8_x64_ru-RU.msi             | Windows 64位 系统 msi 俄语版 安装包                 |
| Clash.Verge_1.3.8_x64_ru-RU.msi.zip         | Windows 64位 系统 msi 俄语版 安装包 压缩包          |
| Clash.Verge_1.3.8_x64_ru-RU.msi.zip.sig     | Windows 64位 系统 msi 俄语版 安装包 压缩包 签名文件 |
| Clash.Verge_1.3.8_x64_zh-CN.msi             | Windows 64位 系统 msi 安装包                        |
| Clash.Verge_1.3.8_x64_zh-CN.msi.zip         | Windows 64位 系统 msi 安装包 压缩包                 |
| Clash.Verge_1.3.8_x64_zh-CN.msi.zip.sig     | Windows 64位 系统 msi 安装包 压缩包 签名文件        |
| Clash.Verge_x64.app.tar.gz                  | macOS 64位 系统 安装包 压缩包                       |
| Clash.Verge_x64.app.tar.gz.sig              | macOS 64位 系统 安装包 压缩包 签名文件              |
| latest.json                                 | 版本说明文件                                        |
| Source code (zip)                           | 源文件 压缩包 zip 版本                              |
| Source code (tar.gz)                        | 源文件 压缩包 tar.gz 版本                           |

### Windows

软件支持 x64、x86、arm64 三种架构的 Windows 系统。 如果你不知道你的 CPU 架构，下载 `x64` 版本即可，即下载文件列表中文件名为 `Clash.Verge_1.3.8_x64_zh-CN.msi` 的安装文件。

### 便携版

带有 `portable` 字样的 zip 压缩包是便携版，下载后解压即可使用，解压后目录如下：

![Clash Verge 便捷版目录文件](./assets/1706235223-ClashVerge-Windows-Portable-Folder.jpg)

注意，便携版无法使用应用内更新功能，需要手动下载新版本的便携版并解压覆盖旧版本。

便携版通过检测目录下的 `.config/PORTABLE` 文件来判断是否为便携版，如果你想要和安装版使用相同的配置文件路径，删除 `.config/PORTABLE` 文件即可。

### MacOS

软件支持 x64、ARM64 两种架构的 MacOS 系统。

如果你使用的是 Intel 芯片的 Mac，下载 x64 版本即可，即下载文件列表中文件名为 `Clash.Verge_1.3.8_x64.dmg` 的安装文件。

如果你使用的是 M1 芯片的 Mac，下载 ARM64 版本即可，即下载文件列表中文件名为 `Clash.Verge_1.3.8_aarch64.dmg` 的安装文件。

### Linux

软件支持 x64、x86、arm64 三种架构的 Linux 系统。

仅提供 `deb` 和 `AppImage` 两种安装包。

Ubuntu/Debian 用户请下载 `deb` 安装包，即下载文件列表中文件名为 `clash-verge_1.3.8_amd64.deb` 的安装文件。

ArchLinux/Manjaro 用户可以通过 AUR 安装

其他发行版用户可以通过解压 deb 包得到可执行文件重新打包，也可以直接使用 AppImage 下载安装，，即下载文件列表中文件名为 `clash-verge_1.3.8_amd64.AppImage` 的安装文件。

### 安装教程

软件安装教程和大多数安装方法一样，没什么特别讲究，直接按默认安装即可。

## 如何切换中文版？

软件自带中文软件包，无需使用汉化文件即可直接切换成中文版，点击软件主界面左侧的 `Settings` 选项卡，找到 `Verge Setting` 下的 `Language` 选项，默认为英文版本，点击 `English` 后在下拉框中选择 `中文` 即可切换成中文版，如下图所示：

![Clash Verge 切换中文版](./assets/1706236819-ClashVerge-Settings-Language.jpg)

切换成功后中文版界面如下图所示：

![Clash Verge 中文版界面](./assets/1706236856-ClashVerge-Settings-Language-Chinese.jpg)

## 配置节点

节点即软件中的配置，在正式使用软件之前，需要添加一个 Clash Verge 节点 即服务端才能使用 Clash 的代理上网功能，**节点订阅地址**主要分免费节点、收费节点及自己搭建节点三种方式。

### 免费节点

由于软件支持V2Ray、Trojan、Shadowsocks、ShadowsocksR、Socks等代理协议，所以这些代理协议的节点都可以在软件中使用，不过需要特别注意的是，首先需要把这些节点使用在线订阅转换工具转换转换为Clash节点订阅地址才能在软件中正常使用，节点如需免费节点可以使用搜索引擎搜索**Clash免费节点**。

### 收费节点

免费节点资源少或者觉得免费节点不稳定的话可以考虑购买收费节点。

技术小白建议购买机场，无需编写配置文件，直接导入节点订阅地址链接即可使用。

机场推荐：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnqS

注：跳转链接可能会 **被墙** ，如多次打开失败，请先使用代理打开


### 自己搭建节点

如果对稳定性要求高且有一定的技术基础，推荐自己搭建节点，速度有保证且安全性也最高。

## 添加节点

在配置节点章节讲解了几种不同的节点，以下就以收费节点也就是机场节点订阅地址为例讲究如何添加节点，主要分以下几个步骤：

### 复制节点订阅地址

一般主流的服务商都会直接提供Clash节点地址，直接复制服务商提供的地址即可，如下图所示：

![复制 Clash 节点订阅地址界面](./assets/1706242066-Clash-Subscription-Interface-Example-01.jpg)

![复制 Clash 节点订阅地址界面](./assets/1706242068-Clash-Subscription-Interface-Example-02.jpg)

### 导入节点订阅地址

将复制的服务商提供的节点订阅地址直接粘贴到软件中，点击软件主界面的配置，直接在配置文件链接框中粘贴，然后点击导入即可，如下图所示：

![Clash Verge 导入节点订阅地址](./assets/1706242274-ClashVerge-Profiles-Import.jpg)

导入成功之后，界面右上角会提示 `Successfully import profile.` 即代表导入节点订阅地址成功，同时在配置文件链接框下面会有一个节点列表，如下图所示：

![Clash Verge 导入节点订阅地址成功提示](./assets/1706242484-ClashVerge-Profiles-Import-Successfully-import-profile.jpg)

自此，就成功添加了一个配置文件，接下来就可以选择合适的代理节点来进项代理上网访问。

### 选择节点

在添加为订阅地址之后，需要选择一个代理节点使用，点击软件主界面左侧的 `代理` 选项卡，软件右上角代理规则处默认保持 `规则` 即可，代理模式主要有以下四种：

- 规则：所有请求根据配置文件规则进行分流
- 全局：所有请求直接发往代理服务器
- 直连：所有请求直接发往目的地，即不使用代理
- 脚本：所有请求根据脚本文件规则进行分流

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则` 即可。

然后在展开的节点组之中任意单击鼠标左键选择一个节点即可，如下图所示：

![Clash Verge 选择代理节点](./assets/1706248826-ClashVerge-Select-Proxy.jpg)

## 开启代理

在选择完节点之后，就可以开启系统代理来进行科学上网了，点击软件主界面左侧的 `设置` 选项卡，在系统设置处找到 `系统代理` 选项并开启开关即可，开启状态下按钮状态为紫色，如下图所示为开启状态。

![Clash Verge 开启系统代理](./assets/1706248489-ClashVerge-Enable-System-Proxy.jpg)

开启系统代理之后，如 Windows 系统防火墙会弹出提示，按默认选择允许访问即可，如下图所示：

![Windows 安全中心警报](./assets/1706243285-ClashVerge-Windows-Defender-Notice.jpg)

开启系统代理后，打开浏览器，先打开一个无痕窗口（排除插件干扰）访问一下 Google 看能否正常访问。如果 Google 访问正常那说明代理配置没问题，至此就可以开始正式使用代理来进行上网了。

- Google地址：https://www.google.com/

## 使用教程

### 设置开机自动启动

设置开机自动启动，需要点击软件主界面左侧的 `设置` 选项卡，找到系统设置下的 开机自启 选项并开启开关即可，开启状态下按钮状态为紫色，如下图所示为开启状态。

![Clash Verge 开机自动启动](./assets/1706259235-ClashVerge-AutoStart-Windows.jpg)

### 切换 Clash 内核为 Clash Meta

软件默认自带 Clash 内核及 Clash Meta 内核，默认安装完成之后的内核为 Clash 内核，如果需要切换 Clash Meta 内核，可点击软件主界面左侧的 `设置` 选项卡，找到 Clash 设置下的 `Clash 内核` 选项，点击 `Clash 内核` 旁的**齿轮图标**，如下图所示：

![Clash Verge 切换 Clash 内核](./assets/1706259903-ClashVerge-Change-ClashCore.jpg)

在弹出的窗口中可以看到软件自带的 Clash 内核列表，点击 `Clash Meta` 之后点击重启内核，即可切换软件内核为 Clash Meta，如下图所示：

![Clash Verge 切换 Clash 内核至 Clash Meta](./assets/1706259941-ClashVerge-Change-ClashCore-to-ClashMeta.jpg)

Clash Meta 内核支持 VLESS 订阅地址直接导入，Clash Meta 是 Clash 内核的二次开发版本。