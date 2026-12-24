# OpenWrt 22.03.3 package Makefile for PulseAudio 17.0 (BT-only, native HFP, no oFono/Avahi/ALSA)
include $(TOPDIR)/rules.mk

PKG_NAME:=pulseaudio
PKG_VERSION:=17.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.xz
PKG_SOURCE_URL:=https://freedesktop.org/software/pulseaudio/releases
PKG_HASH:=053794d6671a3e397d849e478a80b82a63712798c00265737959c0b2e641d58c

PKG_MAINTAINER:=Aji Setiawan <ajisetiawan716@users.noreply.github.com>
PKG_LICENSE:=LGPL-2.1-or-later
PKG_LICENSE_FILES:=LICENSE

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/meson.mk

define Package/pulseaudio/Default
  SECTION:=sound
  CATEGORY:=Sound
  URL:=https://www.freedesktop.org/wiki/Software/PulseAudio/
endef

define Package/pulseaudio-daemon
  $(call Package/pulseaudio/Default)
  TITLE:=PulseAudio 17.0 sound server (BT-only, native HFP)
  DEPENDS:=+libsndfile +libltdl +libpthread +librt +libcap +dbus +sbc +bluez-libs
  PROVIDES:=pulseaudio
  CONFLICTS:=pulseaudio-daemon-avahi
  USERID:=pulse=51:pulse=51
endef

define Package/pulseaudio-daemon/description
  Minimal PulseAudio 17.0 daemon built for OpenWrt 22.03.3 (aarch64_cortex-a53/musl)
  with native BlueZ 5 HFP/HSP support and HFP AT battery telemetry without oFono.
  Built without ALSA, Avahi, X11, or systemd to preserve host isolation.
endef

define Package/pulseaudio-tools
  $(call Package/pulseaudio/Default)
  TITLE:=PulseAudio 17.0 CLI tools (pactl, paplay, parec)
  DEPENDS:=+libsndfile +pulseaudio
endef

define Package/pulseaudio-profiles
  $(call Package/pulseaudio/Default)
  TITLE:=PulseAudio 17.0 mixer profiles
  DEPENDS:=+pulseaudio
endef

# Keep Meson configuration minimal: BT-only with native HFP headset backend
MESON_ARGS += \
	-Ddaemon=true \
	-Dclient=true \
	-Dbluez5=enabled \
	-Dbluez5-native-headset=true \
	-Dbluez5-ofono-headset=false \
	-Ddbus=enabled \
	-Dcap=enabled \
	-Dsndfile=enabled \
	-Ddatabase=simple \
	-Dlegacy-database-entry-format=false \
	-Dalsa=disabled \
	-Davahi=disabled \
	-Doss-output=disabled \
	-Djack=disabled \
	-Dgst=disabled \
	-Dsoxr=disabled \
	-Dlibsamplerate=disabled \
	-Dx11=disabled \
	-Dgtk=disabled \
	-Dsystemd=disabled \
	-Delogind=disabled \
	-Dgsettings=disabled \
	-Dlirc=disabled \
	-Dasyncns=disabled \
	-Dtcpwrap=disabled \
	-Dhal-compat=false \
	-Dipv6=false \
	-Dtests=false \
	-Dman=false \
	-Ddoxygen=false \
	-Dnls=false \
	-Dsystem_user=pulse \
	-Dsystem_group=pulse \
	-Daccess_group=pulse-access

define Package/pulseaudio-daemon/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/pulseaudio $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libpulse.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libpulse-simple.so* $(1)/usr/lib/

	$(INSTALL_DIR) $(1)/usr/lib/pulseaudio
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pulseaudio/libpulse*.so* $(1)/usr/lib/pulseaudio/

	$(INSTALL_DIR) $(1)/usr/lib/pulseaudio/modules
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pulseaudio/modules/*.so $(1)/usr/lib/pulseaudio/modules/ 2>/dev/null || true
	if [ -d $(PKG_INSTALL_DIR)/usr/lib/pulse-$(PKG_VERSION)/modules ]; then \
		$(INSTALL_DIR) $(1)/usr/lib/pulse-$(PKG_VERSION)/modules; \
		$(CP) $(PKG_INSTALL_DIR)/usr/lib/pulse-$(PKG_VERSION)/modules/*.so $(1)/usr/lib/pulse-$(PKG_VERSION)/modules/; \
	fi
endef

define Package/pulseaudio-tools/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/pactl $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/pacat $(1)/usr/bin/
	$(LN) pacat $(1)/usr/bin/paplay
	$(LN) pacat $(1)/usr/bin/parec
	$(LN) pacat $(1)/usr/bin/parecord
endef

define Package/pulseaudio-profiles/install
	$(INSTALL_DIR) $(1)/usr/share/pulseaudio
	if [ -d $(PKG_INSTALL_DIR)/usr/share/pulseaudio ]; then \
		$(CP) $(PKG_INSTALL_DIR)/usr/share/pulseaudio/* $(1)/usr/share/pulseaudio/; \
	fi
endef

$(eval $(call BuildPackage,pulseaudio-daemon))
$(eval $(call BuildPackage,pulseaudio-tools))
$(eval $(call BuildPackage,pulseaudio-profiles))
