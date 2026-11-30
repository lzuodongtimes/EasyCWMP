# EasyCWMP（PonWrt apk 构建）

给 PonWrt（an7581 / an7583，内核 6.18、apk 包管理）编译 **EasyCWMP TR-069 客户端** 的可安装 apk，GitHub Actions 全程构建，不再依赖本地/云电脑环境。

- 上游源码：`pivasoftware/easycwmp` master = `6094b867`（版本号 1.8.6）+ `pivasoftware/microxml` `80a15162`
- 构建基线：`pbs05/ponwrt` `f6977f29`，直接用它自带的 `configs/an7581.config` / `configs/an7583.config`
- 产物：`easycwmp-*.apk`（TR-181 数据模型 + 完整脚本）、`libmicroxml-*.apk`（它依赖的 XML 库）

## 结构

```
packages/libmicroxml/Makefile   # 上游只有 configure.in/Makefile.in，这里直接编 .so 并装头文件
packages/easycwmp/Makefile      # 上游 ext/openwrt 布局改造，源码走 git
packages/easycwmp/Config.in     # 数据模型 / 备份方式 / debug 开关
.github/workflows/build.yml     # 拉 ponwrt → feeds → 放包 → defconfig → 全量编译 → 收 apk
```

## 编译流程（workflow 做的事）

1. 按固定 SHA 拉 ponwrt（`git fetch --depth 1`），确保可复现；
2. `./scripts/feeds update -a && ./scripts/feeds install -a`（curl/libcurl 等在 feeds 里）；
3. 把 `packages/*` 拷进 `src/package/`；
4. 用仓库自带 config，追加 `CONFIG_PACKAGE_easycwmp=y` 后 `make defconfig`，并逐项校验符号没被 kconfig 丢弃（`easycwmp/libmicroxml/libcurl/curl/libubus/libuci/libubox/libjson-c` 全必须 `=y`；被丢说明依赖没解析上，直接失败）；
5. 全量 `make -j$(nproc)`（约 1.5–2 小时/目标，两个目标并行）；
6. 从 `bin/` 里收 `easycwmp*.apk`、`libmicroxml*.apk`，按目标前缀重命名（`an7581-easycwmp-….apk`）后上传并发布 release。

## 安装（在路由器上）

apk 是未签名的本地包，装的时候要放行：

```sh
# 先装依赖库，再装主包
apk add --allow-untrusted /tmp/an7583-libmicroxml-*.apk
apk add --allow-untrusted /tmp/an7583-easycwmp-*.apk

# 起服务
/etc/init.d/easycwmpd enable
/etc/init.d/easycwmpd start
```

配置在 `/etc/config/easycwmp`（ACS 地址等）；命令行工具是 `easycwmp`（可 `easycwmp get`、`easycwmp set` 之类，见 `/usr/share/easycwmp/functions/`）。

装完后核对：

```sh
apk info | grep -E 'easycwmp|microxml'
ls /usr/sbin/easycwmpd /usr/sbin/easycwmp
uci show easycwmp
logread | grep -i cwmp
```

## 注意

- **架构必须匹配**：apk 里带的架构跟着 `configs/an7581.config` / `an7583.config` 走，装到你现在的 PonWrt 固件（同源 ponwrt 构建）才对得上；换别的固件要重新编。
- `easycwmp` 依赖 `curl`/`libcurl` 等，固件里没有的话要么一起装，要么这份 apk 装不上（apk 会报缺依赖）。
- 只改了包配方（源码走 git，加 `PKG_CONFIG_DEPENDS`），没改上游代码；要改功能请回上游。
