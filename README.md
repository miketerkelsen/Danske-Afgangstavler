# Danske Afgangstavler

Firmware til afgangstavlen: en lille skærm, der viser de næste afgange fra en dansk station med data fra Rejseplanen.
Tavlen kan vise tog, S-tog, Metro, Letbane og Bus.

Dette repo indeholder kun de færdige firmwareudgivelser. Tavlerne henter deres opdateringer herfra. Kildekoden ligger
ikke her.

## Hardware

- ESP32 ("D1 Mini"-board)
- 3,12" OLED-skærm med SSD1322 (256 × 64)
- valgfri berøringssensor til betjening

## Opdatering

Hver udgivelse har filen `firmware.bin` og et tag med versionen, fx `v0.3.0`.

**Automatisk:** under "Drift" på tavlens webside kan tavlen sættes til at søge efter en ny version ved opstart, om
natten eller begge dele. Den installerer kun en version, der er nyere end den, den har.

**Fra websiden:** åbn tavlens adresse i browseren, og gå til "Firmware".
- "Søg efter opdatering" spørger her efter den seneste udgivelse, og "Installér" henter og installerer den.
- Du kan også hente `firmware.bin` under [Releases](../../releases) og vælge "Upload og installér".

Mens tavlen opdaterer, står der "Opdaterer firmware NN %" på skærmen. Bagefter genstarter den. Starter den nye version
ikke ordentligt, går tavlen selv tilbage til den gamle.

Indstillinger, WiFi og Rejseplanen-nøgle bevares ved opdatering.

## Første opstart

Tavlen laver sit eget WiFi-netværk, `Afgangstavle-XXXX`. Forbind telefonen til det, og vælg dit hjemmenetværk, din
egen Rejseplanen-nøgle og din station. Bagefter står tavlens adresse på skærmen.

Tavlen henter højst én gang i minuttet fra Rejseplanen (højst 60 kald i timen).

## Bemærk

- `firmware.bin` er kun til opdatering af en tavle, der allerede kører denne firmware. Den første installation sker
  over USB.
- Udgivelser markeret som kladde eller forhåndsudgave bliver ikke installeret automatisk.
