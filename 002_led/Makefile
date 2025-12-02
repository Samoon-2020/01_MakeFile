CROSS_COMPILE = arm-none-eabi-
AS		= $(CROSS_COMPILE)as
LD		= $(CROSS_COMPILE)ld
CC		= $(CROSS_COMPILE)gcc
CPP		= $(CC) -E
AR		= $(CROSS_COMPILE)ar
NM		= $(CROSS_COMPILE)nm

STRIP		= $(CROSS_COMPILE)strip
OBJCOPY		= $(CROSS_COMPILE)objcopy
OBJDUMP		= $(CROSS_COMPILE)objdump
SIZE		= $(CROSS_COMPILE)size

export AS LD CC CPP AR NM
export STRIP OBJCOPY OBJDUMP

# 输出目录定义
BUILD_DIR := BUILD
BIN_DIR   := $(BUILD_DIR)

CFLAGS := -Wall -O2 -g
CFLAGS += -mthumb -mcpu=cortex-m4 -mfloat-abi=hard -mfpu=fpv4-sp-d16
CFLAGS += -DSTM32F40_41xxx
CFLAGS += -DUSE_STDPERIPH_DRIVER

#编译依赖头文件路径
CFLAGS += -I $(shell pwd)/CORE\
-I $(shell pwd)/FWLIB/inc\
-I $(shell pwd)/HARDWARE/LED\
-I $(shell pwd)/SYSTEM/delay\
-I $(shell pwd)/SYSTEM/sys\
-I $(shell pwd)/SYSTEM/usart\
-I $(shell pwd)/USER

AFLAGS := -mthumb -mcpu=cortex-m4
ASFLAGS += -mfpu=fpv4-sp-d16 -mfloat-abi=hard


LDSCRIPT := $(shell pwd)/stm32f407.ld
LDFLAGS := -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard
LDFLAGS += -T $(LDSCRIPT)
LDFLAGS += -nostartfiles #不使用标准启动文件，一般使用自己的启动文件(比如STM32 有自己的 startup_stm32f407xx.s)
LDFLAGS += -specs=nano.specs -specs=nosys.specs   #提供精简C库、提供系统调用桩实现
LDFLAGS += -Wl,-Map=$(BIN_DIR)/$(TARGET).map,--cref
LDFLAGS += -Wl,--gc-sections   #移除未使用的代码和数据段
LDFLAGS += -lc -lm -lnosys

export CFLAGS LDFLAGS
export AFLAGS ASFLAGS

TOPDIR := $(shell pwd)
export TOPDIR

# 目标文件定义
TARGET := led


obj-y += CORE/
obj-y += FWLIB/src/
obj-y += HARDWARE/LED/
obj-y += SYSTEM/delay/
obj-y += SYSTEM/sys/
obj-y += SYSTEM/usart/
obj-y += USER/

# 构建目标
.PHONY: all start_recursive_build clean distclean clean-zone mkdir

all: mkdir start_recursive_build $(BIN_DIR)/$(TARGET).elf $(BIN_DIR)/$(TARGET).hex $(BIN_DIR)/$(TARGET).bin
	@echo ""
	@echo "=========================================="
	@echo "  $(TARGET) 构建完成！"
	@echo "=========================================="
	@echo "输出文件："
	@ls -lh $(BIN_DIR)/$(TARGET).*
	@echo ""
	@echo "程序大小："
	@$(SIZE) $(BIN_DIR)/$(TARGET).elf

# 创建输出目录
mkdir:
	@mkdir -p $(BUILD_DIR)
	
# 递归编译
start_recursive_build:
	@echo ">>> 开始递归编译..."
	@make -C ./ -f $(TOPDIR)/Makefile.build

# 生成 ELF 文件
$(BIN_DIR)/$(TARGET).elf: start_recursive_build
	@echo ">>> 链接生成: $@"
	@$(CC) -o $@ built-in.o $(LDFLAGS)

# 生成 HEX 文件
$(BIN_DIR)/$(TARGET).hex: $(BIN_DIR)/$(TARGET).elf
	@echo ">>> 生成 HEX: $@"
	@$(OBJCOPY) -O ihex $< $@

# 生成 BIN 文件
$(BIN_DIR)/$(TARGET).bin: $(BIN_DIR)/$(TARGET).elf
	@echo ">>> 生成 BIN: $@"
	@$(OBJCOPY) -O binary -S $< $@	

# 清理规则
.PHONY: all start_recursive_build clean distclean clean-zone
clean:
	rm -f $(shell find -name "*.o")
	rm -f $(shell find -name "*.d")
	rm -f $(TARGET)
		
distclean: clean-zone
	rm -f $(shell find -name "*.o")
	rm -f $(shell find -name "*.d")
	rm -rf $(BUILD_DIR)
	rm -f $(TARGET)

# 清理zone.Identifier文件
clean-zone:
	find . -name "*:Zone.Identifier" -type f -delete 2>/dev/null || true

	