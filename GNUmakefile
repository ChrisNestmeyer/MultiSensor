# Eigene Erweiterungen, CubeMX fasst diese Datei nicht an
include Makefile

######################################
# source
######################################
C_SOURCES += \
Core/Src/ssd1306.c \
Core/Src/ssd1306_fonts.c

#######################################
# LDFLAGS
#######################################
LDFLAGS += -u _printf_float

######################################
# flashing
######################################
OPENOCD_BIN     ?= C:/Users/chris/AppData/Local/stm32cube/bundles/openocd-gdbserver/0.12.1+st.2/bin/openocd.exe
OPENOCD_SCRIPTS ?= C:/Users/chris/AppData/Local/stm32cube/bundles/openocd-script/2.3.0+st.1/mcu

flash: $(BUILD_DIR)/$(TARGET).elf
	"$(OPENOCD_BIN)" -s "$(OPENOCD_SCRIPTS)" -f interface/stlink-dap.cfg -f target/stm32f3x.cfg -c "program $(BUILD_DIR)/$(TARGET).elf verify reset exit"

.PHONY: flash