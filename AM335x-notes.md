Main source dirs:
- `arch/arm/cpu/armv7/am33xx/`
- `arch/arm/include/asm/arch-am33xx/`

Targets
- `board/vscom/baltos/` (TARGET_AM335X_BALTOS)
  - `configs/am335x_baltos_defconfig` (SPL, NAND, FIT)
- `board/isee/igep0033/` (TARGET_AM335X_IGEP0033)
  - `configs/am335x_igep0033_defconfig` (SPL)
- `board/tcl/sl50/` (TARGET_AM335X_SL50)
  - `configs/am335x_sl50_defconfig` (SPL, CONS_INDEX=1, EMMC_BOOT)
- `board/ti/am335x/` (TARGET_AM335X_EVM)
  - `configs/am335x_boneblack_defconfig` (SPL, EMMC_BOOT, SPI_FLASH, DFU_TFTP)
  - `configs/am335x_boneblack_vboot_defconfig` (SPL, EMMC_BOOT, SPI_FLASH, OF_CONTROL, ENABLE_VBOOT,  FIT, FIT_SIGNATURE, DEFAULT_DEVICE_TREE="am335x-boneblack")
  - `configs/am335x_evm_defconfig` (SPL, NAND, SPI_FLASH)
  - `configs/am335x_evm_nor_defconfig` (SPL, NAND, SPI_FLASH, NOR)
  - `configs/am335x_evm_norboot_defconfig` (NOR, NOR_BOOT, SPI_FLASH)
  - `configs/am335x_evm_spiboot_defconfig` (SPL, SPI_BOOT, SPI_FLASH)
  - `configs/am335x_evm_usbspl_defconfig` (SPL, SPL_USBETH_SUPPORT, NAND, SPI_FLASH)
  - `configs/am335x_gp_evm_defconfig` (SPL, SPL_DISABLE_OF_CONTROL, NAND, SPI_FLASH, OF_CONTROL, RSA, DEFAULT_DEVICE_TREE="am335x-evm")

Config

    // implicit assumptions:
    NOR_BOOT xor SPL
    
    // ti_am335x_common.h
    AM33XX
    ARCH_CPU_INIT
    SYS_CACHELINE_SIZE=64
    MAX_RAM_BANK_SIZE=(1024 << 20)
    SYS_TIMERBASE=0x48040000
    SPL_AM33XX_ENABLE_RTC32K_OSC
    
    // arch/arm/include/asm/arch-am33xx/omap.h
    #define NON_SECURE_SRAM_START   0x402F0400
    #define NON_SECURE_SRAM_END     0x40310000
    #define SRAM_SCRATCH_SPACE_ADDR 0x4030B800
    
    // ti_am335x_common.h
    SYS_NS16550
    SYS_NS16550_CLK=48000000
    SYS_NS16550_SERIAL			if SPL_BUILD
    SYS_NS16550_REG_SIZE=(-4)	if SPL_BUILD
    OMAP_SERIAL					if !SPL_BUILD
    
    CMD_DHCP
    CMD_MII
    BOOTP_DNS
    BOOTP_DNS2
    BOOTP_SEND_HOSTNAME
    BOOTP_GATEWAY
    BOOTP_SUBNETMASK
    NET_RETRY_COUNT=10
    CMD_PING
    DRIVER_TI_CPSW
    MII
    
    SYS_BOOTCOUNT_ADDR=0x44E3E000
    HW_WATCHDOG
    OMAP_WATCHDOG
    SPL_WATCHDOG_SUPPORT
    
    SPL_TEXT_BASE=0x402F0400
    SPL_MAX_SIZE=(0x4030B800-SPL_TEXT_BASE)
    SYS_SPL_ARGS_ADDR=(SYS_SDRAM_BASE + (128 << 20))
    
    SKIP_LOWLEVEL_INIT		if !SPL_BUILD && !NOR_BOOT
    BOARD_EARLY_INIT_F		if !SKIP_LOWLEVEL_INIT && !SPL
    
    SPL_NAND_AM33XX_BCH		if NAND
    
    // include/configs/ti_armv7_omap.h
