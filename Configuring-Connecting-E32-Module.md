Connect the E32 Module to your USB serial adapter using these pins
<br>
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

UartRate 19200<br>
Parity 8N1<br>
AirRate 4800<br>
Power 20dBm<br>
FEC Enable<br>
Fixed Mode Disable<br>
WOR timing 250ms<br>
IO mode PushPull (I recall this one being important to get the radios working)<br>
<br>
Then when done click 'SetParam'

click 'ClosePort'

click 'OpenPort'

click 'GetParam'

make sure the settings you selected show up
<br>
<br>


connecting E32 Module to Pi
<br>
<table class="tg">
<thead>
  <tr>
    <th class="tg-0lax"><span style="font-weight:bold">E32</span></th>
    <th class="tg-0lax"><span style="font-weight:bold">Pi</span></th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0lax">GND</td>
    <td class="tg-0lax">GND</td>
  </tr>
  <tr>
    <td class="tg-0lax">VCC</td>
    <td class="tg-0lax">3V</td>
  </tr>
  <tr>
    <td class="tg-0lax">AUX</td>
    <td class="tg-0lax">GND</td>
  </tr>
  <tr>
    <td class="tg-0lax">TXD</td>
    <td class="tg-0lax">RXD</td>
  </tr>
  <tr>
    <td class="tg-0lax">RXD</td>
    <td class="tg-0lax">TXD</td>
  </tr>
  <tr>
    <td class="tg-0lax">M1</td>
    <td class="tg-0lax">GND</td>
  </tr>
  <tr>
    <td class="tg-0lax">M0</td>
    <td class="tg-0lax">Not connected</td>
  </tr>
</tbody>
</table>
