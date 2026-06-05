### `lcd_init`

This is the MIYOO/SigmaStar display bring-up helper that initializes the LCD display stack for the `K101_IM2BVL` panel.  
The firmware communicates directly with proprietary SigmaStar kernel modules via `ioctl` wrappers.

### Initialization Sequence

1. Initialize `MI_SYS` (`MI_SYS_Init`) and read the MI system version (`MI_SYS_GetVersion`).
2. Read the current MI system timestamp (`MI_SYS_GetCurPts`), then seed and synchronize the baseline timestamp used by the display pipeline (`MI_SYS_InitPtsBase`, `MI_SYS_SyncPts`).
3. Configure `MI_DISP` device `0` for LCD output using **K101** timing:  
   LCD interface, user-defined sync, `640x480` active area, porch/sync widths, computed frame rate, and background color `0x00800080`.
4. Bind display layer `0` to LCD device `0`, enable that layer, and map/enable input port `0` as a full-screen `640x480` source.
5. Apply panel-specific `K101_IM2BVL` timing and parameter data via `MI_PANEL`.
6. Send the MIPI DSI panel initialization command table;
7. Configure `/dev/fb0` as a `640x480x32` framebuffer.

### Official SigmaStar Documentation

- [MI DISP API](https://wx.comake.online/doc/d8clf27cnes2-SSD20X/customer/development/mi/en/mi_disp.html)
- [MI PANEL API](https://wx.comake.online/doc/d8clf27cnes2-SSD20X/customer/development/mi/en/mi_panel.html)
- [MI SYS API](https://wx.comake.online/doc/d8clf27cnes2-SSD20X/customer/development/mi/en/mi_sys.html)
