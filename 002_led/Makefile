# ============================================
# 顶层Makefile - 多芯片支持版本
# ============================================
# 工具链定义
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


# ============================================
# 芯片选择配置
# ============================================

# 1. 设置默认芯片
# 可以通过命令行覆盖：make CHIP=STM32F1
CHIP ?= STM32F4

# 2. 根据芯片选择架构
ifeq ($(CHIP), STM32F1)
    CPU := cortex-m3
    FLOAT_ABI := soft
    FPU :=
    CHIP_DEFINE := STM32F10X_MD
    USE_DRIVER := USE_STDPERIPH_DRIVER
    STARTUP_FILE := startup_stm32f10x_md.s
    LDSCRIPT := $(shell pwd)/stm32f103c8t6.ld
    
else ifeq ($(CHIP), STM32F4)
    CPU := cortex-m4
    FLOAT_ABI := hard
    FPU := fpv4-sp-d16
    CHIP_DEFINE := STM32F40_41xxx
    USE_DRIVER := USE_STDPERIPH_DRIVER
    STARTUP_FILE := startup_stm32f40_41xxx.s
    LDSCRIPT := $(shell pwd)/stm32f407.ld
    
else ifeq ($(CHIP), STM32H7)
    CPU := cortex-m7
    FLOAT_ABI := hard
    FPU := fpv5-d16
    CHIP_DEFINE := STM32H750xx
    USE_DRIVER := USE_HAL_DRIVER
    STARTUP_FILE := startup_stm32h750xx.s
    LDSCRIPT := $(shell pwd)/stm32h750vbt6.ld
    
else
    $(error 不支持的芯片型号: $(CHIP)。请使用: STM32F1, STM32F4, STM32H7)
endif

# 检查链接脚本是否存在
ifeq ($(wildcard $(LDSCRIPT)),)
    $(error 链接脚本文件不存在: $(LDSCRIPT))
endif

# 输出选择的芯片信息
$(info ===========================================)
$(info 芯片型号: $(CHIP))
$(info CPU架构: $(CPU))
$(info 浮点单元: $(FPU))
$(info 链接脚本: $(LDSCRIPT))
$(info 链接脚本存在: $(if $(wildcard $(LDSCRIPT)),是,否))
$(info ===========================================)


# ============================================
# 编译选项配置
# ============================================
# 基础编译选项
CFLAGS := -Wall -O2 -g
CFLAGS += -mcpu=$(CPU) -mthumb
CFLAGS += -mfloat-abi=$(FLOAT_ABI)
ifneq ($(FPU),)
    CFLAGS += -mfpu=$(FPU)
endif

# 芯片相关宏定义
CFLAGS += -D$(CHIP_DEFINE)
CFLAGS += -D$(USE_DRIVER)
CFLAGS += -D$(CHIP)  # 可选：添加芯片名称宏

# 抑制标准库中的已知警告
CFLAGS += -Wno-unknown-pragmas        # 忽略未知的pragma指令
CFLAGS += -Wno-implicit-int           # 忽略隐式int返回类型
CFLAGS += -Wno-return-type            # 忽略控制流到达非void函数结尾
CFLAGS += -Wno-misleading-indentation # 忽略误导性缩进
CFLAGS += -Wno-unused-parameter       # 忽略未使用的参数
CFLAGS += -Wno-strict-prototypes      # 如果使用旧式函数声明

# 编译依赖头文件路径
CFLAGS += -I $(shell pwd)/CORE\
-I $(shell pwd)/FWLIB/inc\
-I $(shell pwd)/HARDWARE/LED\
-I $(shell pwd)/SYSTEM/delay\
-I $(shell pwd)/SYSTEM/sys\
-I $(shell pwd)/SYSTEM/usart\
-I $(shell pwd)/USER

# 汇编器选项
AFLAGS := -mthumb -mcpu=cortex-m4

export CFLAGS AFLAGS CHIP


# ============================================
# 目录和文件配置
# ============================================
TOPDIR := $(shell pwd)
export TOPDIR

# 输出目录定义
BUILD_DIR := BUILD
OBJ_DIR   := $(BUILD_DIR)/OBJ
BIN_DIR   := $(BUILD_DIR)

# 目标文件定义
TARGET := led

# 链接选项 - 需要在BIN_DIR和TARGET定义之后
LDFLAGS := -mcpu=$(CPU) -mthumb
ifneq ($(FPU),)
    LDFLAGS += -mfpu=$(FPU) -mfloat-abi=$(FLOAT_ABI)
endif
LDFLAGS += -T $(LDSCRIPT)
LDFLAGS += -nostartfiles
LDFLAGS += -specs=nano.specs -specs=nosys.specs
LDFLAGS += -Wl,-Map=$(BIN_DIR)/$(TARGET).map,--cref
LDFLAGS += -Wl,--gc-sections
LDFLAGS += -lc -lm -lnosys

export LDFLAGS

# 注意：这里只包含目录，具体文件在各目录的Makefile中指定
obj-y += CORE/
obj-y += FWLIB/src/
obj-y += HARDWARE/LED/
obj-y += SYSTEM/delay/
obj-y += SYSTEM/sys/
obj-y += SYSTEM/usart/
obj-y += USER/


# ============================================
# 构建规则
# ============================================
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
	@echo ">>> 创建输出目录..."
	@mkdir -p $(BUILD_DIR) $(OBJ_DIR) $(BIN_DIR)
	
# 递归编译 - 使用绝对路径
start_recursive_build:
	@echo ">>> 开始递归编译..."
	@make -C ./ -f $(TOPDIR)/Makefile.build \
		OBJ_DIR=$(abspath $(OBJ_DIR)) \
		BUILD_DIR=$(abspath $(BUILD_DIR)) \
		TOPDIR=$(TOPDIR)

# 生成 ELF 文件
$(BIN_DIR)/$(TARGET).elf: start_recursive_build
	@echo ">>> 链接生成: $@"
	@$(CC) -o $@ $(OBJ_DIR)/built-in.o $(LDFLAGS)

# 生成 HEX 文件
$(BIN_DIR)/$(TARGET).hex: $(BIN_DIR)/$(TARGET).elf
	@echo ">>> 生成 HEX: $@"
	@$(OBJCOPY) -O ihex $< $@

# 生成 BIN 文件
$(BIN_DIR)/$(TARGET).bin: $(BIN_DIR)/$(TARGET).elf
	@echo ">>> 生成 BIN: $@"
	@$(OBJCOPY) -O binary -S $< $@	

# 清理规则
clean:
	@echo ">>> 清理所有中间文件..."
	@if [ -d "$(OBJ_DIR)" ]; then \
		rm -rf $(OBJ_DIR); \
		echo "  已删除: $(OBJ_DIR)"; \
	fi
	@if [ -f "$(BIN_DIR)/$(TARGET).map" ]; then \
		rm -f $(BIN_DIR)/$(TARGET).map; \
		echo "  已删除: $(BIN_DIR)/$(TARGET).map"; \
	fi
		
distclean: clean-zone clean
	@echo ">>> 深度清理完成"
	@rm -rf $(BUILD_DIR)

# 清理zone.Identifier文件
clean-zone:
	@find . -name "*:Zone.Identifier" -type f -delete 2>/dev/null || true