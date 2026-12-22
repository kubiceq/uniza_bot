# uniza_bot

Bot pre Node-RED, ktorý stráži nové známky na vzdelávacom portáli Žilinskej univerzity a pošle správu na Telegram, keď nejaká pribudne.

> Projekt je z rokov 2021 – 2022. Portál sa odvtedy mohol zmeniť, preto ho ber ako ukážku.

## Ako to funguje

1. Node-RED v pravidelných intervaloch spustí `skript.sh`.
2. Skript sa cez `curl` prihlási do vzdelávania a stiahne HTML stránku s výsledkami.
3. Flow stránku rozoberie a vyberie predmety so známkami.
4. Porovná ich s naposledy uloženými.
5. Pri rozdiele pošle správu do chatu na Telegrame.

Parsovanie by sa dalo obrovsky zjednodušiť, keby som vtedy vedel písať regex.

| Súbor | Čo to je |
|---|---|
| `flows.json` | Celý flow na import do Node-RED |
| `skript.sh` | Prihlásenie a stiahnutie výsledkov |
| `skriptVratChatId.sh` | Vráti ID chatu, do ktorého sa má písať |
| priečinok `Node-RED …toto_asi_netreba` | Uložená stránka editora, na beh netreba |

## Spustenie

1. Do Node-RED doinštaluj uzly pre Telegram a cheerio, potom zvoľ **Import** a vlož `flows.json`.
2. Skripty skopíruj na server a nastav im právo na spustenie (`chmod +x`).
3. Vytvor súbor s údajmi v tvare `MENO:HESLO:CHATID` a v skriptoch uprav cestu k nemu.
4. V uzloch Telegramu nastav token vlastného bota.

Súbor s údajmi nikdy nedávaj do Gitu a na serveri mu nastav `chmod 600`, heslo je v ňom čitateľné. Používaj len vlastný účet.

## Krok za krokom

1. **29. 4. 2021.** Prvý export flowu.
2. **30. 4. 2021.** Skripty na prihlásenie a stiahnutie stránky.
3. **23. 5. 2021.** Verzia „možno funkčné“.
4. **24. 5. 2021.** Rozlíšenie zimného a letného semestra.
5. **22. 4. 2022.** Repozitár zverejnený a doplnené README.
6. **22. 12. 2026.** Toto podrobnejšie README.
