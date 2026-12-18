# conky-wifi-monitor

Conky Wi-Fi speed monitor with nearby networks and hotspot status.

## Install
```
mkdir -p ~/.config/conky/scripts
cp conky.conf ~/.config/conky/
cp wifi_scan.sh wlan1_status.sh ~/.config/conky/scripts/
cp conky-wifi.desktop ~/.config/autostart/
```
Needs `conky`, `nmcli`, `iwconfig`.
