# Eigene Sounds

1. Dateien in diesen Ordner legen (mp3, ogg oder wav; kurz, ohne Stille am Anfang).
2. In `sounds.json` beim passenden Ereignis eintragen, **von weich nach hart sortiert**, z. B.
   `"goalNet": ["netz_1.mp3", "netz_2.mp3", "netz_3.mp3"]`
3. Seite neu laden. Fehlt eine Datei oder ist die Liste leer, spielt der eingebaute Sound.

| Ereignis | wann | Stärke |
|---|---|---|
| kick | Schuss mit dem Fuß | Schusskraft |
| pass | flacher Pass | – (Varianten) |
| throw | Wurf/Wurfpass | – |
| catch | Ball fangen/aufnehmen | – |
| bounce | Ball springt auf | Aufprall |
| goalNet | Ball schlägt ins Tornetz | Tempo |
| hoopNet | Ball durch den Korb | – |
| alu | Pfosten/Latte | Aufprall |
| rim | Ring | Aufprall |
| board | Brett | Aufprall |
| fence | Zaun | Aufprall |
| save | Keeper wehrt ab | – |

Bei 3 Dateien: Stärke 0–0,25 → Datei 1, 0,25–0,75 → Datei 2, ab 0,75 → Datei 3. Die Lautstärke skaliert zusätzlich leicht mit.
Hinweis: Eigene Sounds laden nur über die Webseite (GitHub Pages / lokaler Server), nicht per Doppelklick auf die Datei.

## Eingebaut (Stand v5.1)
| Ereignis | Datei(en) | Quelle |
|---|---|---|
| goalNet | tornetz.mp3 | Fußballnetz Sound.wav |
| hoopNet | korb_swish.mp3 | Basketball Swish.wav |
| alu | alu.mp3 | aluminium treffer.mp3 |
| fence | zaun.mp3 | zaun soundeffekt.wav |
| rim | ring_2, ring_1, ring_5, ring_4, ring_3 (weich → hart) | Rimshot1–5.wav |

Aufbereitet: Stille am Anfang entfernt, Lautheit angeglichen (ca. −20 LUFS), kurz ausgeblendet, als MP3 128 kbit/s.
Die Rimshots sind nach Härte des Anschlags sortiert (Rimshot3 = härtester). Originale liegen lokal in `sounds/original/` (nicht im Repo).

## Sonderregeln (Stand v6)
- Gesamtlautstärke: `MASTER_TRIM = 0.5` in index.html (−6 dB). Die Einstellung „Lautstärke 100 %“ wird damit multipliziert.
- `fence` (zaun.mp3) klingt nur, wenn der Ball mit dem Fuß gespielt wurde (Direktschuss, Volley, Heber mit dem Fuß, Flachpass, Flanke mit dem Fuß). Sonst kommt der eingebaute Zaun-Sound (`fenceSoft`).
- `goalNetOut`: Ball trifft das Tornetz von außen (oben, hinten, seitlich). Gleiche Datei wie `goalNet`, aber mit 30 % Lautstärke (`SND_ALIAS`).
