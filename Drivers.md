**Wifi dongles (Tested ones, but most dongle will work so don't focus on that)**
* 8188eu  (TL-WN725N)
* 8192cu (TL-WN822N)

Not working: WG111v3


***
**Screens**

nothing perfect under 720p / pc monitor found yet. try to stick to 16/9 native resolutions.


***
**Screens with touch**

nothing perfect under 720p / pc monitor found yet. try to stick to 16/9 native resolutions.

[wip] need subsections.

***
**Framebuffer displays (SPI/i2c)**

SH1106  

[wip] need subsection.



***
**Remote displays (i2c/uart)**


[wip] need subsection.


***
**Gps Modules**


common GPS modules all use UART, so goresc / edit fex menu and locate [uart1] section and make it contains both:
uart_used = 1
uart_type = 2

(type 2 means tx/rx only software control without rts/cts pins )
and let h3resc recompile fex, then reboot to H3Droid. cross pin tx <-> rx and rx <-> tx , gnd <-> gnd, gps should speak on /dev/ttyS1 at 9600 bauds rate.

***
**Remotes**

IR remotes with NEC protocol.

***
**Gamepads**

HID gamepads (usb/wireless with hid dongle).



***
**Sensors**

[wip] need subsections









#