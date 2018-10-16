Welcome to the Esp8266-WiFi-Bait wiki!

Installation

How to make a WIFI BAIT with ESP8266?

1. First of all you need one piece of ESP8266 development board with
MicroUSB port, like this one below:

![](http://image.3001.net/images/20170926/15063564774943.jpg!small)

2. Upload the WIFI BAIT firmware to ESP8266
* You need flash_download_tools_v3.6.5 and WIFI BAIT firmware,
which I have attach it here
* Plug in your ESP8266 into your computer with windows system
and go to device manager checking serial ports of ESP8266, like
this:

![](http://image.3001.net/images/20170926/15063566049135.png)

* Extract flash_download_tools_v3.6.5 and open it, and click
ESP8266 DownloadTool

![](http://image.3001.net/images/20170926/15063566169652.png!small)

![](http://image.3001.net/images/20170926/15063567062317.png!small)

All the configuration please refer to the image above:

Download Path configuration: please key in the path of your WIFI bait
firmware on your computer

CrystalFreq: 26M

SPI SPEED: 80MHz

SPI MODE: QIO

FLASH SIZE: 32 Mbit

Tick: “DoNotChgBIN”

COM (depend on your serial port of esp8226)

BAUD: 115200

After configuration, click START button to upload the firmware to your
esp8226, when the upload is done, you will find a WIFI ‘HH’ that is
coming from ESP8226, if this HH wifi do not show up, then please press
reset button and wait a few second, it will be appear, now you can
connect to HH, wifi password is : m1234567

Remark: if the HH wifi does not appear eventually, then please erase it
and upload the firmware again.



3. Upload webpages to esp8266 using Arduino
You need webpages and webpage upload tools, which I have
attached here

* go to File -> Preferences add the URLs in Additional Boards
Manager URLs
http://arduino.esp8266.com/stable/package_esp8266com_index.j
son

* Go to Tools -> Board -> Boards Manager, search "esp8266" and
install esp8266 version 2.0.0 (please pay attention, you have to 
install version 2.0.0)

* Open webpages upload tools then you will find tools folder inside
it, then go to installation directory of Arduino on your computer
and find tools folder, copy all the files in the tools folder under
webpages upload tools folder and paste into the tools folder
under installation directory of Arduino(overwrite).

* Go back to Arduino and create a new project and save it to
desktop or wherever you like, then go to menu bar click tool then
click esp8266 sketch data upload, then pop up a window, select
NO, then you will find an empty data folder under your project
folder you just create. copy all the files in webpages\data you
downloaded and paste into the empty data under your project
folder.

4. Go back to Arduino
Click tools and check the configuration, just follow the configuration
in the picture, except Port (choose port according to your real
situation) and development board (you should choose base on the
type of your development board)
![](http://image.3001.net/images/20170926/15063571576506.png!small)

5. After that, please click upload button, it is starting uploading the
webpages and wait about 1 minute when the led light does not
twinkle, it means the firmware has been uploaded.

6. Connect to HH wifi SSID and input 192.168.1.1/backdoor.html to your
browser address bar, then you will see the backend
![](http://image.3001.net/images/20170926/15063572156097.png!small)

So far the firmware has been upload to esp8266 successfully

How to use?

When you log in esp8226, you need to select one wifi ssid to attack,
and key in the number in the front of the wifi SSID and press ‘yes ’
button, then esp8226 will create a fake AP that has same name with
the WIFI SSID we want to attack, and all the devices connected to the
router will be disconnected, once they connect to the fake AP that
ESP8226 created, log in webpage will pop up and require people to
backend
General
type
webpage Input the number of WIFI
SSID that you want to
hack, the Butten below is
‘yes’
All the wifi detected
input their right wifi password. Once they key in the wifi password,
ESP8226 will check whether the wifi password is right or wrong with
handshake captured from the wifi, if the wifi password is right, then
the attack will be ceased, and you need to reconnect to HH wifi SSID
and log in backend to check WIFI password. 
![](http://image.3001.net/images/20170926/15063573181364.png!small)


Personal opinions: 

The work principle is similar with linset,
wifiphisher and fusion, the different is that it works on ESP8226,
it is more flexible and energy saving. However, the webpages is as
good as wifiphisher, because wifiphisher has several webpages,
you can choose whatever you like, such as Browser Connection
Reset, Firmware Upgrade page, Browser plugin update and so on.
If you guy can improve it by combining these features of
wifiphisher with WIFI BAIT, then WIFI BAIT will be a powerful
WIFI password is here
tools. I am from china, and interested in it, and do not know
anything about programming, all I can do is send to some open
source developer or upload it on github see whether there are
developer who has interest with it. The installation instruction is
translated by myslef, someone wrote on Chinese forum, we do
not know who is the original author. How you guys can improve it,
enjoy it.
Here is attach this youtube link, the youtuber is a Chinese guy
and this video is about how to make a WIFI BAIT with esp8226, if
you got some question with my translated instruction, this video
may help you, even though he speak mandarin:
https://www.youtube.com/watch?v=MgJbXNGmhIE&list=PL5iF3Z
SYBiDdkmMRr5AUnV9i6C9e5lT3m&index=4