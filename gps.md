Thank to **dyrman** for initial work, russian version with UART SiL: https://pastebin.com/raw/WbrULAb1  
  
**Note #1: as of 1.3.4 there is support for gps in h3droid. You will have to edit /system/build.prop and modify which device node it should look for.**  
  
**Note #2: you might still need to use windows app to enable GxGGA messages on your device.**  

Type and model of GPS in principle are not important.
Common GPS modules all use UART data transmission

The main thing is that the data in given in the format of GPGGA or GNGGA:
  http://aprs.gids.nl/nmea/

Hardware used in example :
---

on board UART1 

a M8N that works with great accuracy

aliexpress.com/item/OCDAY-1-pc-Ublox-GPS-Module-NEO-M8N-GPS-Flight-Controller-with-On-board-Compass-PX4/32826692581.html

The setup program is free, and works fine on windows with an uart TTL adapter ( which you should always have around ).

---

Run the setup program

Launch it, then menu -> View -> Configuration View

Do not forget to check if the data is changing (at the bottom left click the lock icon) and in the CFG -> Save clutch select.

in the settings you need to change the reception from satellites (GNSS), turn GPS.SBAS.Galileo.GLONASS off the rest.

in messages (MSG), only include F0-00 NMEA GxGGA I2C, the rest is disabled, no other data is needed.

Also configure the update rate of the port (PRT) it is even better to configure the first ... 9600 may be not enough you can change it later to 115200.

In the Update (RATE), update the Measurement Period - 400ms.

The maximum data refresh rate for the M8N is 10Hz.

But for us this speed is not needed.

And some "not sharpened" systems do not have time to process data so quickly.


Configure H3Droid ( adb / uart / root shell ) :
---

type: goresc to reboot and edit fex menu

locate [uart1] section and make sure it contains at least those lines :

```
uart_used = 1

uart_type = 2
```

(type 2 means tx/rx only software control without rts/cts pins )

type : `Ctrl+O Ctrl+X`

Let h3resc recompile fex, then reboot to H3Droid. cross pin tx <-> rx and rx <-> tx , gnd <-> gnd

Now should speak on /dev/ttyS1 at 9600 bauds rate by default.

Test with :

`cat /dev/ttyS1`

---

you will see how the data of this type will go (? = N or P)

```
G?GGA ,,,,,,, 0,0,0,, 0 ,,, 0
G?GGA, 123519.4807.038, N, 01131.000, E, 1.08.0.9.545.4, M, 46.9, M ,, * 47
```

Type: `Ctrl+C` to stop

Then add those lines to /data/rc.local to make it permanent:

```
stty -F /dev/ttyS1 -echo
busybox chmod 755 /dev/ttyS1
```

Then everything is ok. 
---

The data goes, but the system still does not understand them.

For that you can use a mock gps app  such as "GNSS Commander"

---

from the license refuse it for the NTRIP server, agree to include the location.

in the program settings, select GPS Data-> GPS input-> USB

further additional settings

1 -> USB Device -> Silicon labs (I just chose this and that's it)

2 -> Baudrate -> 9600 / 115200 depends on your choice earlier on the gps chipset.

---
Reboot, agree (or not) to make GNSS by default, and basically everything.

Collapse GNSS and launch your navigation application. Ready to go.


