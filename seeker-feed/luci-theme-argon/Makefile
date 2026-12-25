include $(TOPDIR)/rules.mk

# jerrykuku/luci-theme-argon repo root is the package itself, so it
# cannot be used as a feed (feeds only scan subdirectories) and
# defconfig silently dropped it. Wrap the official prebuilt ipk.
PKG_NAME:=luci-theme-argon
PKG_VERSION:=3.2.3
PKG_RELEASE:=1

PKG_SOURCE:=luci-theme-argon_$(PKG_VERSION)_all.ipk
PKG_SOURCE_URL:=https://github.com/jerrykuku/luci-theme-argon/releases/download/v$(PKG_VERSION)
PKG_HASH:=f5f76cc545e67c3c48b3f9f62b9d2a192688425ef24b956b4337df9937a9936b

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
PKGARCH:=all

include $(INCLUDE_DIR)/package.mk

define Package/luci-theme-argon
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=Themes
  TITLE:=Argon Theme (prebuilt)
  URL:=https://github.com/jerrykuku/luci-theme-argon
  DEPENDS:=+luci-base +uclient-fetch +wget-ssl +ca-bundle +jsonfilter +ucode-mod-math +flock +coreutils +coreutils-timeout
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/ipk $(PKG_BUILD_DIR)/root
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)/ipk
	tar -xzf $(PKG_BUILD_DIR)/ipk/data.tar.gz -C $(PKG_BUILD_DIR)/root
endef

define Build/Compile
endef

define Package/luci-theme-argon/install
	$(CP) $(PKG_BUILD_DIR)/root/. $(1)/
endef

$(eval $(call BuildPackage,luci-theme-argon))
