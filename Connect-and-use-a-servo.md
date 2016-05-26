Edit **/etc/doorcontrollerservice/default.conf**:  
Change _service_gpio_ to the gpio your servo is connected to.  
Change _duty_cycle_open_ and _duty_cycle_closed_ to the values of your servo and door.  
Change _open_close_time_ to the time, your servo needs for opening or closing the lock.  
  
Now open or close the door by
http://ip.of.the.rpi:6000/open_door  
http://ip.of.the.rpi:6000/close_door