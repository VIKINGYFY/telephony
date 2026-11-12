#
# Copyright (C) 2014 - 2018 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=spandsp
PKG_VERSION:=20261113
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-07-31
PKG_SOURCE_VERSION:=8f1e1646bdec99eac5fd2cd92c35563f736b9b89
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-8f1e1646bdec.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/freeswitch/spandsp/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=1cb9a0ee3a68a20e84db9702cb82ac643b27e15820e74eb5a69511952dfa27b2
PKG_BUILD_DIR:=$(BUILD_DIR)/spandsp-8f1e1646bdec99eac5fd2cd92c35563f736b9b89

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1
PKG_BUILD_DEPENDS:=tiff/host
PKG_FIXUP:=autoreconf

PKG_LICENSE:=LGPL-2.1 GPL-2.0
PKG_LICENSE_FILES:=COPYING
PKG_MAINTAINER:=Jiri Slachta <jiri@slachta.eu>

include $(INCLUDE_DIR)/package.mk

define Package/libspandsp
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=spandsp library
  DEPENDS:=+libjpeg-turbo +libtiff
  ABI_VERSION:=4
endef

CONFIGURE_VARS += \
	CC_FOR_BUILD="$(HOSTCC)" \
	CPPFLAGS_FOR_BUILD="$(HOST_CPPFLAGS)"

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libspandsp* $(1)/usr/lib/

	$(INSTALL_DIR) $(1)/usr/include
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/spandsp.h $(1)/usr/include/

	$(INSTALL_DIR) $(1)/usr/include/spandsp
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/spandsp/*.h $(1)/usr/include/spandsp/

	$(INSTALL_DIR) $(1)/usr/include/spandsp/private
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/spandsp/private/*.h $(1)/usr/include/spandsp/private/

	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/spandsp.pc $(1)/usr/lib/pkgconfig/
endef

define Package/libspandsp/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libspandsp*so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libspandsp))
