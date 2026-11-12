#
# Copyright (C) 2016 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=asterisk-g72x
PKG_VERSION:=20261113
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-09-07
PKG_SOURCE_VERSION:=5106838f3aabf8fe09fa3780a8e9d3ed4c2a0063
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-5106838f3aab.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/arkadijs/asterisk-g72x/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=2f0b21439f5b0f3bb83393b683cdc57876ebe94beb50da97a9b7730a31731c32
PKG_BUILD_DIR:=$(BUILD_DIR)/asterisk-g72x-5106838f3aabf8fe09fa3780a8e9d3ed4c2a0063

PKG_FIXUP:=autoreconf
PKG_INSTALL:=1

PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=README.md
PKG_MAINTAINER:=Alex Samorukov <samm@os2.kiev.ua>

include $(INCLUDE_DIR)/package.mk

define Package/asterisk-codec-g729
  SUBMENU:=Telephony
  SECTION:=net
  CATEGORY:=Network
  TITLE:=G.729 codec support
  URL:=http://asterisk.hosting.lv
  DEPENDS:=asterisk +bcg729
endef

define Package/asterisk-codec-g729/description
 Asterisk G.729 codec based on bcg729 implementation.
endef

CONFIGURE_ARGS+= \
	--with-bcg729 \
	--enable-shared \
	--with-asterisk-includes=$(STAGING_DIR)/usr/include

define Package/asterisk-codec-g729/install
	$(INSTALL_DIR) $(1)/usr/lib/asterisk/modules
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/lib/asterisk/modules/codec_g729.so \
		$(1)/usr/lib/asterisk/modules/
endef

$(eval $(call BuildPackage,asterisk-codec-g729))
