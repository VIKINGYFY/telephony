#
# Copyright (C) 2016 OpenWrt.org
# Copyright (C) 2016 Cesnet, z.s.p.o.
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=asterisk-chan-sccp
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2023-12-19
PKG_SOURCE_VERSION:=90dc24f29e1c598ad0867bc7601fdf8a3b5d31e6
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-90dc24f29e1c.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/chan-sccp/chan-sccp/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=f32c5b3de53df05beaa90ee5d45ff19da92cffc61a7ffa6a132a02ab3d9e3604
PKG_BUILD_DIR:=$(BUILD_DIR)/chan-sccp-90dc24f29e1c598ad0867bc7601fdf8a3b5d31e6

# Updated to v4.3.3 release

PKG_FIXUP:=autoreconf

PKG_LICENSE:=GPL-1.0
PKG_LICENSE_FILES:=COPYING LICENSE
PKG_MAINTAINER:=Jiri Slachta <jiri@slachta.eu>

PKG_INSTALL:=1

# need iconv.m4, otherwise error during autoreconf
PKG_BUILD_DEPENDS:=gettext-full

include $(INCLUDE_DIR)/package.mk
# chan-sccp needs iconv
include $(INCLUDE_DIR)/nls.mk

define Package/asterisk-chan-sccp
  SUBMENU:=Telephony
  SECTION:=net
  CATEGORY:=Network
  TITLE:=SCCP channel support
  URL:=https://github.com/chan-sccp/chan-sccp
  DEPENDS:=asterisk $(ICONV_DEPENDS) +libltdl \
	  +asterisk-bridge-holding \
	  +asterisk-bridge-native-rtp \
	  +asterisk-bridge-simple \
	  +asterisk-bridge-softmix \
	  +asterisk-res-stasis-device-state
  CONFLICTS:=asterisk-chan-skinny
endef

define Package/asterisk-chan-sccp/description
Replacement for the SCCP channel driver (chan_skinny) in Asterisk.
Extended features include shared lines, presence / BLF, customizable
feature buttons and custom device state.
endef

CONFIGURE_ARGS += \
	--disable-debug \
	--enable-advanced-functions \
	--enable-conference \
	--enable-video \
	--with-asterisk=$(STAGING_DIR)/usr

define Package/asterisk-chan-sccp/conffiles
/etc/asterisk/sccp.conf
endef

define Package/asterisk-chan-sccp/install
	$(INSTALL_DIR) $(1)/etc/asterisk
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/etc/asterisk/sccp.conf $(1)/etc/asterisk
	$(INSTALL_DIR) $(1)/usr/lib/asterisk/modules
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/lib/asterisk/modules/chan_sccp.so $(1)/usr/lib/asterisk/modules/
endef

$(eval $(call BuildPackage,asterisk-chan-sccp))
