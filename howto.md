How connect adb from network 
--
easy ( but very insecure do this at home only ! ) :
* setprop service.adb.tcp.port 5555
* stop adbd
* start adbd


now on workstation you can "adb connect 192.168.x.x" the ip of your H3Droid board and you can use adb like connected with usb cable.


Board lifecycle:
--

* green sleep

sleep: input keyevent --shortpress KEYCODE_POWER


wake: (unsure to check with no_console_suspend=1 ) input keyevent --shortpress KEYCODE_POWER


  
* blue sleep


sleep:  input keyevent --longpress KEYCODE_POWER

wake:  ISR on  gpio_power_key.key_io


* poweroff

sleep: h3fakeoff with parameters.

wake: h3fakeoff specific implementation.