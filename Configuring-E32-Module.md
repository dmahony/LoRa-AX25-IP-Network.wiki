Connect the E32 Module to your USB serial adapter using these pins

USB        E32
===========    
3v           VCC
Gnd          GND
TX           RX
RX           TX



Download the Ebyte RF Setting Application (Windows)
[http://74.117.156.195/verify.php?arquivo=RFSettingv3-45.zip](http://74.117.156.195/verify.php?arquivo=RFSettingv3-45.zip)



Change the language to English then select the COM port that is connected to your radio

Select 'OpenPort'

Select the following options;

UartRate 19200
Parity 8N1
AirRate 4800
Power 20dBm
FEC Enable
Fixed Mode Disable
WOR timing 250ms
IO mode PushPull (I recall this one being important to get the radios working)

Then when done click 'SetParam'

click 'ClosePort'

click 'OpenPort'

click 'GetParam'

make sure the settings you selected show up



connecting E32 Module to Pi

E32         Pi
==========
GND      GND
VCC        3v
AUX       GND
TXD        RXD
RXD        TXD
M1         GND
M0         Not connected
