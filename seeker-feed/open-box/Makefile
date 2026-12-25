include $(TOPDIR)/rules.mk

# Open-Box is closed-source with no OpenWrt feed; wrap the official
# prebuilt x64 ipk (data.tar.gz) as a firmware package.
PKG_NAME:=open-box
PKG_VERSION:=0.1.526
PKG_RELEASE:=1

PKG_SOURCE:=open-box-v$(PKG_VERSION)-openwrt-x64.ipk
PKG_SOURCE_URL:=https://github.com/liandu2024/Open-Box/releases/download/v$(PKG_VERSION)
PKG_HASH:=1a168e50bb7ba8f734366cc454308b148a75a47e7ad9f1e6fa37fcdae2011cdb

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

include $(INCLUDE_DIR)/package.mk

define Package/open-box
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Open-Box sing-box panel (prebuilt)
  URL:=https://github.com/liandu2024/Open-Box
  DEPENDS:=+kmod-tun +kmod-veth +kmod-nft-queue +kmod-nft-socket +ip-full +ca-bundle
endef

define Package/open-box/description
  Open-Box transparent proxy panel with bundled sing-box core,
  from the official prebuilt OpenWrt x64 package.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/ipk $(PKG_BUILD_DIR)/root
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)/ipk
	tar -xzf $(PKG_BUILD_DIR)/ipk/data.tar.gz -C $(PKG_BUILD_DIR)/root
endef

define Build/Compile
endef

define Package/open-box/install
	$(CP) $(PKG_BUILD_DIR)/root/. $(1)/
endef

$(eval $(call BuildPackage,open-box))
