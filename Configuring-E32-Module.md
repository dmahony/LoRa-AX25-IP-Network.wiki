Connect the E32 Module to your USB serial adapter using these pins
<br>
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 20px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 20px;word-break:normal;}
.tg .tg-0pky{border-color:inherit;text-align:left;vertical-align:top}
.tg .tg-0lax{text-align:left;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky"><span style="font-weight:bold">USB</span></th>
    <th class="tg-0pky"><span style="font-weight:bold">E32</span></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">3V</td>
    <td class="tg-0lax">VCC</td>
  </tr>
  <tr>
    <td class="tg-0lax">GND</td>
    <td class="tg-0lax">GND</td>
  </tr>
  <tr>
    <td class="tg-0lax">TX</td>
    <td class="tg-0lax">RX</td>
  </tr>
  <tr>
    <td class="tg-0lax">RX</td>
    <td class="tg-0lax">TX</td>
  </tr>
</tbody>
</table>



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
