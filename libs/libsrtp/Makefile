#
# Copyright (C) 2017 OpenWrt.org
# Copyright (C) 2017 Jiri Slachta <jiri@slachta.eu>
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
include $(TOPDIR)/rules.mk

PKG_NAME:=libsrtp
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-22
PKG_SOURCE_VERSION:=9ba0b8877b0cc2ce19f4d5e13f9bfe55338dfb39
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-9ba0b8877b0c.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/cisco/libsrtp/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=880dc676ff89bbd700abdcb845d068e20533793a786326321d454f3166b2094d
PKG_BUILD_DIR:=$(BUILD_DIR)/libsrtp-9ba0b8877b0cc2ce19f4d5e13f9bfe55338dfb39

PKG_MAINTAINER:=Jiri Slachta <jiri@slachta.eu>
PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSE
PKG_CPE_ID:=cpe:/a:cisco:libsrtp

include $(INCLUDE_DIR)/package.mk

CONFIGURE_ARGS+=--enable-openssl
TARGET_LDFLAGS+=-Wl,--as-needed

define Package/libsrtp3
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Secure RTP (SRTP) library, v$(PKG_VERSION)
  URL:=https://github.com/cisco/libsrtp
  DEPENDS:=+libopenssl
  ABI_VERSION:=1
endef

define Package/libsrtp3/description
Open-source implementation of the Secure Real-time Transport
Protocol (SRTP) originally authored by Cisco Systems, Inc.
It is available under a BSD-style license.
endef

define Build/Install
	$(call Build/Install/Default,all shared_library install)
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/srtp3 $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libsrtp3.{a,so*} $(1)/usr/lib/
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libsrtp3.pc $(1)/usr/lib/pkgconfig/
endef

define Package/libsrtp3/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) \
		$(PKG_INSTALL_DIR)/usr/lib/libsrtp3.so.$(ABI_VERSION)* \
		$(1)/usr/lib/
endef

$(eval $(call BuildPackage,libsrtp3))
