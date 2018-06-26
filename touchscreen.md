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
