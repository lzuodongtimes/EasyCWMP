# SPDX-License-Identifier: GPL-2.0-only
#
# microxml —— EasyCWMP 依赖的轻量 XML 库（pivasoftware/microxml）。
#
# 上游只提供 configure.in / Makefile.in（无 configure、无 Makefile.am），
# 走 autotools 会卡在 autoreconf；这里直接按源码编译出 libmicroxml.so，
# config.h 按上游 config.h.in 的模板生成（必须带基础头文件，
# 否则 GCC14 会把隐式声明当错误）。

include $(TOPDIR)/rules.mk

PKG_NAME:=libmicroxml
PKG_VERSION:=1.0.0
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/pivasoftware/microxml.git
PKG_SOURCE_VERSION:=80a15162f3a8318c70e8688d8ecbfc38676bd9a2
PKG_SOURCE_DATE:=2018-06-14

PKG_LICENSE:=LGPL-2.1-or-later
PKG_LICENSE_FILES:=COPYING

include $(INCLUDE_DIR)/package.mk

define Package/libmicroxml
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=micro XML parsing library (microxml)
  DEPENDS:=
endef

define Package/libmicroxml/description
  Small XML parsing library used by EasyCWMP (fork of Mini-XML).
endef

TARGET_CFLAGS += -ffunction-sections -fdata-sections -D_GNU_SOURCE

define Build/Compile
	rm -f $(PKG_BUILD_DIR)/config.h
	printf '%s\n' \
		'/* generated config.h for microxml (musl / openwrt target) */' \
		'#include <stdio.h>' \
		'#include <stdlib.h>' \
		'#include <string.h>' \
		'#include <stdarg.h>' \
		'#include <ctype.h>' \
		'#define MXML_VERSION "microxml v1.0"' \
		'#define HAVE_LONG_LONG 1' \
		'#define HAVE_SNPRINTF 1' \
		'#define HAVE_VSNPRINTF 1' \
		'#define HAVE_STRDUP 1' \
		'#define HAVE_PTHREAD_H 1' \
		'extern char *_mxml_strdupf(const char *, ...);' \
		'extern char *_mxml_vstrdupf(const char *, va_list);' \
		> $(PKG_BUILD_DIR)/config.h
	cd $(PKG_BUILD_DIR) && \
	$(TARGET_CC) $(TARGET_CFLAGS) -std=gnu99 -I. -fPIC -shared \
		-Wl,-soname,libmicroxml.so \
		-o libmicroxml.so mxml-*.c \
		$(TARGET_LDFLAGS) -lpthread
endef

define Package/libmicroxml/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/libmicroxml.so $(1)/usr/lib/libmicroxml.so
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include $(1)/usr/lib $(1)/usr/lib/pkgconfig
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/microxml.h $(1)/usr/include/microxml.h
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/libmicroxml.so $(1)/usr/lib/libmicroxml.so
	$(INSTALL_DATA) ./files/microxml.pc $(1)/usr/lib/pkgconfig/microxml.pc
endef

$(eval $(call BuildPackage,libmicroxml))
