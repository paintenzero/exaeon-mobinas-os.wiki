## UART

By default UART is connected to USBC port on the board. It is subject to change in future versions. You can connect to CPU UART using pins on the board:
![CPU UART](https://github.com/paintenzero/exaeon-mobinas-os/raw/main/images/mobinas_uart.jpg). Default speed is 1500000.

## USB port

By default UART function is chosen. CPU uart port is 2.

GPIO0_C1 pin is used to switch USBC function from console to USB OTG:
- HIGH - UART
- LOW - USB OTG

USBC signals are multiplexed with DisplayPort using PI3USB31532.

Configuration of the signal muxing is set using GPIO:


There is a PD chip TPS65987D that chooses USBC data and power modes.

## WiFi

WiFi module installed on the board is connected to PCIe 2.0 bus. Wi-Fi chip is NXP PCIE9098.
It is controlled using the following pins:
- GPIO2_C5 (Linux #85) - Power Down pin. Active High.
- GPIO0_B6 (Linux #14) - PERSTn. Active low.
- GPIO4_C4 (Linux #148) - WiFi WDISn. Active low
- GPIO4_D0 (Linux #152) - WiFi WDIS2n. Active low

