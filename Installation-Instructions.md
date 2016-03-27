How To Install LoRa-chat-device

# Installing to Arduino
`    git clone https://github.com/flok99/arduino-kiss.git`
or download the .zip from github and extract<br>
(make sure you have the radiohead packet library installed!)
<br>
Open the project in the Arduino software and upload to your device.

# Installing to computer<br>
Install the ax25 network suport:<br>
    `sudo apt-get install libax25 ax25-apps ax25-tools`
**create script (taken from http://www.qbjnet.com/packet.html and edited):**<br>
    `sudo nano kiss.sh`


    #!/bin/sh
    # start ax25 on com1 using port defined in /etc/ax25/axports
    #/usr/sbin/kissattach -m 512 /dev/ttyS0 ax0 44.94.248.62
    /usr/sbin/kissattach -m 254 /dev/ttyUSB0 ax0 
    sleep 1
    # Set TNC Parameters txd, persist, slottime, txtail
    #/usr/sbin/kissparms -p ax0 -t 300 -r 128 -s 100 -l 30
    #sleep 1
    # route to the 145.05 gateway
    #/sbin/route add -host 44.94.11.8 dev ax0
    # route to the rest of the netrom IP capable nodes
    #/sbin/route add -net 44.94.11.0 netmask 255.255.255.0 gw 44.94.11.8 dev ax0
    # default route (do you REALLY want to do this) :)
    # /sbin/route add default 44.94.11.8
    sleep 1
    # listen for various incoming connects like PMS, node, etc.
    # (MUST first be configured in /etc/ax25/ax25d.conf)
    /usr/sbin/ax25d
    sleep 1
    # listen for stations heard
    /usr/sbin/mheardd
    #end of script


**make kiss.sh executable:**<br>
    `sudo chmod a+x kiss.sh`

**Install Prosody XMPP server**<br>
    `sudo apt-get install prosody`<br>
edit prosody config:<br>
    `sudo nano /etc/prosody/prosody.cfg.lua`<br>
change virtualhost to your local IP address or hostname

**Add Prosody users, 1 for you and 1 for the ax25 bridge:<br>**
    `sudo prosodyctl adduser xmppuser@xmpphost`<br>
    `sudo prosodyctl adduser user@xmpphost`<br>

**Edit /etc/ax25/axports<br>**

`sudo nano /etc/ax25/axports`


    # /etc/ax25/axports
    #
    # The format of this file is:
    #
    # name callsign speed paclen window description
    #
    ax0     ABCDEF          9600    254     1       LoRa
    #replace ABCDEF with your 6 letter callsign


**Edit ax25d.conf<br>**
    `sudo nano /etc/ax25/ax25d.conf`

    [PIZERO-1 VIA ax0]
    NOCALL   * * * * * *  L
    default  * * * * * *  - root  /usr/local/bin/ax25xmpp.py /usr/local/bin/ax25xmpp.py /etc/ax25/ax25xmpp.conf     user@xmpphost %d %S %R
    #replace PIZERO with your 6 letter callsign
    #replace user@xmpphost with the xmpp account you want to chat with 
**install python-xmpp<br>**
    `sudo apt-get install python-xmpp`<br>

**install ax25xmpp:<br>**
    `git clone https://github.com/jgoerzen/ax25xmpp.git`<br>
    `cd ax25xmpp`<br>
    `sudo mv ax25xmpp.py /usr/local/bin/`<br>


**create /etc/ax25/ax25xmpp.conf<br>**
    `sudo nano /etc/ax25/ax25xmpp.conf`<br>
<br>enter the xmpp account you want to use for your ax25xmpp bridge<br>
    JID=xmppuser@xmpphost
    PASSWORD=passwordforxmppaccount
<br>
**Log in to the second XMPP account you created on your device, Im using Xabber for Android.**<br>
<br>

**To start it up type:<br>**
    `cd ~` <br>
    `sudo ./kiss.sh`<br>
check for any errors, you will be told if the configuartion is wrong<br>
**To chat with this computer you would type:<br>**
    `sudo axcall ax0 PIZERO-1`<br>
from another LoRa-chat-device

# Feel free to edit or contact me if you spot any mistakes!<br>
danielwmahony@gmail.com