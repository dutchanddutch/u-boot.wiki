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

    (CONFIG_ prefix omitted.  defines without a CONFIG_ prefix have been
    given _ prefix to distinguish them)
    
    // implicit assumptions:
    NOR_BOOT xor SPL
    
    // ti_am335x_common.h
    AM33XX
    ARCH_CPU_INIT
    SYS_CACHELINE_SIZE = 64
    MAX_RAM_BANK_SIZE = (1024 << 20)
    SYS_TIMERBASE = 0x48040000
    SPL_AM33XX_ENABLE_RTC32K_OSC
    
    // arch/arm/include/asm/arch-am33xx/omap.h
    _NON_SECURE_SRAM_START   = 0x402F0400
    _NON_SECURE_SRAM_END     = 0x40310000
    _SRAM_SCRATCH_SPACE_ADDR = 0x4030B800
    
    // ti_am335x_common.h
    SYS_NS16550
    SYS_NS16550_CLK = 48000000
    SYS_NS16550_SERIAL          if SPL_BUILD
    SYS_NS16550_REG_SIZE=(-4)   if SPL_BUILD
    OMAP_SERIAL                 if !SPL_BUILD
    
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
    
    SYS_BOOTCOUNT_ADDR = 0x44E3E000
    HW_WATCHDOG
    OMAP_WATCHDOG
    SPL_WATCHDOG_SUPPORT
    
    SPL_TEXT_BASE = 0x402F0400
    SPL_MAX_SIZE = (0x4030B800-SPL_TEXT_BASE)
    SYS_SPL_ARGS_ADDR = (SYS_SDRAM_BASE + (128 << 20))
    
    SKIP_LOWLEVEL_INIT      if !SPL_BUILD && !NOR_BOOT
    BOARD_EARLY_INIT_F      if !SKIP_LOWLEVEL_INIT && !SPL
    
    SPL_NAND_AM33XX_BCH     if NAND
    
    // include/configs/ti_armv7_omap.h
    OMAP
    OMAP_COMMON
    
    SYS_OMAP24_I2C_SPEED = 100000
    SYS_OMAP24_I2C_SLAVE = 1
    SYS_I2C_OMAP24XX
    
    OMAP_HSMMC
    
    OMAP3_SPI
    
    OMAP_GPIO
    
    NAND_OMAP_GPMC              if NAND
    SYS_NAND_BASE ?= 0x8000000  if NAND
    SYS_MAX_NAND_DEVICE = 1     if NAND
    CMD_NAND                    if NAND
    
    // include/configs/ti_armv7_common.h
    SYS_GENERIC_BOARD
    SYS_NO_FLASH        if !NOR
    OF_LIBFDT
    CMDLINE_TAG
    SETUP_MEMORY_TAGS
    INITRD_TAG
    
    SYS_LOAD_ADDR = 0x82000000
    
    BOOTDELAY=1
    
    NR_DRAM_BANKS ?= 1
    SYS_SDRAM_BASE = 0x80000000
    
    SYS_INIT_SP_ADDR ?= (_NON_SECURE_SRAM_END - _GENERATED_GBL_DATA_SIZE)
    
    SYS_PTV
    
    I2C
    CMD_I2C
    SYS_I2C
    
    MMC
    GENERIC_MMC
    CMD_MMC
    
    SPI
    CMD_SPI
    
    CMD_GPIO
    
    SYS_MALLOC_LEN = (16 << 20)
    SYS_MALLOC_LEN += SYS_DFU_DATA_BUF_SIZE     if DFU_MMC
    
    SYS_HUSH_PARSER
    SYS_CONSOLE_INFO_QUIET
    BAUDRATE = 115200
    
    ENV_VARS_UBOOT_CONFIG
    ENV_OVERWRITE
    
    SYS_LONGHELP
    AUTO_COMPLETE
    CMDLINE_EDITING
    VERSION_VARIABLE
    
    SYS_MAXARGS = 64
    
    SYS_CBSIZE = 512
    SYS_PBSIZE = SYS_CBSIZE + sizeof(SYS_PROMPT) + 16
    SYS_BARGSIZE = SYS_CBSIZE
    
    CMD_MTDPARTS    if SPI_BOOT || NOR || NAND || NAND_DAVINCI
    MTD_DEVICE      if CMD_MTDPARTS
    
    CMD_ASKENV
    CMD_BOOTZ
    SUPPORT_RAW_INITRD
    
    if MMC || USB_STORAGE:
        DOS_PARTITION
        CMD_FAT
        FAT_WRITE
        CMD_EXT2
        CMD_EXT4
        CMD_FS_GENERIC
        PARTITION_UUIDS     if !(SPL_BUILD && SPL_USBETH_SUPPORT)
        CMD_PART
    
    if !NOR_BOOT && !(AM43XX && QSPI_BOOT):
    
        SYS_THUMB_BUILD
    
        SPL_FRAMEWORK
        SPL_I2C_SUPPORT
        SPL_LIBCOMMON_SUPPORT
        SPL_LIBGENERIC_SUPPORT
        SPL_SERIAL_SUPPORT
        SPL_POWER_SUPPORT
        SPL_GPIO_SUPPORT
        SPL_BOARD_INIT
    
        SPL_OS_BOOT     if !SPI_BOOT
    
        SYS_TEXT_BASE       ?= 0x80800000
    
        if !SPL_BSS_START_ADDR:
            SPL_BSS_START_ADDR  = 0x80a00000
            SPL_BSS_MAX_SIZE    =    0x80000
    
        if !SYS_SPL_MALLOC_START:
            SYS_SPL_MALLOC_START    = SPL_BSS_START_ADDR + SPL_BSS_MAX_SIZE
            SYS_SPL_MALLOC_SIZE     = SYS_MALLOC_LEN
    
        SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR    = (0x60000 / 512)
        SYS_U_BOOT_MAX_SIZE_SECTORS         = (0x40000 / 512)
    
        SYS_MMCSD_FS_BOOT_PARTITION     = 1
        SPL_FS_LOAD_PAYLOAD_NAME        = "u-boot.img"
    
        if SPL_OS_BOOT:
            SPL_FS_LOAD_KERNEL_NAME     = "uImage"
            SPL_FS_LOAD_ARGS_NAME       = "args"
    
            SYS_MMCSD_RAW_MODE_KERNEL_SECTOR    = (0x120000 / 512)
            SYS_MMCSD_RAW_MODE_ARGS_SECTOR      = ( 0x10000 / 512)
            SYS_MMCSD_RAW_MODE_ARGS_SECTORS     = ( 0x10000 / 512)
    
            CMD_SPL
    
        if MMC:
            SPL_LIBDISK_SUPPORT
            SPL_MMC_SUPPORT     if !(SPL_BUILD && SPL_USBETH_SUPPORT)
            SPL_FAT_SUPPORT
            SPL_EXT_SUPPORT
    
        if NAND:
            SPL_NAND_SUPPORT        if !(SPL_BUILD && SPL_USBETH_SUPPORT)
            SPL_NAND_BASE
            SPL_NAND_DRIVERS
            SPL_NAND_ECC
            SPL_MTD_SUPPORT
            SYS_NAND_U_BOOT_START   = SYS_TEXT_BASE
    
    // include/configs/am335x_evm.h
    
    FIT         if !SPL_BUILD
    TIMESTAMP   if !SPL_BUILD
    LZO         if !SPL_BUILD
    
    SYS_BOOTM_LEN   = (16 << 20)
    MACH_TYPE   = 3589
    
    V_OSCK = 24000000
    V_SCLK = V_OSCK
    
    SYS_LDSCRIPT = "board/ti/am335x/u-boot.lds"
    
    ENV_SIZE    = (128 << 10)
    
    CMD_GPT
    EFI_PARTITION       if !(SPL_BUILD && SPL_USBETH_SUPPORT)
    
    ENV_VARS_UBOOT_RUNTIME_CONFIG
    
    SYS_NS16550_COM1 = 0x44e09000
    SYS_NS16550_COM2 = 0x48022000
    SYS_NS16550_COM3 = 0x48024000
    SYS_NS16550_COM4 = 0x481a6000
    SYS_NS16550_COM5 = 0x481a8000
    SYS_NS16550_COM6 = 0x481aa000
    BAUDRATE         = 115200
    
    CMD_EEPROM
    ENV_EEPROM_IS_ON_I2C
    SYS_I2C_EEPROM_ADDR     = 0x50
    SYS_I2C_EEPROM_ADDR_LEN = 2
    SYS_I2C_MULTI_EEPROMS
    
    POWER_TPS65217
    POWER_TPS65910
    
    if !NOR_BOOT:
        SPL_POWER_SUPPORT
        SPL_YMODEM_SUPPORT      if !(SPL_BUILD && SPL_USBETH_SUPPORT)
    
        BOOTCOUNT_LIMIT
        BOOTCOUNT_AM33XX
        SYS_BOOTCOUNT_BE
    
        SPL_MUSB_NEW_SUPPORT
        SPL_LDSCRIPT = "$(CPUDIR)/am33xx/u-boot-spl.lds"
    
    if NAND:
        ...
    
    if NOR_BOOT:
        SYS_TEXT_BASE   = 0x08000000
    
    USB_MUSB_DSPS
    ARCH_MISC_INIT
    USB_MUSB_GADGET
    USB_MUSB_PIO_ONLY
    USB_MUSB_DISABLE_BULK_COMBINE_SPLIT
    USB_GADGET
    USB_GADGET_DOWNLOAD
    USB_GADGET_DUALSPEED
    USB_GADGET_VBUS_DRAW    = 2
    USB_MUSB_HOST       if !(SPL_BUILD && SPL_USBETH_SUPPORT)
    AM335X_USB0
    AM335X_USB0_MODE MUSB_PERIPHERAL
    AM335X_USB1
    AM335X_USB1_MODE MUSB_HOST
    
    if !SPL_USBETH_SUPPORT:
        USB_FUNCTION_FASTBOOT
        CMD_FASTBOOT
        ANDROID_BOOT_IMAGE
        FASTBOOT_BUF_ADDR   = CONFIG_SYS_LOAD_ADDR
        FASTBOOT_BUF_SIZE   = 0x07000000
    
        STORAGE_EMMC
        FASTBOOT_FLASH_MMC_DEV = 1
    
    if USB_MUSB_HOST:
        CMD_USB
        USB_STORAGE
    
    if USB_MUSB_GADGET:
        USB_ETHER
        USB_ETH_RNDIS
    
    if SPL_BUILD && SPL_USBETH_SUPPORT:
        ENV_IS_NOWHERE
        SPL_NET_SUPPORT
        SPL_ENV_SUPPORT
        SPL_NET_VCI_STRING = "AM335x U-Boot SPL"
    
    if !SPL_BUILD:
        USB_FUNCTION_DFU
        DFU_MMC
        CMD_DFU
    
        if NAND:
            DFU_NAND
    
        DFU_RAM
    
    if SPI_BOOT:
        SPL_SPI_SUPPORT
        SPL_SPI_FLASH_SUPPORT
        SPL_SPI_LOAD
        SYS_SPI_U_BOOT_OFFS = 0x20000
        ENV_IS_IN_SPI_FLASH
        ...
    
    if EMMC_BOOT && !SPI_BOOT:
        ENV_IS_IN_MMC
        SPL_ENV_SUPPORT
        SYS_MMC_ENV_DEV = 1
        SYS_MMC_ENV_PART = 2
        ENV_OFFSET = 0x0
        ...
    
    CMD_SF
    CMD_SPI_FLASH_WINBOND
    SF_DEFAULT_SPEED = 24000000
    
    PHY_GIGE
    PHYLIB
    PHY_SMSC
    
    if NOR:
        SYS_FLASH_USE_BUFFER_WRITE
        SYS_FLASH_PROTECTION
        SYS_FLASH_CFI
        FLASH_CFI_DRIVER
        FLASH_CFI_MTD
        SYS_MAX_FLASH_SECT      = 128
        SYS_MAX_FLASH_BANKS     = 1
        SYS_FLASH_BASE          = (0x08000000)
        SYS_FLASH_CFI_WIDTH     = FLASH_CFI_16BIT
        SYS_FLASH_SIZE          = 0x01000000
        SYS_MONITOR_BASE        = CONFIG_SYS_FLASH_BASE
    
        if NOR_BOOT:
            ENV_IS_IN_FLASH
            ...
