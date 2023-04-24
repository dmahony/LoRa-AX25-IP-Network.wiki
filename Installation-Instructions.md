# How To Install LoRa-AX25-IP-Network

There are 2 different ways to use this:<br>

You can connect the E32 module directly to the Computer using a UART port (either GPIO pins or a USB to UART adapter. If you use a USB to UART adapter make sure you can supply enough current to the radio.<br>

Another method is an E32 module connected to the UART pins of an ESP32 or ESP8266.<br>

The ESP32/ESP8266 sends the UART data over wifi or bluetooth and the user connects to it using [Socat.](https://linux.die.net/man/1/socat)<br>



 
## Instructions for E32 Module + ESP32<br>
TBD
 
## Instructions for E32 Module + Raspberry Pi<br>
If you are using the pi serial port make sure to enable it first.

Install the ax25 network suport:<br>
`sudo apt-get install libax25 ax25-apps ax25-tools uronode`<br>
(if your package manager can't find ax25-node try uronode)

Create a kiss.sh script file:<br>
`sudo nano kiss.sh`<br>

`#!/bin/sh`<br>
`# start ax25 on ttyS0 using port defined in /etc/ax25/axports`<br>
`/usr/sbin/kissattach -m 254 /dev/ttyAMA0 ax0 10.10.10.1`<br>
`sleep 1`<br>
`# listen for various incoming connects like PMS, node, etc.`<br>
`# (MUST first be configured in /etc/ax25/ax25d.conf)`<br>
`/usr/sbin/ax25d`<br>
`sleep 1`<br>
`# listen for stations heard`<br>
`/usr/sbin/mheardd`<br>
`#end of script`<br>

make kiss.sh executable:<br>
`sudo chmod a+x kiss.sh`<br>

Edit /etc/ax25/axports:<br>

`sudo nano /etc/ax25/axports`<br>

`# /etc/ax25/axports`<br>
`#`<br>
`# The format of this file is:`<br>
`#`<br>
`# name callsign speed paclen window description`<br>
`ax0 ABCDEF 11200 254 1 LoRa<br>`<br>
`#replace ABCDEF with your 6 letter callsign`<br>

run the kiss.sh script with sudo<br>

`sudo ./kiss.sh`<br>


Now do the same on your second device but with a different 6 letter callsign and ip address<br>


Now you can ping or communicate over tcp/ip!<br>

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

## Instructions for Encrypted Weechat<br>
Open a Weechat Session<br>
`weechat`<br>
Install Crypt plugin<br>
`/script install crypt.py`<br>
Instruct Crypt to load when Weechat starts<br>
`/script autoload crypt.py`<br>
Add encryption to status bar<br>
`/set weechat.bar.status.items "[time],[buffer_count],[buffer_plugin],buffer_number+:+buffer_name+{buffer_nicklist_count}+buffer_filter,encryption,[lag],[hotlist],completion,scroll"`<br>
Quit Weechat<br>
`/quit`<br>
cd to weechat directory in home folder<br>
`cd .weechat`<br>
Generate OpenSSL key (#crypt is the name your encrypted room)<br>
`openssl genrsa -out cryptkey.#crypt 4096`<br><br>
# Feel free to edit or contact me if you spot any mistakes!<br>
danielwmahony@gmail.com<br>