To create an openWRT image for this device, one thing necessary is to identify the board id and find out the information the Netgear source provides about it.

On the basis of the boot up log on the [OpenWRT DGND3700v2 page](https://wiki.openwrt.org/toh/netgear/dgnd3700v2)s, the board id for the DGND3700v2 is: **96362ADVN2xh**.

In the Netgear kernel sourcecode, that links to:

    static bp_elem_t g_bcm96362advn2xh[] = {
     {bp_cpBoardId,               .u.cp = "96362ADVN2xh"},
      {bp_usGpioOverlay,           .u.ul =(BP_OVERLAY_USB_LED |
                                       BP_OVERLAY_SPI_SSB2_EXT_CS |
                                       BP_OVERLAY_EPHY_LED_0 |
                                       BP_OVERLAY_EPHY_LED_1 |
                                       BP_OVERLAY_EPHY_LED_2 |
                                       BP_OVERLAY_EPHY_LED_3 |
                                       BP_OVERLAY_SERIAL_LEDS |
                                       BP_OVERLAY_USB_DEVICE)},
      {bp_usGpioLedAdsl,           .u.us = BP_SERIAL_GPIO_14_AL},
      {bp_usGpioLedSesWireless,    .u.us = BP_SERIAL_GPIO_15_AL},
      {bp_usGpioLedWanData,        .u.us = BP_GPIO_1_AL},
      {bp_usGpioLedWanError,       .u.us = BP_SERIAL_GPIO_10_AL},
      {bp_usGpioLedBlPowerOn,      .u.us = BP_SERIAL_GPIO_12_AL},
      {bp_usGpioLedBlStop,         .u.us = BP_SERIAL_GPIO_13_AL},
      {bp_usExtIntrResetToDefault, .u.us = BP_EXT_INTR_0},
      {bp_usExtIntrSesBtnWireless, .u.us = BP_EXT_INTR_1},
      {bp_usWirelessFlags,         .u.us = BP_WLAN_EXCLUDE_ONBOARD},
      {bp_ucPhyType0,              .u.uc = BP_ENET_EXTERNAL_SWITCH},
      {bp_ucPhyAddress,            .u.uc = 0x0},
      {bp_usConfigType,            .u.us = BP_ENET_CONFIG_MMAP},
      {bp_ulPortMap,               .u.ul = 0x10},
      {bp_ulPhyId4,                .u.ul = RGMII_DIRECT},
      {bp_ucPhyType1,              .u.uc = BP_ENET_EXTERNAL_SWITCH},
      {bp_ucPhyAddress,            .u.uc = 0x0},
      {bp_usConfigType,            .u.us = BP_ENET_CONFIG_MDIO},
      {bp_ulPortMap,               .u.ul = 0x1f},
      {bp_ulPhyId0,                .u.ul = 0x00},
      {bp_ulPhyId1,                .u.ul = 0x01},
      {bp_ulPhyId2,                .u.ul = 0x02},
      {bp_ulPhyId3,                .u.ul = 0x03},
      {bp_ulPhyId4,                .u.ul = 0x04},
      {bp_ucDspType0,              .u.uc = BP_VOIP_MIPS},
      {bp_ucDspAddress,            .u.uc = 0},
      {bp_usGpioVoip1Led,          .u.us = BP_SERIAL_GPIO_8_AL},
      {bp_usGpioVoip2Led,          .u.us = BP_SERIAL_GPIO_9_AL},
    #ifndef ADSL_ANNEXB
      {bp_ulAfeId0,                .u.ul = BP_AFE_CHIP_INT | BP_AFE_LD_6301 | BP_AFE_FE_ANNEXA | BP_AFE_FE_AVMODE_ADSL | BP_AFE_FE_REV_6301_REV_5_1_2},
    #else
      {bp_ulAfeId0,                .u.ul = BP_AFE_CHIP_INT | BP_AFE_LD_6301 | BP_AFE_FE_ANNEXB | BP_AFE_FE_AVMODE_ADSL | BP_AFE_FE_REV_6301_REV_5_1_2},
    #endif
      {bp_last}
    };

