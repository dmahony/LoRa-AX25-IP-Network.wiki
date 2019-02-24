How To Install LoRa-chat-device

# Installing to Arduino
`    git clone https://github.com/flok99/arduino-kiss.git`
or download the .zip from github and extract<br>
(make sure you have the radiohead packet library installed!)
<br>
Open the project in the Arduino software and upload to your device.

# Installing to computer<br>
Install the ax25 network suport:
sudo apt-get install libax25 ax25-apps ax25-tools create script

+++++++++++++++++++++

Create a kiss.sh script file:
`sudo nano kiss.sh`

`#!/bin/sh`
`# start ax25 on com1 using port defined in /etc/ax25/axports`
`/usr/sbin/kissattach -m 254 /dev/ttyUSB0 ax0 10.0.0.1`
`sleep 1`
`# listen for various incoming connects like PMS, node, etc.`
`# (MUST first be configured in /etc/ax25/ax25d.conf)`
`/usr/sbin/ax25d`
`sleep 1`
`# listen for stations heard`
`/usr/sbin/mheardd`
`#end of script`

make kiss.sh executable:
`sudo chmod a+x kiss.sh`

Edit /etc/ax25/axports:

`sudo nano /etc/ax25/axports`

`# /etc/ax25/axports`
`#`
`# The format of this file is:`
`#`
`# name callsign speed paclen window description`
`#`
`ax0     ABCDEF          9600    254     1       LoRa`
`#replace ABCDEF with your 6 letter callsign`

run the kiss.sh script with sudo

`sudo ./kiss.sh`


Now do the same on your second device but with a different 6 letter callsign and ip address


Now you can ping or communicate over tcp/ip!

`ping 10.0.0.2`

# Feel free to edit or contact me if you spot any mistakes!<br>
danielwmahony@gmail.com