include $(TOPDIR)/rules.mk

PKG_NAME:=luci-i18n-argon-config-zh-cn
PKG_VERSION:=3.2.3
PKG_RELEASE:=1

PKG_SOURCE:=luci-i18n-argon-config-zh-cn_v$(PKG_VERSION)_all.ipk
PKG_SOURCE_URL:=https://github.com/jerrykuku/luci-theme-argon/releases/download/v$(PKG_VERSION)
PKG_HASH:=2eb8faf381f605c72757430d6de38e39eeb8e6a1b670c6636053104addccfa07

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
PKGARCH:=all

include $(INCLUDE_DIR)/package.mk

define Package/luci-i18n-argon-config-zh-cn
  SECTION:=luci
  CATEGORY:=LuCI
  SUBMENU:=Translations
  TITLE:=Argon Config zh-cn translation (prebuilt)
  DEPENDS:=+luci-theme-argon
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)/ipk $(PKG_BUILD_DIR)/root
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)/ipk
	tar -xzf $(PKG_BUILD_DIR)/ipk/data.tar.gz -C $(PKG_BUILD_DIR)/root
endef

define Build/Compile
endef

define Package/luci-i18n-argon-config-zh-cn/install
	$(CP) $(PKG_BUILD_DIR)/root/. $(1)/
endef

$(eval $(call BuildPackage,luci-i18n-argon-config-zh-cn))
