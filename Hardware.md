## UART

By default UART is connected to USBC port on the board. It is subject to change in future versions. You can connect to CPU UART using pins on the board:

![CPU UART](https://github.com/paintenzero/exaeon-mobinas-os/raw/main/images/mobinas_uart.jpg)

Default speed is 1500000.

## LED

GPIO0_B7 - green CPU LED

## USB port

By default UART function is chosen. CPU uart port is 2.

GPIO0_C1 pin is used to switch USBC function from console to USB OTG:
- HIGH - UART
- LOW - USB OTG

### Signals multiplexing

USBC signals are multiplexed with DisplayPort using [PI3USB31532](https://www.diodes.com/assets/Datasheets/PI3USB31532.pdf](https://www.diodes.com/assets/Datasheets/PI3USB31532.pdf).
![USB mux diagram](https://github.com/paintenzero/exaeon-mobinas-os/blob/main/images/usbc_mux_diagram.jpg)

Configuration of the signal muxing is set using GPIO:

![USB MUX configuration](https://github.com/paintenzero/exaeon-mobinas-os/raw/main/images/usbc_mux_conf.jpg)
![USB MUX all configurations](https://github.com/paintenzero/exaeon-mobinas-os/raw/main/images/usbc_mux.jpg)

Also this chip can be configured using I2C-4 bus.

### USBC modes switching
There is a PD chip [TPS65987D](https://www.ti.com/lit/ds/symlink/tps65987d.pdf) that chooses USBC data and power modes. This chip is configured using I2C-1 bus or by flashing SPI EEPROM directly.

This chip can send interrupts using GPIO on different events. [Manual](https://www.ti.com/lit/an/slvae11a/slvae11a.pdf?ts=1724862025412)

There is a good [document](https://ww1.microchip.com/downloads/en/AppNotes/00001974A.pdf) on USBC negotiation protocol.

## WiFi

WiFi module installed on the board is connected to PCIe 2.0 bus. Wi-Fi chip is NXP PCIE9098.
It is controlled using the following pins:
- GPIO2_C5 (Linux #85) - Power Down pin. Active High.
- GPIO0_B6 (Linux #14) - PERSTn. Active low.
- GPIO4_C4 (Linux #148) - WiFi WDISn. Active low
- GPIO4_D0 (Linux #152) - WiFi WDIS2n. Active low

