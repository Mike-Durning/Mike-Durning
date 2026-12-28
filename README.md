**[Split Keyboard](https://github.com/Mike-Durning/Split-Keyboard-Layers)** · QMK, RP2040\
My Kyria was my first soldering project. I later modified the firmware to give key scanning its own CPU core on each half. Both halves sustained [8,000 scans per second](https://github.com/Mike-Durning/Split-Keyboard-Layers/blob/main/firmware/kyria-i/COMPARISON.md#scan-rates-and-intervals) in a 16-second test.

<p align="center">
  <a href="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/kyria.jpg"><img src="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/kyria-left.jpg" width="24.5%" alt="Left half of my Kyria split keyboard with blank keycaps and a rotary encoder"><img src="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/kyria-right.jpg" width="24.5%" alt="Right half of my Kyria with angled thumb keys and an OLED display"></a>
  <br>
  <a href="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/oled.jpg"><img src="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/oled.jpg" width="16%" alt="OLED display and Elite-Pi controller under the tinted cover"></a>
  <a href="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/controller-pins.jpg"><img src="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/controller-pins.jpg" width="16%" alt="Two rows of solder joints on the controller pins"></a>
  <a href="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/tenting-puck.jpg"><img src="https://raw.githubusercontent.com/Mike-Durning/Split-Keyboard-Layers/main/photos/tenting-puck.jpg" width="16%" alt="Tenting puck mounted on the underside of the keyboard"></a>
  <br>
  <em>OLED display · Controller solder joints · Tenting puck</em>
</p>

**[BSSID Geolocation and Mapping](https://github.com/Mike-Durning/BSSID-Geolocation-and-Mapping)** · Python, Polars\
When I started mapping Wi-Fi access points, my searches kept returning the same ones. I changed the mapper to trace the edge of the area it had already covered and use that boundary to choose where to search next.

<table>
  <tr>
    <td align="center" width="48%">
      <a href="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/200_BSSIDs.png"><img src="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/200_BSSIDs.png" width="50%" alt="200 BSSIDs. The first points cluster along a few streets in South Lowell."></a>
      <br>
      <strong>200 BSSIDs</strong>
    </td>
    <td align="center" width="52%">
      <a href="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/66000.png"><img src="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/66000.png" width="50%" alt="66,000 BSSIDs. The mapped points trace streets on both sides of the Merrimack River."></a>
      <br>
      <strong>66,000 BSSIDs</strong>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <a href="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/90000.png"><img src="https://raw.githubusercontent.com/Mike-Durning/BSSID-Geolocation-and-Mapping/main/images/90000.png" width="50%" alt="90,000 BSSIDs. A wider view shows coverage extending beyond central Lowell into nearby towns."></a>
      <br>
      <strong>90,000 BSSIDs</strong> · <em>Wider view with smaller markers</em>
    </td>
  </tr>
</table>

[Watch the map grow from 7,200 to 8,750 BSSIDs on YouTube](https://www.youtube.com/watch?v=GWkomcH9h6g)
