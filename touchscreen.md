# how to enable touchscreen on your h3droid  
1/ first determine what kind of device you have (usb or i2c/spi)  
2/ if it's usb, check lists below to determine driver  
3/ add following line to /data/rc.local to be executed on every boot: modprobe yourdriver, for example: modprobe usbtouchscreen or modprobe hid-multitouch  
4/ if you device is of resistive type it might require calibration and additional parameters on above command. example for usbtouchscreen module is further down this page  
5/ i2c/spi touch is for more advanced users and you should choose usb one if you can  
6/ if you have any troubles, feel free to join us on irc and we will try helping you  
  
# module name "usbtouchscreen"  
## works with usb device ids:  
0123:0001  
0403:F9E9  
04E7:0020  
0596:0001  
0637:0001  
0664:0306  
0664:0309  
08F2:007F  
08F2:00CE  
08F2:00F4  
0AFA:03E8  
0DFC:0001  
0EEF:0001  
0EEF:0002  
0EEF:0005  
0F92:0001  
10F0:2002  
1234:0001  
1234:0002  
1234:5678  
134C:0001  
134C:0002  
134C:0003  
134C:0004  
1391:1000  
14C8:0003  
16E3:F9E9  
1870:0001  
1AC7:0001  
3823:0001  
3823:0002  
595A:0001  
6615:0001  
7374:0001  
## available parameters:  
swap_xy : If set X and Y axes are swapped. (bool)  
reverse_y : If set Y axe is reversed. (bool)  
reverse_x : If set X axe is reversed. (bool)  
hwcalib_xy : If set hw-calibrated X/Y are used if available (bool)  
debug : set to 1 to enable debug (bool)  
xoffs : x offset, def:0 (x+xoffs) (int)  
yoffs : y offset, def:0 (y+yoffs) (int)  
xscale : x scale %, def:100 (x*scale/100) (int)  
yscale : y scale %, def:100 (y*scale/100) (int)  
egalax_mt_pkt_len : def: 25, might be 23 or 22 too (int)  
  
# module name "hid-multitouch"  
## works with usb device ids:  
0123:0001  
0403:F9E9  
04E7:0020  
0596:0001  
0637:0001  
0664:0306  
0664:0309  
08F2:007F  
08F2:00CE  
08F2:00F4  
0AFA:03E8  
0DFC:0001  
0EEF:0001  
0EEF:0002  
0EEF:0005  
0F92:0001  
10F0:2002  
1234:0001  
1234:0002  
1234:5678  
134C:0001  
134C:0002  
134C:0003  
134C:0004  
1391:1000  
14C8:0003  
16E3:F9E9  
1870:0001  
1AC7:0001  
3823:0001  
3823:0002  
595A:0001  
6615:0001  
7374:0001  
  
# usbtouchscreen.ko module
It drives many popular TS and accepts few calibration parameters. Procedure requires root shell (either ssh/adb/uart) so you will be able to: rmmod usbtouchscreen; modprobe usbtouchscreen params..  
To get a full list of available params do: modinfo usbtouchscreen.ko  

If you need to calibrate it, you can try following procedure:  
1/ install some "screen test" app that allows you to see the touches  
2/ start with reverse_x (or y)  
3/ then adjust xscale param until dot on the screen moves the same speed as your finger (default is 100)  
4/ ..then yscale  
5/ adjust xoffset and yoffset (default is 0)  
6/ add final line to /data/rc.local (modprobe usbtouchscreen xscale=... etc) to enable TS on every boot  
7/ report your failure/success to #h3droid on irc.freenode.com and optionally send us some beer!  
