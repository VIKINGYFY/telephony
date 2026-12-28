#
# Copyright (C) 2016 - 2018 Daniel Engberg <daniel.engberg.lists@pyret.net>
# Copyright (C) 2018 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=sipgrep
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-28
PKG_SOURCE_VERSION:=a7f74eee8b27101974d897e6fad73d33286faea4
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-a7f74eee8b27.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/sipcapture/sipgrep/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=5a3765df3264302480e2bd1ed9cb3fe00be164ab1bcf0e6d3b71e9329140de8f
PKG_BUILD_DIR:=$(BUILD_DIR)/sipgrep-a7f74eee8b27101974d897e6fad73d33286faea4

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=COPYING

PKG_BUILD_DEPENDS:=golang/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/sipcapture/sipgrep
GO_PKG_BUILD_PKG:=$(GO_PKG)/cmd/sipgrep
GO_PKG_TAGS:=libpcap
GO_PKG_LDFLAGS_X:=$(GO_PKG)/internal/version.Commit=$(PKG_SOURCE_VERSION)

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/sipgrep
  SECTION:=utils
  CATEGORY:=Utilities
  SUBMENU:=Telephony
  DEPENDS:=$(GO_ARCH_DEPENDS) +libpcap
  TITLE:=Command line tool to sniff, capture, display SIP messages
  URL:=https://github.com/sipcapture/sipgrep
endef

define Package/sipgrep/description
Powerful pcap-aware command line tool to sniff, capture, display and
troubleshoot SIP signaling over IP networks, allowing the user to
specify extended regular expressions matching against SIP headers.
endef

$(eval $(call GoBinPackage,sipgrep))
$(eval $(call BuildPackage,sipgrep))
