#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=signalwire-client-c
PKG_VERSION:=20261228
PKG_RELEASE:=1

PKG_SOURCE_DATE:=2026-12-11
PKG_SOURCE_VERSION:=6143976e8c8c78ad716bee777d1c7ed9bb8c1b0c
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-6143976e8c8c.tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/signalwire/signalwire-c/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_HASH:=db4e9beed58004271105a0668c4defac2703c92ba407ccdf3d8657a105e3780e
PKG_BUILD_DIR:=$(BUILD_DIR)/signalwire-c-6143976e8c8c78ad716bee777d1c7ed9bb8c1b0c

PKG_BUILD_PARALLEL:=1
CMAKE_INSTALL:=1

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=copyright

PKG_MAINTAINER:=

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/signalwire-client-c
  SUBMENU:=Telephony
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=SignalWire C client library
  URL:=https://github.com/signalwire/signalwire-c
  ABI_VERSION:=2
  DEPENDS:=+libks +libopenssl
endef

# Otherwise OpenWrt's CPPFLAGS are ignored
TARGET_CFLAGS += $(TARGET_CPPFLAGS)
TARGET_LDFLAGS += -Wl,--as-needed

define Package/signalwire-client-c/install/headers
	$(INSTALL_DIR) $(1)/usr/include/signalwire-client-c2/signalwire-client-c/$(2)
	$(INSTALL_DATA) \
		$(PKG_INSTALL_DIR)/usr/include/signalwire-client-c2/signalwire-client-c/$(2)/*.h \
				$(1)/usr/include/signalwire-client-c2/signalwire-client-c/$(2)
endef

define Build/InstallDev
	$(foreach s,./ JSON blade signalwire transport,$(call Package/signalwire-client-c/install/headers,$(1),$(s));)
	$(INSTALL_DIR) $(1)/usr/lib/pkgconfig \
		$(1)/usr/include/signalwire-client-c2/signalwire-client-c/cmake
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/include/signalwire-client-c2/signalwire-client-c/cmake/* \
		$(1)/usr/include/signalwire-client-c2/signalwire-client-c/cmake
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libsignalwire_client2.so* $(1)/usr/lib
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/signalwire_client2.pc \
		$(1)/usr/lib/pkgconfig
endef

define Package/signalwire-client-c/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libsignalwire_client2.so.$(ABI_VERSION)* \
								$(1)/usr/lib
endef

$(eval $(call BuildPackage,signalwire-client-c))
