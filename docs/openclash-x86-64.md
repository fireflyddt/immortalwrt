# 在 x86-64 软路由上通过 GitHub Actions 编译 ImmortalWrt + OpenClash + iStore

本仓库在 ImmortalWrt 的 x86-64 构建流程基础上增加了专用工作流：
[`.github/workflows/build-x86-64-openclash.yml`](../.github/workflows/build-x86-64-openclash.yml)。

同一轮运行会并行编译并发布两套固件：

- **原版（`stock`）**：保留 ImmortalWrt 原始网络默认值，LAN 为静态 `192.168.1.1/24`，由设备提供 LAN DHCP 服务；
- **旁路由版（`bypass`）**：LAN 默认作为主路由的 DHCP 客户端获取 IPv4 地址、网关与 DNS，关闭自身的 LAN DHCP/RA 服务，不再需要手工设置固定 IP。

两套固件都使用简体中文 LuCI，内置 ImmortalWrt feeds 自带的 `luci-app-openclash`、随仓库提供的系统 `mihomo`，以及来自 iStore 官方 feed 的 `luci-app-store`。

## 工作流做了什么

1. 更新并安装 ImmortalWrt feeds，以及 [`feeds.conf.default`](../feeds.conf.default) 中新增的 iStore feed；
2. 从 ImmortalWrt 的 `luci` feed 选取 `luci-app-openclash`，从本仓库的 [`package/mihomo`](../package/mihomo) 编译系统 Mihomo 内核；
3. 把最终 rootfs 中 OpenClash 的默认内核路径 `/etc/openclash/core/clash_meta` 指向系统 `/usr/libexec/mihomo`，避免首次启动时联网下载内核；
4. 编译 x86-64 generic 的 Legacy BIOS 与 UEFI 镜像；
5. 从最终 rootfs 检查 OpenClash、Mihomo、iStore、中文语言配置以及旁路由网络默认值；
6. 原版与旁路由版分别上传 artifact，全部成功后合并到一个 GitHub Release。

构建矩阵的两个变体都配置 `CONFIG_PACKAGE_luci-app-openclash=y`、`CONFIG_PACKAGE_mihomo=y` 和 `CONFIG_PACKAGE_luci-app-store=y`。旁路由版只额外覆盖最终 rootfs 中的两个默认配置文件，不修改 ImmortalWrt 源码或软件包：

- [`router/bypass/etc/config/network`](../router/bypass/etc/config/network)：LAN 使用 `br-lan`，只桥接 `eth0`，`proto` 为 `dhcp`；
- [`router/bypass/etc/config/dhcp`](../router/bypass/etc/config/dhcp)：保留 dnsmasq DNS 能力，关闭 LAN 的 DHCPv4、DHCPv6、RA，并让 odhcpd 不作为主 DHCPv4 服务器。

工作流会用 [`router/verify_bypass_rootfs.py`](../router/verify_bypass_rootfs.py) 检查旁路由版最终 rootfs：没有固定 LAN 地址和 WAN 接口、LAN 确实为 `dhcp`、DHCP/RA 服务均已关闭、防火墙允许 LAN 侧访问管理界面。

## 软件包来源

### OpenClash

ImmortalWrt 的 `luci` feed 已集成 OpenClash，不需要另外克隆 OpenClash 的 LuCI 源码：

- `immortalwrt/luci` 的 `master` 分支提供 `luci-app-openclash`（首次构建时为 `0.48.002`）；
- OpenClash 的 LuCI 页面、服务脚本、中文语言文件和相关依赖随包编入固件。

### Mihomo

OpenClash 默认从 `/etc/openclash/core/clash_meta` 启动 Meta 内核。ImmortalWrt 官方 feed 没有直接提供适配该路径的 Mihomo 包，因此本仓库随附了 [`package/mihomo`](../package/mihomo)：

- 打包定义来自 `coolsnowwolf/packages` 项目的 `net/mihomo`（首次引入时对应其提交 `6464fe82c6d84aea21144d6602408404cac7db1f`）；
- 构建时从 MetaCubeX/mihomo 的源码编译 x86-64 版本，首次构建时为 `1.19.35-r5`；
- 安装为 `/usr/libexec/mihomo`，并由软件包提供 `/usr/bin/mihomo` 入口；
- 工作流在 rootfs 中建立 `/etc/openclash/core/clash_meta -> /usr/libexec/mihomo` 符号链接，OpenClash 启动时会把它作为本地 Meta 内核使用，正常情况下无需在 LuCI 里重新下载内核。

### iStore

iStore 使用官方独立 feed，已写入 [`feeds.conf.default`](../feeds.conf.default)：

```text
src-git istore https://github.com/linkease/istore.git;main
```

首次构建时选中的包包括：

- `luci-app-store`（首次构建时为 `0.2.1-r1`）；
- `luci-lib-taskd`（`1.0.26`）、`luci-lib-xterm`（`4.18.0`）；
- `taskd`（`1.0.3-r2`）。

本构建使用 APK 包管理格式（`CONFIG_USE_APK=y`），iStore 包会安装 APK 密钥和兼容仓库配置，因此可以在固件内直接打开 iStore 应用商店。iStore 官方说明其软件仓库主要面向 `x86_64` 和 `arm64`，本仓库正是 `x86_64` 构建；具体应用是否可安装仍取决于对应插件自身的依赖。

OpenClash、Mihomo 和 iStore 的版本会随 feed 更新或仓库内的软件包更新而变化；实际编入的版本以 Release 附件中的 `stock-openclash-info.txt`、`bypass-openclash-info.txt` 和各自的软件包清单为准。

## 触发构建

向 `fireflyddt/immortalwrt` 的 `master` 分支推送工作流、`feeds.conf.default`、`package/mihomo/` 或 `router/` 下的文件会自动触发构建。也可以在 GitHub 上手动触发：

1. 打开 [Actions](https://github.com/fireflyddt/immortalwrt/actions)；
2. 选择 **Build x86-64 ImmortalWrt with OpenClash and iStore**；
3. 点击 **Run workflow**，分支选择 `master`，然后确认运行。

修改 [`router/verify_bypass_rootfs.py`](../router/verify_bypass_rootfs.py) 也会触发新构建。工作流的 `build` 任务为 `stock`、`bypass` 两个矩阵任务，并行运行，各自超时 360 分钟。首次构建需要准备编译工具链，通常耗时较长；工作流会缓存并复用 `dl/` 下载目录，但每个变体仍会独立完成工具链和固件编译。

## 获取固件

构建成功后，可在以下两处下载：

- Actions 运行记录页底部的 Artifacts（保留 3 天）：
  - `immortalwrt-x86-64-openclash-istore-stock`
  - `immortalwrt-x86-64-openclash-istore-bypass`
- 仓库 [Releases](https://github.com/fireflyddt/immortalwrt/releases)：标签以 `x86-64-openclash-istore-` 开头。每个 Release 同时包含两套变体。

Release 中每套变体的文件名带变体前缀（`stock-` 或 `bypass-`），例如：

- `stock-*-squashfs-combined-efi.img.gz`：原版 UEFI 启动镜像；
- `stock-*-squashfs-combined.img.gz`：原版 Legacy BIOS 启动镜像；
- `bypass-*-squashfs-combined-efi.img.gz`：旁路由版 UEFI 启动镜像；
- `bypass-*-squashfs-combined.img.gz`：旁路由版 Legacy BIOS 启动镜像；
- `stock-*-squashfs-rootfs.img.gz` / `bypass-*-squashfs-rootfs.img.gz`：对应变体的根文件系统；
- `stock-*.manifest`、`bypass-*.manifest`、内核、`config.buildinfo`、`profiles.json`、`openclash-info.txt` 等构建信息；
- 一个统一的 `SHA256SUMS`，下载后可运行 `sha256sum -c SHA256SUMS` 校验所有附件。

## 两套固件怎么选、怎么用

### 原版（`stock-`）

保持 ImmortalWrt 原有的 LAN 默认网络配置：

- 管理地址：`http://192.168.1.1`；
- 默认账号：`root`，默认密码为空；
- LAN 自带 DHCP 服务与路由广播，适合做主路由，或希望使用传统固定管理地址的场景。

首次登录后请立即设置密码。

### 旁路由版（`bypass-`）

旁路由版是单臂旁路由的基础网络默认配置：

- 默认只启用以太网口 `eth0`，它属于 `br-lan`；其他以太网口不加入 LAN，也不配置 WAN；
- LAN 的 IPv4 地址、网关和 DNS 全部通过主路由的 DHCP 自动获得，没有固定的 `192.168.1.1`；
- 关闭 `eth0` 所在的 LAN 上的 DHCPv4、DHCPv6 和路由器通告（RA），避免抢占主路由的 DHCP 服务；
- 保留 dnsmasq DNS 与 LuCI 的 LAN 访问权限；防火墙 LAN 区域允许输入。

使用步骤：

1. 将主路由的 LAN 口接到软路由的第一个有线网口（`eth0`，一般为板载第一张网卡/LAN1）。不要同时把多个软路由网口接回主路由，以免形成二层环路。
2. 等待软路由通过 DHCP 取得地址。登录主路由管理页，在 DHCP 客户端列表/租约列表中查找主机名为 `ImmortalWrt` 或对应网口 MAC 地址的新地址。
3. 浏览器访问 `http://<主路由分配的 IP>`，默认账号 `root`、默认密码为空，首次登录后立即设置密码。
4. 如需主路由下的设备经软路由代理，需要在设备或主路由中把网关、DNS 指向旁路由地址。**仅插线不会修改主路由下发的默认网关/DNS。**

旁路由地址由主路由租约决定，可能随租约时间或网段变化。若希望地址更稳定，请在主路由中为旁路由 `eth0` 的 MAC 地址设置静态 DHCP 租约。若主路由客户端列表里看不到，先确认网线接在 `eth0`、主路由 LAN 的 DHCP 服务正常且没有保留旧固件配置。

> 如果刷机时保留旧的 LAN 配置，新的 DHCP 客户端默认会被旧配置覆盖。首次从原版或其他系统切换到旁路由版时，请勿保留配置；刷完后可在 LuCI 中重新配置订阅、语言等个人设置。

## 刷入软路由

OpenClash、Mihomo 和 iStore 已直接编入两套固件，不需要单独安装。刷机前请备份现有配置，并确认软路由的启动方式（UEFI 或 Legacy BIOS）。

### 从 LuCI 刷入

1. 登录现有 ImmortalWrt/OpenWrt 的 LuCI；
2. 进入「系统 → 备份/升级」；
3. 根据目标变体和启动方式选择 `stock-*-squashfs-combined-efi.img.gz`、`stock-*-squashfs-combined.img.gz`、`bypass-*-squashfs-combined-efi.img.gz` 或 `bypass-*-squashfs-combined.img.gz`；
4. 首次从其他系统切换，或在原版/旁路由版之间切换时，不要勾选保留配置；
5. 刷写并等待设备重启。

### 从裸机或虚拟机刷入

将镜像解压后写入软路由的系统盘（例如 Linux 下使用 `dd`），不要写入数据盘。虚拟机可直接挂载解压后的镜像作为磁盘启动。

## 配置 OpenClash

两套固件都内置以下组件：

- `luci-app-openclash` 服务脚本与 LuCI 页面；
- `mihomo`：系统 Mihomo 内核，安装为 `/usr/libexec/mihomo`，并由软件包提供 `/usr/bin/mihomo` 入口；
- 运行时依赖：`dnsmasq-full`、`kmod-tun`、`kmod-inet-diag`、`kmod-nft-tproxy`、`bash`、`curl`、`ca-bundle`、`ip-full`、`ruby`、`ruby-yaml`、`unzip`、`luci-compat`。

为避免设备在没有任何代理配置时接管网络，OpenClash 服务安装后默认保持停用。配置步骤如下：

1. 登录 LuCI，进入「服务 → OpenClash」；
2. 在配置管理中导入订阅或上传自己的 Clash/Mihomo YAML 配置；
3. 回到运行状态页面，启用 OpenClash 并启动；
4. 按需调整运行模式、DNS、TUN 和防火墙设置。旁路由场景还需确认主路由/DHCP 下发的网关与 DNS 指向，或进入本机防火墙与代理设置，具体取决于你希望由哪些设备走代理。

固件已通过 `/etc/openclash/core/clash_meta -> /usr/libexec/mihomo` 使用系统 Mihomo，正常情况下不需要再通过「版本更新」页面联网下载内核。如果后续在页面中主动更新 OpenClash 内核，下载的内核会替换该路径；也可以继续使用已包含的系统内核而不再更新。

> 旁路由版只预置主路由 DHCP 客户端、关闭冲突的 DHCP 服务，不会自动修改主路由的 DHCP 设置，也不会自动替你选择 OpenClash 运行模式或订阅。

## 使用 iStore

1. 登录 LuCI 后，在顶部菜单进入 **iStore**（控制器路径为 `admin/store`）；
2. 在商店中浏览或搜索应用，按页面提示安装、升级或卸载；
3. iStore 首次启动会自动生成商店标识并加载兼容仓库配置；应用安装由固件内置的 APK 处理，具体插件依赖以各应用页面为准。

首次登录后不需要额外手动安装 iStore。若某个应用无法安装，通常是对应插件尚未提供适配当前 ImmortalWrt/APK 的版本，或依赖不满足；这不影响 OpenClash 和其他已内置功能的使用。

## 手动重新触发

在已登录 `gh` 的本机可以执行：

```bash
gh workflow run build-x86-64-openclash.yml \
  --repo fireflyddt/immortalwrt --ref master
```

查看构建进度：

```bash
gh run list --repo fireflyddt/immortalwrt \
  --workflow build-x86-64-openclash.yml --limit 5
```
