################################################################################
# MRS Version: 2.2.0
# Automatically-generated file. Do not edit!
################################################################################
-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include User/subdir.mk
-include Startup/subdir.mk
-include Peripheral/src/subdir.mk
-include Debug/subdir.mk
-include Core/subdir.mk
-include subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(ASM_DEPS)),)
-include $(ASM_DEPS)
endif
ifneq ($(strip $(ASM_UPPER_DEPS)),)
-include $(ASM_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

# Add inputs and outputs from these tool invocations to the build variables 
SECONDARY_FLASH += \
Bouncing-LED_002.hex \

SECONDARY_LIST += \
Bouncing-LED_002.lst \

SECONDARY_SIZE += \
Bouncing-LED_002.siz \


# All Target
all: 
	$(MAKE) --no-print-directory main-build 

main-build: Bouncing-LED_002.elf secondary-outputs

# Tool invocations
Bouncing-LED_002.elf: $(OBJS) $(USER_OBJS)
	@	riscv-wch-elf-gcc -march=rv32ec_zmmul_xw -mabi=ilp32e -msmall-data-limit=0 -msave-restore -fmax-errors=20 -Os -fmessage-length=0 -fsigned-char -ffunction-sections -fdata-sections -fno-common -Wunused -Wuninitialized -g -T "d:/src/ch32v/Bouncing-LED_CH32V002/Ld/Link.ld" -nostartfiles -Xlinker --gc-sections -Xlinker --print-memory-usage -Wl,-Map,"Bouncing-LED_002.map" --specs=nano.specs --specs=nosys.specs -o "Bouncing-LED_002.elf" $(OBJS)  $(LIBS) -lprintf
Bouncing-LED_002.hex: Bouncing-LED_002.elf
	@	riscv-wch-elf-objcopy -O ihex "Bouncing-LED_002.elf" "Bouncing-LED_002.hex"
Bouncing-LED_002.lst: Bouncing-LED_002.elf
	@	riscv-wch-elf-objdump --all-headers --demangle --disassemble -M xw "Bouncing-LED_002.elf" > "Bouncing-LED_002.lst"
Bouncing-LED_002.siz: Bouncing-LED_002.elf
	riscv-wch-elf-size --format=berkeley "Bouncing-LED_002.elf"

# Other Targets
clean:
	-$(RM) $(OBJS) $(EXPANDS) $(CALLGRAPH_DOT) $(SECONDARY_FLASH)$(SECONDARY_LIST)$(SECONDARY_SIZE)$(S_DEPS)$(S_UPPER_DEPS)$(ASM_DEPS)$(ASM_UPPER_DEPS)$(C_DEPS) Bouncing-LED_002.elf

secondary-outputs: $(SECONDARY_FLASH) $(SECONDARY_LIST) $(SECONDARY_SIZE)

.PHONY: all clean dependents

-include ../makefile.targets