# SPDX-License-Identifier: GPL-2.0-only
include $(TOPDIR)/rules.mk

PKG_NAME:=flowproxy-rust
PKG_RELEASE:=1
PKG_FILE_DEPENDS:=$(CURDIR)/files
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/flowproxy-rust
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=FlowProxy Rust guard daemon + health probe (prebuilt aarch64 binaries)
  DEPENDS:=@TARGET_zte_zx279133
endef

define Package/flowproxy-rust/description
  PREBUILT BINARIES, not compiled from source in this tree: std-only Rust
  (aarch64 musl static) flowproxy-guard-rs (500 ms in-process SOCKS5 probe
  loop replacing the 5 s shell guard.sh polling; measured detection latency
  ~1 s vs 10-15 s) and flowproxy-health-rs (behaviour-identical rewrite of
  flowproxy-health). The guard service is disabled by default
  (/etc/config/flowproxy-rust enabled=0); verify its CLI on the device
  before enabling. Source lives outside this branch.
endef

define Package/flowproxy-rust/conffiles
/etc/config/flowproxy-rust
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/flowproxy-rust/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/init.d $(1)/etc/config
	$(INSTALL_BIN) ./files/bin/flowproxy-guard-rs $(1)/usr/sbin/
	$(INSTALL_BIN) ./files/bin/flowproxy-health-rs $(1)/usr/sbin/
	$(INSTALL_BIN) ./files/flowproxy-guard-rs.init $(1)/etc/init.d/flowproxy-guard-rs
	$(INSTALL_CONF) ./files/flowproxy-rust.config $(1)/etc/config/flowproxy-rust
endef

$(eval $(call BuildPackage,flowproxy-rust))
