#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=libks
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-23
PKG_SOURCE_VERSION:=98c3e80d43f8d12b341f133afe33893bbd4f4561
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-98c3e80d43f8.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/signalwire/libks/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=349b442484044623b63d90c4f8dfe221a9ea2abc2af1fa43e73003521dd4fb5f
PKG_BUILD_DIR:=$(BUILD_DIR)/libks-98c3e80d43f8d12b341f133afe33893bbd4f4561

PKG_BUILD_PARALLEL:=1
CMAKE_INSTALL:=1

PKG_LICENSE:= \
	BSD-1-Clause \
	BSD-3-Clause \
	ISC \
	MIT \
	PUBLICDOMAIN \
	twofish
PKG_LICENSE_FILES:=copyright

PKG_MAINTAINER:=

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/libks
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Foundational support for SignalWire C products
  URL:=https://github.com/signalwire/libks
  ABI_VERSION:=2
  DEPENDS:=+libopenssl +libstdcpp +libuuid
endef

# Otherwise OpenWrt's CPPFLAGS are ignored
TARGET_CFLAGS += $(TARGET_CPPFLAGS)
TARGET_LDFLAGS += -Wl,--as-needed

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/libks2/libks/cmake
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/libks2/libks/*.h \
		$(1)/usr/include/libks2/libks
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/libks2/libks/cmake/* \
		$(1)/usr/include/libks2/libks/cmake
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libks2.so* $(1)/usr/lib
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libks2.pc \
		$(1)/usr/lib/pkgconfig
endef

define Package/libks/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libks2.so.$(ABI_VERSION)* $(1)/usr/lib
endef

$(eval $(call BuildPackage,libks))
