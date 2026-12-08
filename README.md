# 壁虎 Behoo for OpenWrt

## 简介

壁虎 Behoo (顾名思义) 是一款 OpenWrt 路由器网络代理插件。

A practical censorship-circumvention project in network security.

- 官网：[https://behoo.us/openwrt](https://behoo.us/openwrt)
- 邮箱：`behooapp [at] gmail`



## 一键安装与更新

以 root 登录路由器的 SSH 或网页终端，复制 [GitHub 一键安装页](https://behooapp.github.io/Behoo4OpenWrt/) 的命令执行安装。


## 选择安装包

| 官方固件系列 | 对应文件 | 防火墙和界面 |
| --- | --- | --- |
| 25.12 | `apk/*.apk` | APK v3 内置 RSA 签名，fw4 / nftables，LuCI JS |
| 24.10、23.05、22.03 | `fw4/*.ipk` | opkg，fw4 / nftables，LuCI JS |
| 21.02 | `fw3/*.ipk` | opkg，fw3 / iptables，Lua LuCI 菜单 |


| 包架构 | ZIP 内的版本 |
| --- | --- |
| `x86_64`、`aarch64_generic`、`aarch64_cortex-a53`、`aarch64_cortex-a72` | APK、fw4 IPK、fw3 IPK |
| `arm_cortex-a7_neon-vfpv4`、`arm_cortex-a9_vfpv3-d16`、`arm_cortex-a15_neon-vfpv4` | APK、fw4 IPK、fw3 IPK |
| `mips_24kc`（大端）、`mipsel_24kc`（小端） | APK、fw4 IPK、fw3 IPK |
| `aarch64` | APK |
| `aarch64_cortex-a76` | APK、fw4 IPK |
| `arm_cortex-a9_vfpv3` | fw3 IPK |

根据架构，文件展开后约 46–53 MiB，安装包约 17–19 MiB。运行 `df -h /overlay /tmp` 检查写入空间和上传临时空间，并为规则库、订阅和依赖预留余量。
部分旧路由器需要 extroot 扩容才能安装。
