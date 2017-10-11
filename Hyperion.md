Hyperion starten
    /storage/.config/autostart.sh
Hyperion starten 2 Strip Wand
    /storage/.config/autostart2.sh
Hyperion starten 3 Pannel
    /storage/.config/autostart3.sh

Infos:
https://hyperion-project.org/threads/libreelec-amlogic-s905-arduino.282/

It helped me (s905, amlogic, libreElec, Kodi 16.1):
1) Installed Hyperion addon in kodi
2) Moved service.hyperion from
/storage/.kodi/addons/
in
/storage
and renamed hyperion
3) Created hyperiond.sh in /storage/hyperion/bin
with content
#!/bin/sh
LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/storage/.kodi/addons/service.hyperion/bin /storage/.kodi/addons/service.hyperion/bin/hyperiond "$@"
4) Created autostart.sh in /storage/.config
with content
/storage/hyperion/bin/hyperiond.sh /storage/.config/hyperion.config.json > /storage/logfiles/hyperion.log 2>&1 &
5) Put hyperion.config.json in /storage/.config
6) Restart 

+++++++++++++++++Funktioniert!!!!!!!!!!!!!!
https://community.openhab.org/t/kodi-hyperion-on-off/26860/10