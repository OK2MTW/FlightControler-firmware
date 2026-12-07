# FlightControler - firmware

Hotove balicky firmware pro stabilizator **FlightControler** (ESP32-C3 + GY-86).

- **Zdrojovy kod:** <https://github.com/OK2MTW/FlightControler>
  (posledni balicek odpovida commitu source v latest.json)
- **Navody:** <https://github.com/OK2MTW/FlightControler/wiki>
- **Licence:** GNU GPL v3 nebo novejsi ([LICENSE](LICENSE)), cizi knihovny
  viz [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
  Bez jakekoli zaruky, provoz na vlastni riziko.

## Nejnovejsi verze

- **[FlightControler-latest.bin](https://raw.githubusercontent.com/OK2MTW/FlightControler-firmware/main/FlightControler-latest.bin)** - vzdy nejnovejsi balicek
- popis verze: [latest.json](latest.json) (verze, velikost, SHA-256, poznamky)
- historie: [Releases](https://github.com/OK2MTW/FlightControler-firmware/releases)

## Jak nahrat

Aplikace FlightControler (web UI modulu, https://192.168.4.1) si nejnovejsi
verzi stahne sama, kdyz je telefon na internetu, a po pripojeni k WiFi modulu
nabidne jeji nahrani. Rucne: stahnout .bin a v aplikaci zalozka
**FC Info** -> Aktualizace firmware ze souboru -> Nahrat.

Balicek je jen aplikace (OTA), ne kompletni obraz pro USB.

Aktualni verze: **1.3.0** - FW 1.3.0: ARM/DISARM motoru prepinacem (vychozi CH5, ELRS AUX1), vlastni neutraly v kalibraci gimbalu a jejich kontrola v selfchecku, stav do telemetrie FM (NO SC/DISARM/ARM ...), minimum gainu 10 %, pri ztrate signalu gainy aspon 30 % a kniply na neutraly. OPRAVA CHYBY z 1.2.0: rizeny sestup nechaval motor az 40 % plynu az 10 s - motor je pri ztrate signalu nyni vzdy hned vypnuty. Po aktualizaci: nastaveni se vrati na vychozi, kalibrace zustane, ale pred ARM je potreba znovu kalibrace gimbalu a selfcheck. Na HW netestovano.
