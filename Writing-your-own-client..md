The common way to communicate with the door service is to use the http-API on port 6000.  
There are 3 calls:  
* **http://ip.of.the.rpi:6000/door_state** -> returns whether the door is open or closed
* **http://ip.of.the.rpi:6000/opendoor**   -> opens the servo lock
* **http://ip.of.the.rpi:6000/closedoor**  -> closes the servo lock  
So for example you can use this in python to open the door:  

```python
    import urllib2  
    urllib2.urlopen("http://ip.of.the.rpi:6000/opendoor")  
```