# SmartDNS One

SmartDNS One is SmartDNS with a web management interface and companion apps. It runs on your own router or Linux machine and adds:

- a web dashboard: query log, statistics, device management and diagnostics
- remote access from your phone or computer to your home network
- file transfer between your own devices
- an optional AI assistant

This repository only publishes the release packages. Download them from **[Releases](../../releases/latest)**.

[中文说明](#中文说明)

## Downloads

Every release contains the following files. `<version>` is the release tag, for example `v1.0.14.13`.

| Platform | File |
|---|---|
| OpenWrt, 64-bit ARM (apk / ipk) | `SmartDNS-One-<version>-openwrt-aarch64.apk` / `.ipk` |
| OpenWrt, x86-64 (apk / ipk) | `SmartDNS-One-<version>-openwrt-x86_64.apk` / `.ipk` |
| Debian / Ubuntu, 64-bit ARM | `SmartDNS-One-<version>-debian-arm64.deb` |
| Debian / Ubuntu, x86-64 | `SmartDNS-One-<version>-debian-amd64.deb` |
| Other Linux, 64-bit ARM | `SmartDNS-One-<version>-linux-arm64.tar.gz` |
| Other Linux, x86-64 | `SmartDNS-One-<version>-linux-x64.tar.gz` |
| Android app | `SmartDNS-One-<version>-android.apk` |
| Windows app | `SmartDNS-One-<version>-windows-x64.exe` |
| Linux client (command line), 64-bit ARM / x86-64 | `SmartDNS-One-<version>-client-linux-arm64.deb` / `-client-linux-amd64.deb` (also `.tar.gz`) |

Only 64-bit ARM and x86-64 are provided.

## Installation

**OpenWrt** (upload the file to the router first):

```sh
apk add --allow-untrusted SmartDNS-One-<version>-openwrt-aarch64.apk   # OpenWrt 24.10 and later
opkg install SmartDNS-One-<version>-openwrt-aarch64.ipk                 # earlier releases
```

**Debian / Ubuntu:**

```sh
sudo apt install ./SmartDNS-One-<version>-debian-amd64.deb
sudo systemctl enable --now smartdns
```

**Other Linux:**

```sh
tar xzf SmartDNS-One-<version>-linux-x64.tar.gz
cd smartdns && sudo ./install -i      # ./install -u uninstalls
```

After installation, open the web interface at `http://<device address>:6080`.

**Android / Windows:** install the app, then pair it with your router by scanning the QR code shown in the router's web interface.

## Verifying a download

GitHub shows the SHA-256 of every file on the release page. Compare it with your download:

```sh
sha256sum SmartDNS-One-<version>-*.deb        # Linux
certutil -hashfile SmartDNS-One-<version>-windows-x64.exe SHA256   # Windows
```

## Editions and licence

SmartDNS One has Free, Pro and Max editions. A new installation starts with a 90-day trial of all features. DNS resolution, the query log, the dashboard and diagnostics keep working without a subscription. Prices and editions are shown at [smartdnscloud.com](https://www.smartdnscloud.com).

Use of SmartDNS One is subject to the [privacy policy, software licence agreement and terms of service](https://www.smartdnscloud.com/legal/).

The DNS engine is the open-source [SmartDNS](https://github.com/pymumu/smartdns), licensed under GPLv3; its source code is available there. The management plugin and the apps are proprietary and are published here in binary form only.

## Support

Email [support@smartdnscloud.com](mailto:support@smartdnscloud.com). This repository does not accept issues or pull requests.

---

## 中文说明

SmartDNS One 是带网页管理界面和配套 App 的 SmartDNS，运行在你自己的路由器或 Linux 设备上，提供：

- 网页管理：查询日志、统计、设备管理与诊断
- 用手机或电脑远程访问家里的网络
- 自己的设备之间互传文件
- 可选的 AI 助手

本仓库只发布安装包，请到 **[Releases](../../releases/latest)** 下载。文件名与上面的英文表格相同，只提供 64 位 ARM（aarch64）和 x86-64 版本。

**安装**

- OpenWrt：上传到路由器后执行 `apk add --allow-untrusted <文件>.apk`（OpenWrt 24.10 及以后），旧版本用 `opkg install <文件>.ipk`。
- Debian / Ubuntu：`sudo apt install ./<文件>.deb`，然后 `sudo systemctl enable --now smartdns`。
- 其他 Linux：解压 tar.gz，在 `smartdns` 目录执行 `sudo ./install -i`（`-u` 卸载）。
- 安装后浏览器打开 `http://<设备地址>:6080`。
- Android / Windows：安装 App 后，扫描路由器网页界面上的二维码完成配对。

**校验**：Release 页面显示每个文件的 SHA-256，可以和下载文件的 `sha256sum` 结果对比。

**版本与许可**：有 Free、Pro、Max 三个版本。首次安装可免费试用全部功能 90 天；DNS 解析、查询日志、仪表盘和诊断不订阅也能一直使用。使用即表示同意[隐私政策、软件许可协议与服务条款](https://www.smartdnscloud.com/legal/)。DNS 引擎是开源的 [SmartDNS](https://github.com/pymumu/smartdns)（GPLv3），源码在该仓库；管理插件和 App 为闭源软件，本仓库只提供编译好的程序。

**支持**：邮件 [support@smartdnscloud.com](mailto:support@smartdnscloud.com)。本仓库不接受 issue 和 pull request。
