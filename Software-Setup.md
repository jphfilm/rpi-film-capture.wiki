#Raspberry Pi Setup
* Install Raspbian.
  My system is running Raspbian Jessie, but should work on other Raspbian flavors.
* If your system automatically boots into a window manager, [disable it]
* Connect and [enable the camera](https://www.raspberrypi.org/documentation/usage/camera/)
* [Enable ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/)
* Install the [python-picamera](https://picamera.readthedocs.io/en/release-1.10/install2.html) library
* Setup your pi with a fixed IP address or a fixed name
* Make sure you can login to ssh. Now you can disconnect your keyboard and monitor if you wish.
* Download the server software to your pi.
* (After your wiring is in place) run 'sudo python filmcap-test.py' to test your software and wiring setup

##Client Setup
(This has been tested only on Ubuntu)
* Ensure you're running Python 2.7. This code isn't tested on Python 3 as of this writing.
* Install OpenCV 3 and python bindings using [this link](http://www.pyimagesearch.com/2015/06/22/install-opencv-3-0-and-python-2-7-on-ubuntu/)
* Install qt: `apt-get install python-qt4`
* Download the client software from here.
* If necessary, modify the line `server_ip = "raspberrypi.local"` in config.py to point to your pi. 