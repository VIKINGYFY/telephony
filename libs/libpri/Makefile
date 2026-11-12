#
# Copyright (C) 2015 - 2018 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=libpri
PKG_VERSION:=20261113
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2023-08-16
PKG_SOURCE_VERSION:=1f66bb8d4aeff4600342fc258e0b0bb5a42260a8
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-1f66bb8d4aef.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/asterisk/libpri/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=aa42747d60b6c5e39d93c79ad7d33a94d11aa7ab6f53b4cb78dbe49dbb16ab92
PKG_BUILD_DIR:=$(BUILD_DIR)/libpri-1f66bb8d4aeff4600342fc258e0b0bb5a42260a8

PKG_MAINTAINER:=Daniel Golle <daniel@makrotopia.org>

PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/libpri
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=libpri Primary Rate ISDN implementation
  URL:=http://www.asterisk.org/
  DEPENDS:=+dahdi-tools-libtonezone
endef

define Package/libpri/description
	libpri is a C implementation of the Primary Rate ISDN specification. It was
	based on the Bellcore specification SR-NWT-002343 for National ISDN. As of
	May 12, 2001, it has been tested work with NI-2, Nortel DMS-100, and
	Lucent 5E Custom protocols on switches from Nortel and Lucent.
endef

MAKE_FLAGS += \
	OSARCH=Linux \
	LDCONFIG=ldconfig

define Build/Configure
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/*.h $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libpri*.a $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libpri*.so* $(1)/usr/lib/
endef

define Package/libpri/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libpri*.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libpri))
