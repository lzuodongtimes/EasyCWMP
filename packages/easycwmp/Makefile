# SPDX-License-Identifier: GPL-2.0-only
#
# EasyCWMP（TR-069 客户端）OpenWrt 包，源码取自 pivasoftware/easycwmp master
# (6094b867, 版本号 1.8.6)。包结构沿用上游自带的 ext/openwrt 布局。

include $(TOPDIR)/rules.mk

PKG_NAME:=easycwmp
PKG_VERSION:=1.8.6
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/pivasoftware/easycwmp.git
PKG_SOURCE_VERSION:=6094b8676bf59e25277958a8291d8fc673251311
PKG_SOURCE_DATE:=2019-12-17

PKG_FIXUP:=autoreconf
PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=COPYING

# microxml 只作为编译期依赖：先把它编进 staging_dir（头文件 + 库 + .pc）
# 供 easycwmpd 链接；不写进运行时 Depends。最终 libmicroxml.so 会被物理
# 拷进本包 /usr/lib，不再单独发布 libmicroxml apk。
PKG_BUILD_DEPENDS:=libmicroxml

PKG_CONFIG_DEPENDS:= \
	CONFIG_EASYCWMP_DEBUG \
	CONFIG_EASYCWMP_DEVEL \
	CONFIG_EASYCWMP_BACKUP_DATA_CONFIG \
	CONFIG_EASYCWMP_SCRIPTS_FULL \
	CONFIG_EASYCWMP_DATA_MODEL_TR181

include $(INCLUDE_DIR)/package.mk

define Package/easycwmp
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=CWMP client (TR-069)
  DEPENDS:=+libubus +libuci +libubox +libblobmsg-json +libjson-c +libcurl +curl
endef

define Package/easycwmp/description
  EasyCWMP is an open source implementation of the CWMP (TR-069)
  client protocol (CPE side).

  本包已把运行所需的 libmicroxml.so 并入 /usr/lib，单 apk 即可安装运行，
  不再依赖独立的 libmicroxml 包。microxml 上游许可证 LGPL-2.1-or-later，
  源码见 pivasoftware/microxml。
endef

define Package/easycwmp/config
  source "$(SOURCE)/Config.in"
endef

# cwmp.h 里 event_code_array 是不带 extern 的数组声明，被 13 个 .c 包含；
# GCC10+ 默认 -fno-common 会把这类 tentative 定义判成 multiple definition，
# 这里沿用老配方保留 -fcommon，链接再兜一道 --allow-multiple-definition。
TARGET_CFLAGS += -D_GNU_SOURCE -fcommon
# ubus.c 用 blobmsg_*、easycwmp.c/http.c 用 uloop/usock，链接显式带上
# libubox 与 libblobmsg_json，避免 unresolved symbol。
TARGET_LDFLAGS += -Wl,--allow-multiple-definition -Wl,-rpath-link=$(STAGING_DIR)/usr/lib -lubox -lblobmsg_json

CONFIGURE_ARGS += \
	--with-uci-include-path=$(STAGING_DIR)/usr/include \
	--with-libubox-include-path=$(STAGING_DIR)/usr/include \
	--with-libubus-include-path=$(STAGING_DIR)/usr/include

ifeq ($(CONFIG_EASYCWMP_DEBUG),y)
CONFIGURE_ARGS += --enable-debug
endif

ifeq ($(CONFIG_EASYCWMP_DEVEL),y)
CONFIGURE_ARGS += --enable-devel
endif

ifeq ($(CONFIG_EASYCWMP_BACKUP_DATA_CONFIG),y)
CONFIGURE_ARGS += --enable-backupdatainconfig
endif

CONFIGURE_ARGS += --enable-jsonc=1

define Package/easycwmp/conffiles
/etc/config/easycwmp
/usr/share/easycwmp/defaults
endef

define Package/easycwmp/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bin/easycwmpd $(1)/usr/sbin
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/ext/openwrt/config/easycwmp $(1)/etc/config/easycwmp
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ext/openwrt/init.d/easycwmpd $(1)/etc/init.d/easycwmpd
	# 把编译期编出的 microxml 共享库并入本包，运行时不再依赖独立 libmicroxml 包。
	$(INSTALL_DIR) $(1)/usr/lib
	[ -f "$(STAGING_DIR)/usr/lib/libmicroxml.so" ] || { echo "::error::staging 里没有 libmicroxml.so，无法并入 easycwmp 包"; exit 1; }
	$(INSTALL_DATA) $(STAGING_DIR)/usr/lib/libmicroxml.so $(1)/usr/lib/libmicroxml.so
ifeq ($(CONFIG_EASYCWMP_BACKUP_DATA_FILE),y)
	$(INSTALL_DIR) $(1)/etc/easycwmp
endif
ifeq ($(CONFIG_EASYCWMP_SCRIPTS_FULL),y)
	$(INSTALL_DIR) $(1)/usr/share/easycwmp/functions
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/ext/openwrt/scripts/defaults $(1)/usr/share/easycwmp/defaults
	$(CP) $(PKG_BUILD_DIR)/ext/openwrt/scripts/functions/common/* $(1)/usr/share/easycwmp/functions/
ifeq ($(CONFIG_EASYCWMP_DATA_MODEL_TR181),y)
	$(CP) $(PKG_BUILD_DIR)/ext/openwrt/scripts/functions/tr181/* $(1)/usr/share/easycwmp/functions/
else
	$(CP) $(PKG_BUILD_DIR)/ext/openwrt/scripts/functions/tr098/* $(1)/usr/share/easycwmp/functions/
endif
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ext/openwrt/scripts/easycwmp.sh $(1)/usr/sbin/easycwmp
	chmod +x $(1)/usr/share/easycwmp/functions/*
else
	$(INSTALL_DIR) $(1)/usr/share/easycwmp/functions
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ext/openwrt/scripts/functions/common/ipping_launch \
		$(1)/usr/share/easycwmp/functions/ipping_launch
endif
endef

$(eval $(call BuildPackage,easycwmp))
