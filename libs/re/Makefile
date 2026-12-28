#
# Copyright (C) 2010-2017 OpenWrt.org
# Copyright (C) 2010 Alfred E. Heggestad
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
include $(TOPDIR)/rules.mk

PKG_NAME:=re
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-16
PKG_SOURCE_VERSION:=d095babf6b6d15f83abd9d5ae7f8c645b04078ea
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-d095babf6b6d.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/baresip/re/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=d1f44be7668fed3e839bea095bd41dec981a169560efb15b29a56a6459b8b102
PKG_BUILD_DIR:=$(BUILD_DIR)/re-d095babf6b6d15f83abd9d5ae7f8c645b04078ea

PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=docs/COPYING
PKG_MAINTAINER:=Jiri Slachta <jiri@slachta.eu>

PKG_BUILD_PARALLEL:=1
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/libre
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  DEPENDS:=+libopenssl +zlib
  TITLE:=Generic library for real-time communications with async IO support
  URL:=https://github.com/baresip/re
  ABI_VERSION:=46
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr
	$(CP) $(PKG_INSTALL_DIR)/usr/* $(1)/usr
endef

define Package/libre/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libre.so.* $(1)/usr/lib
endef

$(eval $(call BuildPackage,libre))
