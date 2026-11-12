#
# Copyright (C) 2017 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=freeswitch-mod-bcg729
PKG_VERSION:=20261113
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2025-07-30
PKG_SOURCE_VERSION:=4203247dee4719545005ec7ab9ea536fc83df1d8
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-4203247dee47.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/xadhoom/mod_bcg729/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=4960b3e81ceed9280cad763736fcaa3a3014b763a5051502312a40958663e1d4
PKG_BUILD_DIR:=$(BUILD_DIR)/mod_bcg729-4203247dee4719545005ec7ab9ea536fc83df1d8

PKG_MAINTAINER:=

PKG_LICENSE:=MPL-1.1
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

BCG729_MOD_DIR:=/usr/lib/freeswitch/mod

BCG729_CFLAGS:=\
	$(FPIC) \
	$(TARGET_CFLAGS) \
	-fno-exceptions \
	-Wall \
	-std=c99 \
	-pedantic

BCG729_INCLUDES:= \
	$(TARGET_CPPFLAGS) \
	-I$(STAGING_DIR)/usr/include/bcg729 \
	-I$(STAGING_DIR)/usr/include/freeswitch

BCG729_LDFLAGS:=-lm -Wl,-shared -lbcg729 -Wl,-Bdynamic

define Package/freeswitch-mod-bcg729
  TITLE:=bcg729 module
  SUBMENU:=Telephony
  SECTION:=net
  CATEGORY:=Network
  URL:=https://github.com/xadhoom/mod_bcg729
  DEPENDS:=freeswitch +bcg729
endef

define Package/freeswitch-mod-bcg729/description
FreeSWITCH G.729 module using the opensource bcg729 implementation by
Belledonne Communications.
endef

define Package/freeswitch-mod-bcg729/install
	$(INSTALL_DIR) $(1)$(BCG729_MOD_DIR)
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mod_bcg729.so $(1)$(BCG729_MOD_DIR)
endef

define Build/Compile
	cd $(PKG_BUILD_DIR) && \
	$(TARGET_CC) \
		$(BCG729_CFLAGS) \
		$(BCG729_INCLUDES) \
		-c mod_bcg729.c && \
	$(TARGET_CC) \
		$(BCG729_CFLAGS) \
		$(BCG729_INCLUDES) \
		-shared \
		-Xlinker \
		-x \
		-o mod_bcg729.so \
		mod_bcg729.o \
		$(BCG729_LDFLAGS)
endef

$(eval $(call BuildPackage,freeswitch-mod-bcg729))
