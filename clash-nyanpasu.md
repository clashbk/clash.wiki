# Clash Nyanpasu 使用教程

Clash Nyanpasu 是基于 Clash Verge 二次开发，同时也跟 Clash for Windows 界面设计有些类似，所以在使用体验上跟这两个客户端相差不大。熟悉这个两个项目的同学可以轻松切换。

![Clash Nyanpasu 使用教程](https://clashgithub.com/wp-content/uploads/2025/08/5fec428ca7d89a066889780b36cc1238.png)

## 下载安装

Clash Nyanpasu 支持 Windows、macOS、Linux 系统。GitHub下载页面 https://github.com/LibNyanpasu/clash-nyanpasu/releases

| 推荐下载                                                     | 版本说明              |
| ------------------------------------------------------------ | --------------------- |
| [Clash.Nyanpasu_1.5.0_x64_portable.zip](https://github.com/LibNyanpasu/clash-nyanpasu/releases/download/v1.5.0/Clash.Nyanpasu_1.5.0_x64_portable.zip) | Windows 便携版本      |
| [ Clash.Nyanpasu_1.5.0_x64.dmg](https://github.com/LibNyanpasu/clash-nyanpasu/releases/download/v1.5.0/Clash.Nyanpasu_1.5.0_x64.dmg) | macOS Intel 芯片      |
| [Clash.Nyanpasu_1.5.0_aarch64.dmg](https://github.com/LibNyanpasu/clash-nyanpasu/releases/download/v1.5.0/Clash.Nyanpasu_1.5.0_aarch64.dmg) | macOS M1/M2/M3 芯片   |
| [clash-nyanpasu_1.5.0_amd64.deb](https://github.com/LibNyanpasu/clash-nyanpasu/releases/download/v1.5.0/clash-nyanpasu_1.5.0_amd64.deb) | 64位 Linux 系统安装包 |
| [clash-nyanpasu_1.5.0_amd64.AppImage.tar.gz](https://github.com/LibNyanpasu/clash-nyanpasu/releases/download/v1.5.0/clash-nyanpasu_1.5.0_amd64.AppImage.tar.gz) | 64位 Linux 系统运行包 |

## 添加订阅

启动后，在左边菜单中选择配置，然后在右边地址栏中输入机场订阅地址，然后点击导入添加

![-1](./assets/tutorial1.png)

导入成功后，下方会显示订阅中包含的代理节点信息，如下图

![-2](./assets/tutorial2.png)

在左边菜单中选择代理，可以看到当前的所有节点。首先点击上方按钮对所有节点测速，然后在下方选择合适的线路。

![-3](./assets/tutorial3-1762779024251-4.png)

最后一步，选择系统代理。以 Windows 为例，在右下角托盘中找到应用图标，点击右键，选中系统代理，即可开启使用。

![-4](https://clashgithub.com/wp-content/uploads/2024/04/tutorial4-1024x614-1.png)

## 选择代理模式

Clash Nyanpasu 支持三种代理模式，可以根据自己的需求进行选择切换

- 全局：所有请求都会通过代理服务器
- 规则：根据路由配置规则智能选择哪些请求通过代理服务器(推荐)
- 直连：所有请求都不通过代理服务器

全局模式可能会导致国内流量也走代理访问，除了网络会变慢外，还会消耗套餐流量。规则模式的好处就是区分国内国外的流量只有在规则内的国外网站才会走代理，这样即不影响国内访问速度，又节省套餐流量，所以如果没有什么特别的需求，一般选择 `规则` 即可。

然后在展开的节点组之中任意单击鼠标左键选择一个节点即可，如下图所示。

![Clash Nyanpasu 选择代理节点](./assets/1731227658-ClashNyanpasu-Proxies-Choose.jpg)

上图中界面右小角的图标为延迟测试，在出来的结果当中，数字越小则表明速度越快。

### 启用代理

启用系统代理，需要点击界面左侧菜单 `概览` 选项卡，找到 `代理接管状态` 并单击 `系统代理` 即可，开启状态下代理接管状态字样旁边会出现 Success 字样，如下图所示。

![Clash Nyanpasu 启用代理](./assets/1731230431-ClashNyanpasu-Dashboard-System-Proxy.jpg)

启动代理后系统托盘的图标会变成红色猫咪，以下是系统托盘图标颜色说明。

| 图标                                                         | 说明            |
| ------------------------------------------------------------ | --------------- |
| ![Clash Nyanpasu 代理关闭状态](./assets/1731231202-clashnyanpasu-icon-white.png) | 代理关闭状态    |
| ![Clash Nyanpasu 代理开启状态](./assets/1731231194-clashnyanpasu-icon-pink.png) | 代理开启状态    |
| ![Clash Nyanpasu TUN模式开启状态](./assets/1731231210-clashnyanpasu-icon-blue.png) | TUN模式开启状态 |

系统托盘图标说明



### 设置开机自动启动

设置开机自启动，需要点击界面左侧菜单 `设置` 选项卡，找到 `开机自启` 并单击 `开机自启` 即可，开启状态底色为蓝色，如下图所示为开启状态。

![Clash Nyanpasu 开机自动启动](./assets/1731231810-ClashNyanpasu-Settings-Start-with-Windows.jpg)

### 更新配置文件

点击界面左侧菜单 `配置`，点击 `更新图标` 即可更新所有配置文件，如下图所示。

![Clash Nyanpasu 更新配置文件](./assets/1731232089-ClashNyanpasu-Profiles-Update.jpg)

机场推荐：

- 【 [ORYMI（点击注册）](https://www.orymi.net/#/register?code=rDsEp8Hf)】  免费20g流量，免费观看netflix、disney+、primevideo、hbomax   九折优惠码：LxwSsaay
- 【 [星辰加速（点击注册）](https://www.starlinkboost.com/#/register?code=9kfk8enH)】  150G/9元/月  解锁流媒体及ChatGPT等AI   九折优惠码：3UJuVnqS