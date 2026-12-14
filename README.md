# Wortuhr

WEB Installer: <a href="https://eokgnah.github.io/Wortuhr/web-installer/"> https://eokgnah.github.io/Wortuhr/web-installer/ </a>  
Github Repo: <a href="https://github.com/eokgnah/Wortuhr/"> https://github.com/eokgnah/Wortuhr/ </a>  
Zifferblatt- / Faceplate-Generator: <a href="https://eokgnah.github.io/Wortuhr/web-installer/Generator.html"> https://eokgnah.github.io/Wortuhr/web-installer/Generator.html </a>  

* Multi Languages: Deutsch, Bernerdeutsch, Ungarisch, Englisch
* ESP8266 D1 Mini
* WS2812 or SK6812 114x LED(W)-Strip (on Pin D1 / IO5)
* NTP sync.
* automatic Daylight Saving Time
* initial WLAN Manager (Wortuhr-install / 192.168.4.1)
* one Klick Firmware Update
* Webinterface
* mDNS <a href="http://wortuhr.local"> http://wortuhr.local </a>

# Changelog
* v20261214r2 - Farbformular korrigiert, Sprachtexte repariert, Navigation stabilisiert, speicherschonende HTML-Ausgabe.
* v20261211 - WLAN-Reconnect, NTP-Überwachung und dauerhafte Fehlerprotokollierung
* v20261107 - ESP8266 div. bugfixes
* v20260824 - ESP8266 SK6812 nutzt nun alle 4 bytes RGBW um bei Bedarf die Helligkeit noch weiter zu boosten - End of Life
* v20260823 - ESP32 - Zukünftig geht es hier weiter
* v20260823 - ESP8266 wird nicht mehr lange weiterentwickelt - one click wegen Speicherproblemen wieder entfernt - neue Webseite - Portierung auf esp32-S3 begonnen
* v20250412 - Online-Update Check mit 'one Klick Firmware Update'  
* v20250411 - multi led strip, multi language - ! Achtung alle Eintellungen werden beim aufspielen auf Default zurückgesetzt ! Alle Settings innitial neu setzen. 
* v20250410 - in der Weboberfläche kann von RGB auf RGBW Strips gewechselt werden  
* v20250401 - Automatische Sommer/Winterzeitumstellung - ! Achtung alle Eintellungen werden beim aufspielen auf Default zurückgesetzt !  
* v20220111 - hu bugfixes und code aufräumen  
* v20211130 - kompletter REWRITE wegen wfi-loss Problemen  
* V20210411 - alles auf eigene Einstiegsseite umgebaut    
* V20210410 - Speed und Farben können nun direkt per Zahlenwert gesetzt werden  
* V20210222 - Reset-Knopf für Wlan-Logindaten eingebaut, Typos HU gefixt  
* V20201128 - Anpassungen Ungarisches Zifferblatt und Farbauswahlfeld vergrößert  
* V20200801 - mDNS Name kann geändert werden, Helligkeit entfernt (geht über RGB Auswahl), Anzeige aktuelle Firmware auf Debug-Seite.   
* V20200729 - added Firmware Upload Over The Air and http://wortuhr.local DNS   
* V20200722 - same basefile for all - different configs for languages  
* V20200708 - kompletter rewrite der eeprom routinen - div bugfixes  
* V20200707 - Diverse Bugfixes - Farbfeld auf 380px  
* V20200706 - Diverse Bugfixes  

# Pics
<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-Platine.jpeg">  

<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-Bau.jpeg">  

<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-01.JPG">  

<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-02.JPG">  

<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-03.JPG">  

<img width=640 src="https://eokgnah.github.io/Wortuhr/bilder/Wortuhr-04.JPG">  
