#
# SPDX-FileCopyrightText: (c) 2025-2026 Ring Zero Desenvolvimento de Software LTDA
# SPDX-License-Identifier: MIT OR GPL-2.0-only
#

include $(TOPDIR)/rules.mk
include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/netfilter.mk

PKG_NAME:=lunatik
PKG_VERSION:=5.0
PKG_LICENSE:=GPL-2.0

PKG_SOURCE_URL:=https://github.com/luainkernel/lunatik
PKG_SOURCE_PROTO:=git
PKG_SOURCE_DATE:=2026-10-05
PKG_SOURCE_VERSION:=v5.0

PKG_MAINTAINER:=Marcel Moura<marcel.moura@ringzero.com.br>
PKG_BUILD_PARALLEL:=1
PKG_FLAGS:=nonshared
PKG_BUILD_DEPENDS:=lua5.5/host

ifeq ($(ARCH), x86)
	ifdef CONFIG_X86_32
		KLIBC_ARCH := i386
		asflags-y += -D_REGPARM
	else
		KLIBC_ARCH := x86_64
	endif
else ifeq ($(ARCH), aarch64)
	KLIBC_ARCH := arm64
else ifeq ($(ARCH), mipsel)
	KLIBC_ARCH := mips
else
	KLIBC_ARCH := $(ARCH)
endif

KLIBC_USR := klibc/usr

# Single source of truth for which sub-kmod bindings are built and shipped.
# Everything in LUNATIK_SUBS that is not listed here goes to CONFIG_LUNATIK_<X>=n
# and is skipped at compile time, so a `make defconfig` build (no menuconfig)
# produces exactly these .ko/.ipk plus the kmod-lunatik core.
# Order matters, same rule as lunatik's Makefile: config.modules is loaded
# left-to-right and unloaded right-to-left (rmmod), so a module must appear
# AFTER all modules it depends on (e.g. task before thread, data before skb
# before netfilter).
LUNATIK_ENABLED_SUBS := linux notifier socket netlink task thread data set fifo skb \
	netfilter completion crypto byteorder darken bpf fsnotify

# Full set of optional sub-kmods known to the feed. LUNATIK_XDP, LUNATIK_TC and
# LUNATIK_SCX off — eBPF toolchain out of scope. HID off — depends on kmod-hid
# exports unavailable in minimal router kernels. fsnotify needs CONFIG_FSNOTIFY,
# set in OpenWrt's generic kernel config. bpf, probe and syscall resolve a
# symbol with lunatik_lookup at init, which needs CONFIG_KPROBES (and
# CONFIG_KALLSYMS_ALL for a data symbol such as bpf_map_iops); the generic
# config unsets both. kmod-lunatik-bpf sets them in its KCONFIG;
# kmod-lunatik-probe and kmod-lunatik-syscall do not, so they stay off.
LUNATIK_SUBS := bpf byteorder completion cpu crypto darken data fifo fsnotify \
	linux netfilter netlink notifier probe set signal skb socket syscall task \
	thread

EXTRA_KCONFIG := \
	CONFIG_LUNATIK=m CONFIG_LUNATIK_RUNTIME=y CONFIG_LUNATIK_RUN=m \
	CONFIG_LUNATIK_DEVICE=m CONFIG_LUNATIK_RCU=m \
	CONFIG_LUNATIK_XDP=n CONFIG_LUNATIK_TC=n CONFIG_LUNATIK_SCX=n \
	CONFIG_LUNATIK_HID=n \
	$(foreach s,$(LUNATIK_SUBS), \
	  CONFIG_LUNATIK_$(shell echo $(s) | tr a-z A-Z)=$(if $(filter $(s),$(LUNATIK_ENABLED_SUBS)),m,n))

# Module list passed to autogen.lua. autogen's emit.config() writes
# config.modules from it so lunatik's runtime only tries to modprobe
# bindings that were actually built.
LUNATIK_MODULES := DEVICE RCU $(LUNATIK_ENABLED_SUBS)

EXTRA_CFLAGS:= -Wimplicit-fallthrough=0 -Wno-declaration-after-statement \
	-I$(PKG_BUILD_DIR) -I$(PKG_BUILD_DIR)/include -I$(PKG_BUILD_DIR)/lua \
	-I$(PKG_BUILD_DIR)/$(KLIBC_USR)/include/arch/$(KLIBC_ARCH)

KBUILD_AFLAGS:= -I$(PKG_BUILD_DIR)/$(KLIBC_USR)/include/arch/$(KLIBC_ARCH)

LUA_API:= lua/lua.h lua/lauxlib.h lua/lualib.h

# lunatic is luac built from the same lua/ sources and _KERNEL configuration
# as lunatik.ko, so its chunks match the kernel's integer-only number format;
# the distribution luac's are rejected. Same source list as lunatik's Makefile.
# Its -I flags go before TARGET_CPPFLAGS and HOST_CFLAGS: luac.c includes "lua.h"
# by name, and a Lua 5.1 package in staging_dir installs a lua.h under usr/include,
# as its host build does under hostpkg/include.
LUNATIC_CORE:= lapi lcode lctype ldebug ldo ldump lfunc lgc llex lmem lobject \
	lopcodes lparser lstate lstring ltable ltm lundump lvm lzio lauxlib
LUNATIC_SRCS:= luac/luac.c $(addprefix lua/,$(addsuffix .c,$(LUNATIC_CORE)))
LUNATIC_CFLAGS:= -std=gnu99 -D_KERNEL -DLUA_USE_LINUX \
	-I$(PKG_BUILD_DIR) -I$(PKG_BUILD_DIR)/lua

LUNATIK_INSTALL_PATH:= /usr/sbin
LUA_5.5_INSTALL_PATH := /usr/local/lib/lua/5.5
SCRIPTS_INSTALL_PATH:= /lib/modules/lua

include $(INCLUDE_DIR)/package.mk


KERNEL_RELEASE := $(LINUX_VERSION)-$(LINUX_RELEASE)

define Build/Prepare
	$(Build/Prepare/Default)
	cd $(PKG_BUILD_DIR) && CC=$(CC) ./gensymbols.sh $(LUA_API) > lunatik_sym.h
	cd $(PKG_BUILD_DIR) && CC=$(CC) ./gensymbols.sh -p $(LUA_API) > lunatik_prefix.h
	cp $(PKG_BUILD_DIR)/Kbuild $(PKG_BUILD_DIR)/Makefile
	$(if $(call kernel_patchver_lt,5.15),rm $(PKG_BUILD_DIR)/include/stdarg.h)
endef

define Build/Compile
	cd $(PKG_BUILD_DIR) && $(KERNEL_MAKE_FLAGS) CC=$(TARGET_CC) lua5.5 autogen.lua $(LINUX_DIR) $(KERNEL_RELEASE) "$(LUNATIK_MODULES)"
	$(KERNEL_MAKE) M="$(PKG_BUILD_DIR)" \
		EXTRA_CFLAGS="$(EXTRA_CFLAGS)" \
		KBUILD_AFLAGS="$(KBUILD_AFLAGS)" \
		$(EXTRA_KCONFIG) \
		modules
	$(KERNEL_CROSS)strip --strip-debug --strip-unneeded $(PKG_BUILD_DIR)/lib/luadarken.ko
	cd $(PKG_BUILD_DIR) && $(TARGET_CC) $(LUNATIC_CFLAGS) \
		$(TARGET_CFLAGS) $(TARGET_CPPFLAGS) $(TARGET_LDFLAGS) -o bin/lunatic $(LUNATIC_SRCS)
	cd $(PKG_BUILD_DIR) && $(HOSTCC) $(LUNATIC_CFLAGS) \
		$(HOST_CFLAGS) $(HOST_LDFLAGS) -o bin/lunatic.host $(LUNATIC_SRCS)
endef

# lunatic for the build machine, at $(STAGING_DIR)/host/bin, which is on the PATH
# of every package's build: a package that names lunatik in PKG_BUILD_DEPENDS
# compiles its scripts with it into chunks the modules built beside it load.
define Build/InstallDev
	$(INSTALL_DIR) $(2)/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bin/lunatic.host $(2)/bin/lunatic
endef


# Core: kmod-lunatik

define KernelPackage/lunatik
  SUBMENU:=Lunatik
  URL:=https://github.com/luainkernel/lunatik
  TITLE:=Lunatik Lua-in-kernel runtime (core)
  DEPENDS:=+lua5.5
  DEFAULT:=y
  FILES:= \
	$(PKG_BUILD_DIR)/lunatik.ko \
	$(PKG_BUILD_DIR)/lunatik_run.ko \
	$(PKG_BUILD_DIR)/lib/luadevice.ko \
	$(PKG_BUILD_DIR)/lib/luarcu.ko
  AUTOLOAD:=$(call AutoLoad,30,lunatik luarcu luadevice lunatik_run,1)
endef

define KernelPackage/lunatik/description
  Core Lunatik runtime: the Lua interpreter, the `lunatik run` driver,
  the RCU hash table and the character device interface used by the
  `lunatik` userspace CLI, plus `lunatic`, the bytecode compiler behind
  `lunatik compile`. Optional bindings are in separate sub-packages.
endef

define KernelPackage/lunatik/install
	$(INSTALL_DIR) $(1)$(LUNATIK_INSTALL_PATH)
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bin/lunatik $(1)$(LUNATIK_INSTALL_PATH)
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/bin/lunatic $(1)$(LUNATIK_INSTALL_PATH)
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/lunatik
	$(INSTALL_DIR) $(1)$(LUA_5.5_INSTALL_PATH)/lunatik
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/driver.lua $(1)$(SCRIPTS_INSTALL_PATH)/lunatik
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/common/class.lua $(1)$(SCRIPTS_INSTALL_PATH)
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/mailbox.lua $(1)$(SCRIPTS_INSTALL_PATH)
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/lunatik/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/lunatik
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/autogen/lunatik/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/lunatik
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/autogen/lunatik/config.lua $(1)$(LUA_5.5_INSTALL_PATH)/lunatik
endef


# Simple bindings: single .ko, no extra scripts, no external kmod deps

define KernelPackage/lunatik-byteorder
  SUBMENU:=Lunatik
  TITLE:=Lunatik byteorder bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luabyteorder.ko
  AUTOLOAD:=$(call AutoLoad,31,luabyteorder)
endef
define KernelPackage/lunatik-byteorder/description
  Byte-order swapping primitives.
endef
$(eval $(call KernelPackage,lunatik-byteorder))


define KernelPackage/lunatik-completion
  SUBMENU:=Lunatik
  TITLE:=Lunatik completion bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luacompletion.ko
  AUTOLOAD:=$(call AutoLoad,31,luacompletion)
endef
define KernelPackage/lunatik-completion/description
  Kernel completion synchronization primitive.
endef
$(eval $(call KernelPackage,lunatik-completion))


define KernelPackage/lunatik-cpu
  SUBMENU:=Lunatik
  TITLE:=Lunatik CPU bindings
  DEPENDS:=+kmod-lunatik
  FILES:=$(PKG_BUILD_DIR)/lib/luacpu.ko
  AUTOLOAD:=$(call AutoLoad,31,luacpu)
endef
define KernelPackage/lunatik-cpu/description
  Per-CPU statistics and topology exposure.
endef
$(eval $(call KernelPackage,lunatik-cpu))


define KernelPackage/lunatik-data
  SUBMENU:=Lunatik
  TITLE:=Lunatik data bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luadata.ko
  AUTOLOAD:=$(call AutoLoad,31,luadata)
endef
define KernelPackage/lunatik-data/description
  Raw byte-buffer accessor used by skb and other binary protocols.
endef
$(eval $(call KernelPackage,lunatik-data))


define KernelPackage/lunatik-fsnotify
  SUBMENU:=Lunatik
  TITLE:=Lunatik fsnotify bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luafsnotify.ko
  AUTOLOAD:=$(call AutoLoad,31,luafsnotify)
endef
define KernelPackage/lunatik-fsnotify/description
  Filesystem event notification: marks on inodes and the events they
  report — requires CONFIG_FSNOTIFY in the target kernel.
endef
$(eval $(call KernelPackage,lunatik-fsnotify))


define KernelPackage/lunatik-fifo
  SUBMENU:=Lunatik
  TITLE:=Lunatik FIFO bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luafifo.ko
  AUTOLOAD:=$(call AutoLoad,31,luafifo)
endef
define KernelPackage/lunatik-fifo/description
  Lockless kfifo queues usable across runtimes.
endef
$(eval $(call KernelPackage,lunatik-fifo))


define KernelPackage/lunatik-notifier
  SUBMENU:=Lunatik
  TITLE:=Lunatik notifier bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luanotifier.ko
  AUTOLOAD:=$(call AutoLoad,31,luanotifier)
endef
define KernelPackage/lunatik-notifier/description
  Keyboard, netdevice and VT notifier-chain bindings.
endef
$(eval $(call KernelPackage,lunatik-notifier))


define KernelPackage/lunatik-probe
  SUBMENU:=Lunatik
  TITLE:=Lunatik kprobe bindings
  DEPENDS:=+kmod-lunatik
  FILES:=$(PKG_BUILD_DIR)/lib/luaprobe.ko
  AUTOLOAD:=$(call AutoLoad,31,luaprobe)
endef
define KernelPackage/lunatik-probe/description
  Kernel probes (kprobes) — requires CONFIG_KPROBES in the target kernel.
endef
$(eval $(call KernelPackage,lunatik-probe))


define KernelPackage/lunatik-set
  SUBMENU:=Lunatik
  TITLE:=Lunatik set bindings
  DEPENDS:=+kmod-lunatik +kmod-lunatik-data
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luaset.ko
  AUTOLOAD:=$(call AutoLoad,32,luaset)
endef
define KernelPackage/lunatik-set/description
  Compact immutable string set: a build-once sorted blob of keys plus an
  offset array for large lookups such as domain blocklists. Lookups are
  lockless and allocate nothing, so they are safe from softirq (netfilter,
  XDP); with a one-byte separator set:has() also matches any suffix. A set
  can also be built over a data, or read from a set image (set.image).
  Load order 32 so data (31) is in place first.
endef
define KernelPackage/lunatik-set/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/set
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/set/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/set
endef
$(eval $(call KernelPackage,lunatik-set))


define KernelPackage/lunatik-signal
  SUBMENU:=Lunatik
  TITLE:=Lunatik signal bindings
  DEPENDS:=+kmod-lunatik
  FILES:=$(PKG_BUILD_DIR)/lib/luasignal.ko
  AUTOLOAD:=$(call AutoLoad,31,luasignal)
endef
define KernelPackage/lunatik-signal/description
  POSIX signal delivery to userspace tasks.
endef
$(eval $(call KernelPackage,lunatik-signal))


define KernelPackage/lunatik-skb
  SUBMENU:=Lunatik
  TITLE:=Lunatik skb bindings
  DEPENDS:=+kmod-lunatik +kmod-lunatik-data
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luaskb.ko
  AUTOLOAD:=$(call AutoLoad,31,luaskb)
endef
define KernelPackage/lunatik-skb/description
  sk_buff accessor used by netfilter hooks and custom packet filters.
endef
$(eval $(call KernelPackage,lunatik-skb))


define KernelPackage/lunatik-task
  SUBMENU:=Lunatik
  TITLE:=Lunatik task bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luatask.ko
  AUTOLOAD:=$(call AutoLoad,31,luatask)
endef
define KernelPackage/lunatik-task/description
  Kernel task handles, used by the thread bindings.
endef
$(eval $(call KernelPackage,lunatik-task))


define KernelPackage/lunatik-thread
  SUBMENU:=Lunatik
  TITLE:=Lunatik thread bindings
  DEPENDS:=+kmod-lunatik +kmod-lunatik-task
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luathread.ko
  AUTOLOAD:=$(call AutoLoad,32,luathread)
endef
define KernelPackage/lunatik-thread/description
  Kernel threads (spawn/stop) for running Lua runtimes in the background.
  Load order 32 so task (31) is in place first.
endef
$(eval $(call KernelPackage,lunatik-thread))


# Bindings with their own Lua scripts

define KernelPackage/lunatik-linux
  SUBMENU:=Lunatik
  TITLE:=Lunatik linux API bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/lualinux.ko
  AUTOLOAD:=$(call AutoLoad,31,lualinux)
endef
define KernelPackage/lunatik-linux/description
  Generic kernel facilities (random, jiffies, net devices, ...) plus the
  autogenerated `linux.*` constant tables.
endef
define KernelPackage/lunatik-linux/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/linux
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/autogen/linux/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/linux
endef
$(eval $(call KernelPackage,lunatik-linux))


define KernelPackage/lunatik-socket
  SUBMENU:=Lunatik
  TITLE:=Lunatik socket bindings
  DEPENDS:=+kmod-lunatik
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luasocket.ko
  AUTOLOAD:=$(call AutoLoad,31,luasocket)
endef
define KernelPackage/lunatik-socket/description
  Kernel socket API for Lua runtimes, including the `net` helper library.
endef
define KernelPackage/lunatik-socket/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/socket
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/net.lua $(1)$(SCRIPTS_INSTALL_PATH)
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/socket/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/socket
endef
$(eval $(call KernelPackage,lunatik-socket))


define KernelPackage/lunatik-netlink
  SUBMENU:=Lunatik
  TITLE:=Lunatik netlink bindings
  DEPENDS:=+kmod-lunatik +kmod-lunatik-socket +kmod-lunatik-linux
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luanetlink.ko
  AUTOLOAD:=$(call AutoLoad,31,luanetlink)
endef
define KernelPackage/lunatik-netlink/description
  Generic netlink channel for kernel-to-userspace delivery, plus the
  `netlink` client libraries (rtnetlink, generic netlink, nl80211) and
  the `struct` helper they are built on.
endef
define KernelPackage/lunatik-netlink/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/netlink/rt
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/netlink/nl80211
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/struct.lua $(1)$(SCRIPTS_INSTALL_PATH)/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/netlink.lua $(1)$(SCRIPTS_INSTALL_PATH)/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/netlink/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/netlink
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/netlink/rt/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/netlink/rt
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/netlink/nl80211/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/netlink/nl80211
endef
$(eval $(call KernelPackage,lunatik-netlink))


# Only a package's KCONFIG can set KALLSYMS_ALL: OpenWrt's kernel build
# (include/kernel-defaults.mk) unsets it after it copies the CONFIG_KERNEL_*
# options, and merges each KCONFIG last.
define KernelPackage/lunatik-bpf
  SUBMENU:=Lunatik
  TITLE:=Lunatik BPF map bindings
  DEPENDS:=+kmod-lunatik
  KCONFIG:=CONFIG_KPROBES=y \
	CONFIG_KALLSYMS_ALL=y
  FILES:=$(PKG_BUILD_DIR)/lib/luabpf.ko
  AUTOLOAD:=$(call AutoLoad,31,luabpf)
endef
define KernelPackage/lunatik-bpf/description
  Access to pinned eBPF maps. The module loads on a kernel with
  CONFIG_BPF_SYSCALL, which OpenWrt's generic config sets, CONFIG_KPROBES and
  CONFIG_KALLSYMS_ALL, which selecting this package sets.
endef
define KernelPackage/lunatik-bpf/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/bpf
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/bpf/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/bpf
endef
$(eval $(call KernelPackage,lunatik-bpf))


define KernelPackage/lunatik-syscall
  SUBMENU:=Lunatik
  TITLE:=Lunatik syscall bindings
  DEPENDS:=+kmod-lunatik
  FILES:=$(PKG_BUILD_DIR)/lib/luasyscall.ko
  AUTOLOAD:=$(call AutoLoad,31,luasyscall)
endef
define KernelPackage/lunatik-syscall/description
  System-call table lookup helpers (requires CONFIG_KPROBES).
endef
define KernelPackage/lunatik-syscall/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/syscall
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/syscall/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/syscall
endef
$(eval $(call KernelPackage,lunatik-syscall))


# Bindings with external kmod deps

define KernelPackage/lunatik-hid
  SUBMENU:=Lunatik
  TITLE:=Lunatik HID bindings
  DEPENDS:=+kmod-lunatik +kmod-hid
  FILES:=$(PKG_BUILD_DIR)/lib/luahid.ko
  AUTOLOAD:=$(call AutoLoad,31,luahid)
endef
define KernelPackage/lunatik-hid/description
  Human Interface Device driver registration from Lua.
endef
$(eval $(call KernelPackage,lunatik-hid))


define KernelPackage/lunatik-netfilter
  SUBMENU:=Lunatik
  TITLE:=Lunatik netfilter bindings
  DEPENDS:=+kmod-lunatik +kmod-lunatik-skb
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luanetfilter.ko
  AUTOLOAD:=$(call AutoLoad,32,luanetfilter)
endef
define KernelPackage/lunatik-netfilter/description
  Netfilter hook registration. Hooks receive an skb; load order 32 so skb
  (31) is in place first.
endef
$(eval $(call KernelPackage,lunatik-netfilter))


# The sig class links the kernel's signature API (crypto_alloc_sig,
# crypto_sig_*), built under CRYPTO_SIG2. With the crypto manager's tests
# disabled, as OpenWrt's generic config does, only
# ASYMMETRIC_PUBLIC_KEY_SUBTYPE selects it through 6.12; the PKCS#8 parser
# it makes visible is answered n.
define KernelPackage/lunatik-crypto
  SUBMENU:=Lunatik
  TITLE:=Lunatik crypto bindings
  DEPENDS:=+kmod-lunatik +kmod-crypto-aead +kmod-crypto-rng \
	+kmod-crypto-hash +kmod-crypto-hmac
  KCONFIG:=CONFIG_ASYMMETRIC_KEY_TYPE=y \
	CONFIG_ASYMMETRIC_PUBLIC_KEY_SUBTYPE=y \
	CONFIG_PKCS8_PRIVATE_KEY_PARSER=n
  FILES:=$(PKG_BUILD_DIR)/lib/luacrypto.ko
  AUTOLOAD:=$(call AutoLoad,31,luacrypto)
endef
define KernelPackage/lunatik-crypto/description
  Linux kernel Crypto API bindings (hash, HMAC, AEAD, skcipher, RNG).
endef
define KernelPackage/lunatik-crypto/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)/crypto
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/crypto/*.lua $(1)$(SCRIPTS_INSTALL_PATH)/crypto
endef
$(eval $(call KernelPackage,lunatik-crypto))


define KernelPackage/lunatik-darken
  SUBMENU:=Lunatik
  TITLE:=Lunatik darken (encrypted scripts)
  DEPENDS:=+kmod-lunatik +kmod-crypto-gcm
  DEFAULT:=y
  FILES:=$(PKG_BUILD_DIR)/lib/luadarken.ko
  AUTOLOAD:=$(call AutoLoad,31,luadarken)
endef
define KernelPackage/lunatik-darken/description
  AES-256-GCM encrypted Lua script execution. The `lighten` helper
  script lives in /lib/modules/lua for encrypting payloads offline.
endef
define KernelPackage/lunatik-darken/install
	$(INSTALL_DIR) $(1)$(SCRIPTS_INSTALL_PATH)
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/lighten.lua $(1)$(SCRIPTS_INSTALL_PATH)/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/lib/util.lua $(1)$(SCRIPTS_INSTALL_PATH)/
endef
$(eval $(call KernelPackage,lunatik-darken))


$(eval $(call KernelPackage,lunatik))
