How connect adb from network 
--
easy ( but very insecure do this at home only ! ) :
* setprop service.adb.tcp.port 5555
* stop adbd
* start adbd


now on workstation you can "adb connect 192.168.x.x" the ip of your H3Droid board and you can use adb like connected with usb cable.

