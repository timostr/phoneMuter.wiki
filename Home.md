Everything starts with an idea!
I've bought a new door bell, which works as a DECT-Phone. By pressing the ring button all phones are ringing. Unfortunately they are ringing until someone picks up the call or the ring time is over (30 Seconds). 
Often it is faster to walk to the door and open it, than to search a phone.
Now the door is open, however the ringing does not stop.
SOLUTION: 
1. Implement a Soft Phone (SIP-Client) at a HomeMatic Raspberry (raspberrymatic) microcomputer. 
1. Add a open/close sensor at the door
1. Once the sensor indicates door open, the Raspberry soft phone answer call and hangs up
1. Ringing stops (Problem solved!)

## Hardware Requirements
* Raspberry PI (I've used a Raspberry Pi 3B)
* AVM Fritz!Box with support of SIP-Phones (I'm using 7590)
* Door Sensor (HomeMatic IP)
* Door Bell (I'm using a Doorline Slim Dect https://www.doorline-tuersprechanlagen.de/doorline-slim-dect/)

## Software Requirements
* RaspberryMatic (https://github.com/jens-maus/RaspberryMatic)
* phoneMuter (download from this page)
* Raspbian (https://www.raspberrypi.org/downloads/raspbian/) // Only required, if you want to compile https://github.com/crigler/dtach and https://www.pjsip.org/ on your own.
