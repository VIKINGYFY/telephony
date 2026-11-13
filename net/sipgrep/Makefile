#
# Copyright (C) 2016 - 2018 Daniel Engberg <daniel.engberg.lists@pyret.net>
# Copyright (C) 2018 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=sipgrep
PKG_VERSION:=20261113
PKG_RELEASE:=2

PKG_SOURCE_DATE:=2026-11-12
PKG_SOURCE_VERSION:=e8b9d97cbc441058e7d5be04f5ab325afc02ea77
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-e8b9d97cbc44.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/sipcapture/sipgrep/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=20c65b3a7eaac7f7f8f58917723c2b8c9ed179b64ad8334f2c3c69a2e211d52c
PKG_BUILD_DIR:=$(BUILD_DIR)/sipgrep-e8b9d97cbc441058e7d5be04f5ab325afc02ea77

PKG_MAINTAINER:=
PKG_LICENSE:=GPL-3.0
PKG_LICENSE_FILES:=COPYING

PKG_FIXUP:=autoreconf
PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

PKG_CONFIG_DEPENDS:=CONFIG_IPV6

include $(INCLUDE_DIR)/package.mk

define Package/sipgrep
  SECTION:=utils
  CATEGORY:=Utilities
  SUBMENU:=Telephony
  DEPENDS:=+libpcap +libpcre2
  TITLE:=Command line tool to sniff, capture, display SIP messages
  URL:=https://github.com/sipcapture/sipgrep
endef

define Package/sipgrep/description
Powerful pcap-aware command line tool to sniff, capture, display and
troubleshoot SIP signaling over IP networks, allowing the user to
specify extended regular expressions matching against SIP headers.
endef

CONFIGURE_ARGS+=$(if $(CONFIG_IPV6),en,dis)able-ipv6

define Package/sipgrep/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/sipgrep $(1)/usr/bin
endef

$(eval $(call BuildPackage,sipgrep))
