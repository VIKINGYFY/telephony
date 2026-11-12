# 
# Copyright (C) 2006-2018 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=bcg729
PKG_VERSION:=20261113
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-07-14
PKG_SOURCE_VERSION:=fb195811fe630415c9bf433c0c0bebde14314ff2
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-fb195811fe63.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/BelledonneCommunications/bcg729/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=9db19ca0767bbd164af2a196cfd488cb47d31c13ec8644139ba9c126a8037da1
PKG_BUILD_DIR:=$(BUILD_DIR)/bcg729-fb195811fe630415c9bf433c0c0bebde14314ff2

CMAKE_INSTALL:=1

PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE.txt
PKG_MAINTAINER:=Alex Samorukov <samm@os2.kiev.ua>

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/bcg729
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Software G729A encoder and decoder library written in C
  URL:=http://www.linphone.org/technical-corner/bcg729.html
endef

define Package/bcg729/description
 Bcg729 is a software G729A encoder and decoder library written in C, developed
 by Belledonne Communications, the company supporting the Linphone project.
 It was written from scratch and is NOT a derivative work of ITU reference
 source code in any kind.
endef

# Otherwise OpenWrt's CPPFLAGS are ignored
TARGET_CFLAGS += $(TARGET_CPPFLAGS)

CMAKE_OPTIONS += \
	-DCMAKE_VERBOSE_MAKEFILE=TRUE \
	-DBUILD_SHARED_LIBS=YES \
	-DENABLE_UNIT_TESTS=NO

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/bcg729
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/bcg729/*.h \
		$(1)/usr/include/bcg729
	$(INSTALL_DIR) $(1)/usr/lib/{cmake/BCG729,pkgconfig}
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libbcg729.so* $(1)/usr/lib
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/lib$(PKG_NAME).pc \
		$(1)/usr/lib/pkgconfig
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/share/BCG729/cmake/*.cmake \
		$(1)/usr/lib/cmake/BCG729
endef

define Package/bcg729/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libbcg729.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,bcg729))
