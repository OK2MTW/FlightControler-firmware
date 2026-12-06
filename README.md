# FlightControler - firmware

Hotove balicky firmware pro stabilizator **FlightControler** (ESP32-C3 + GY-86).
Zdrojovy kod je zatim v neverejnem repozitari.

## Nejnovejsi verze

- **[FlightControler-latest.bin](https://raw.githubusercontent.com/OK2MTW/FlightControler-firmware/main/FlightControler-latest.bin)** - vzdy nejnovejsi balicek
- popis verze: [latest.json](latest.json) (verze, velikost, SHA-256, poznamky)
- historie: [Releases](https://github.com/OK2MTW/FlightControler-firmware/releases)

## Jak nahrat

Aplikace FlightControler (web UI modulu, https://192.168.4.1) si nejnovejsi
verzi stahne sama, kdyz je telefon na internetu, a po pripojeni k WiFi modulu
nabidne jeji nahrani. Rucne: stahnout .bin a v aplikaci zalozka
**FW update** -> vybrat soubor -> Nahrat.

Balicek je jen aplikace (OTA), ne kompletni obraz pro USB.

Aktualni verze: **1.1.0** - Gainy stabilizace v procentech 0-100 % (100 % = nejtvrdší jako CH8, výchozí 40 %), pod slidery fyzikální význam. Nový parametr Max. korekce. Po aktualizaci se nastavení (kromě kalibrací) vrátí na výchozí hodnoty.
