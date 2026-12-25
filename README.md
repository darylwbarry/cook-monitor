# Cook Monitor

Open **https://darylwbarry.github.io/cook-monitor/** in Chrome or Edge, click
**Connect thermometer** and pick your INKBIRD INT-14-BW, or **Connect cooker**
for an original Anova Precision Cooker (A2/A3).

The page reads the thermometer over Web Bluetooth, smooths each probe with a
Kalman filter and forecasts when the food reaches its target. Everything runs
in your browser; nothing is sent anywhere. It never changes thermometer
settings. It can set, start and stop the cooker, and asks before heating.

`index.html` is a generated build; edit the source project instead. The
INT-14-BW protocol follows the community reverse-engineering in
[zampix1/ha-inkbird-int14](https://github.com/zampix1/ha-inkbird-int14) (MIT);
the Anova driver follows Anova's published protocol and
[lanrat/pyanova-ble](https://github.com/lanrat/pyanova-ble) (MIT).
