At first, make shure, a gpio is connected to ground, when your door is closed.  
Then open **/etc/doorcontrollerservice/default.conf** and change _door_sensor_gpio_ to your gpio.  
After that, set _use_door_sensor_ to _True_.  
Now you can access the state of your door at http://ip.of.the.rpi:6000/doorstate  
and all scripts you place in **/var/doorcontrollerservice/onOpened** or **/var/doorcontrollerservice/onClosed** will be executed when the door gets opened or closed.