How To Install LoRa-chat-device

# Installing to Arduino
`    git clone https://github.com/flok99/arduino-kiss.git`
or download the .zip from github and extract<br>
(make sure you have the radiohead packet library installed!)
<br>
Open the project in the Arduino software and upload to your device.

# Installing to computer<br>
Install the ax25 network suport:<br>
`sudo apt-get install libax25 ax25-apps ax25-tools ax25-node`<br>


Create a kiss.sh script file:
`sudo nano kiss.sh`

`#!/bin/sh`<br>
`# start ax25 on com1 using port defined in /etc/ax25/axports`<br>
`/usr/sbin/kissattach -m 254 /dev/ttyUSB0 ax0 10.0.0.1`<br>
`sleep 1`<br>
`# listen for various incoming connects like PMS, node, etc.`<br>
`# (MUST first be configured in /etc/ax25/ax25d.conf)`<br>
`/usr/sbin/ax25d`<br>
`sleep 1`<br>
`# listen for stations heard`<br>
`/usr/sbin/mheardd`<br>
`#end of script`<br>

make kiss.sh executable:<br>
`sudo chmod a+x kiss.sh`

Edit /etc/ax25/axports:

`sudo nano /etc/ax25/axports`<br>

`# /etc/ax25/axports`<br>
`#`<br>
`# The format of this file is:`<br>
`#`<br>
`# name callsign speed paclen window description`<br>
`#`<br>
`ax0     ABCDEF          9600    254     1       LoRa`<br>
`#replace ABCDEF with your 6 letter callsign`<br>

run the kiss.sh script with sudo

`sudo ./kiss.sh`


Now do the same on your second device but with a different 6 letter callsign and ip address


Now you can ping or communicate over tcp/ip!

`pi@lorachatC:~ $ ping 10.0.0.2`<br>
`PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.`<br>
`64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=585 ms`<br>
`64 bytes from 10.0.0.2: icmp_seq=2 ttl=64 time=585 ms`<br>
`64 bytes from 10.0.0.2: icmp_seq=3 ttl=64 time=585 ms`<br>
`64 bytes from 10.0.0.2: icmp_seq=4 ttl=64 time=585 ms`<br>
`64 bytes from 10.0.0.2: icmp_seq=5 ttl=64 time=585 ms`<br>
`^C`<br>
`--- 10.0.0.2 ping statistics ---`<br>
`6 packets transmitted, 5 received, 16% packet loss, time 5005ms`<br>
`rtt min/avg/max/mdev = 585.622/585.652/585.724/0.839 ms`<br>
<br>

# Feel free to edit or contact me if you spot any mistakes!<br>
danielwmahony@gmail.com