# Cook Monitor

Open **https://darylwbarry.github.io/cook-monitor/** in Chrome or Edge, click
**Connect thermometer** and pick your INKBIRD INT-14-BW.

The page reads the thermometer over Web Bluetooth, smooths each probe with a
Kalman filter and forecasts when the food reaches its target. Everything runs
in your browser; nothing is sent anywhere. It only authenticates and reads; it
never changes thermometer settings.

`index.html` is a generated build; edit the source project instead. The
INT-14-BW protocol follows the community reverse-engineering in
[zampix1/ha-inkbird-int14](https://github.com/zampix1/ha-inkbird-int14) (MIT).
