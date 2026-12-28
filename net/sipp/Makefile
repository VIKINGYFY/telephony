#
# Copyright (C) 2013-2015 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=sipp
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-26
PKG_SOURCE_VERSION:=a3d68e9c8a1e267cd2bf295ac47534263c439c4d
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-a3d68e9c8a1e.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/SIPp/sipp/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=53b25a0cc5429b90f017d47a795a3c8a8c66eed7b5bc2e9bec69dde332b544b2
PKG_BUILD_DIR:=$(BUILD_DIR)/sipp-a3d68e9c8a1e267cd2bf295ac47534263c439c4d

PKG_LICENSE:=GPL-2.0+ BSD-3-Clause Zlib
PKG_LICENSE_FILES:=LICENSE.txt

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

CMAKE_INSTALL:=1

PUGIXML_SOURCE_VERSION:=c8033ce9d039e7f9d134877c363397b3cfe20816

define Download/pugixml
  FILE:=pugixml-$(PUGIXML_SOURCE_VERSION).tar.gz
  URL:=https://codeload.github.com/zeux/pugixml/tar.gz/$(PUGIXML_SOURCE_VERSION)?
  HASH:=4ae8941bc2c19e176c13153e5f53cefa8498aacab0063823b1efdebc719797d9
endef

$(eval $(call Download,pugixml))

define Build/Prepare
	$(call Build/Prepare/Default)
	$(SED) 's/@VERSION@/$(PKG_VERSION)-r$(PKG_RELEASE)-$(PKG_SOURCE_VERSION)/g' \
		$(PKG_BUILD_DIR)/include/version.h.in
	$(CP) $(PKG_BUILD_DIR)/include/version.h.in $(PKG_BUILD_DIR)/include/version.h
	$(TAR) -C $(PKG_BUILD_DIR)/third_party/pugixml --strip-components=1 \
		-xf $(DL_DIR)/pugixml-$(PUGIXML_SOURCE_VERSION).tar.gz
endef

define Package/sipp
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=Telephony
  DEPENDS:=+libstdcpp +libncurses +libpcap +libpthread +libopenssl
  TITLE:=test tool / traffic generator for the SIP protocol
  URL:=http://sipp.sourceforge.net/
endef

define Package/sipp/description
 SIPp is a free Open Source test tool / traffic generator for the SIP
 protocol. It includes a few basic SipStone user agent scenarios (UAC and
 UAS) and establishes and releases multiple calls with the INVITE and BYE
 methods.
endef

# Otherwise OpenWrt's CPPFLAGS are ignored
TARGET_CFLAGS += $(TARGET_CPPFLAGS)

# Use "common" options, see build.sh (we don't have gsl though)
CMAKE_OPTIONS += \
	-DUSE_GSL=OFF \
	-DUSE_PCAP=ON \
	-DUSE_SCTP=OFF \
	-DUSE_LUA=OFF \
	-DUSE_SYSTEM_PUGIXML=OFF

define Package/sipp/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/sipp $(1)/usr/bin
endef

$(eval $(call BuildPackage,sipp))
