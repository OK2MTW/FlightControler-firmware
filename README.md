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

Aktualni verze: **1.3.5** - Nove chovani rezimu (netestovano v letu): Zachrana CH8 ignoruje kniply, vypne motor a drzi model vodorovne s pridi mirne dolu. Vyrovnani a Vyrovnani + smer: priorita pilota, plynuly navrat do vodorovne polohy, vyskovka jen tlumi a hlida mez sklonu. Vyrovnani + smer drzi smer. Na Monitoru blok Stabilizace zive. Nastaveni se po aktualizaci nemaze.
