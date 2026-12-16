# vespa-dash

Phone dashboard for the GTS 300 K-line sniffer (ESP32-S3 + L9637D). It
connects to the board over Bluetooth LE (Web Bluetooth, Chrome on Android)
and shows the live engine data the ESP32 decodes. Speed and the trip
counter come from the phone's GPS.

Open it at **https://ilyeskr.github.io/vespa-dash/**, tap **Connect** and
choose `VESPA-KLINE`. **Demo data** shows the page working without the board.

The firmware lives in a separate repo. This page is a copy of its `docs/`
folder: copy `index.html` here again after changing it there.

Data format: notifications on the Nordic UART TX characteristic
(`6E400003-B5A3-F393-E0A9-E50E24DCCA9E`), text like
`ecu=1;rpm=2280;water_temp=86;fan_relay=12;run_off_switch=run;`.
