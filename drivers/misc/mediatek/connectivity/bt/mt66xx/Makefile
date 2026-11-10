###############################################################################
# Bluetooth character device driver

###############################################################################
# Necessary Check

ifneq ($(KERNEL_OUT),)
    ccflags-y += -imacros $(KERNEL_OUT)/include/generated/autoconf.h
endif

CONN_COMMON_DIR ?= $(srctree)/drivers/misc/mediatek/connectivity/common

# Force build fail on modpost warning
KBUILD_MODPOST_FAIL_ON_WARNINGS := y
###############################################################################
# To add WMT dependent Macro and header file, will be removed later

ccflags-y += -D MTK_WCN_WMT_STP_EXP_SYMBOL_ABSTRACT
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include/mt-plat
ccflags-y += -I$(srctree)/drivers/misc/mediatek/include/mt-plat/$(MTK_PLATFORM)/include

ifeq ($(CONFIG_MTK_CONN_LTE_IDC_SUPPORT),y)
    ccflags-y += -D WMT_IDC_SUPPORT=1
else
    ccflags-y += -D WMT_IDC_SUPPORT=0
endif

###############################################################################
# To include BT driver dependent header file

ccflags-y += -I$(CONN_COMMON_DIR)/common_main/include
ccflags-y += -I$(CONN_COMMON_DIR)/common_main/linux/include
ifneq ($(CONFIG_MTK_CONNSYS_DEDICATED_LOG_PATH),)
ccflags-y += -I$(CONN_COMMON_DIR)/debug_utility
endif

###############################################################################

BT_MODULE_NAME ?= bt_drv
obj-m += $(BT_MODULE_NAME).o

ccflags-y += -D CREATE_NODE_DYNAMIC=1

$(BT_MODULE_NAME)-objs += stp_chrdev_bt.o
ifneq ($(CONFIG_MTK_CONNSYS_DEDICATED_LOG_PATH),)
$(BT_MODULE_NAME)-objs += fw_log_bt.o
endif
