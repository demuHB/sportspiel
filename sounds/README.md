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
| goalNet | Ball schlägt ins Tornetz, weich (Fuß < 22 m/s, Hand < 19 m/s) | Tempo |
| goalNetHard | Ball schlägt ins Tornetz, hart | Tempo |
| hoopNet | Ball durch den Korb | – |
| alu | Pfosten/Latte | Aufprall |
| rim | Ring | Aufprall |
| board | Brett | Aufprall |
| fence | Zaun, Ball mit dem Fuß gespielt | Aufprall (24 m/s = 1) |
| fenceThrow | Zaun, Wurf/Wurfpass | Aufprall (16 m/s = 1) |
| save | Keeper wehrt ab | – |
| bande | Ball prallt an die Bande (nur mit Einstellung „Banden“) | Aufprall (16 m/s = 1) |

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

## Stand v9
| Ereignis | Datei(en) (weich → hart) | Quelle |
|---|---|---|
| goalNet | netz_1, netz_2, netz_3, netz_4 | net.wav, net2.wav, net3.wav, net4.wav |
| goalNetHard | tornetz.mp3 | wie bisher |
| fence | zaun_1, zaun_2, zaun_3, zaun.mp3 | ball_hits_fence_#1, #4, #3 + bisheriger Zaun |
| fenceThrow | zaun_1, zaun_2, zaun_3 | ball_hits_fence_#1, #4, #3 |

- netz_1–4: Stille am Anfang entfernt, ca. −25 LUFS (bewusst leiser als tornetz.mp3), Einsatz nach 7–16 ms.
- zaun_1 (−27 LUFS, leise), zaun_2 (−25), zaun_3 (−21, laut) – nach gemessener Lautheit sortiert.
- `ring01–05.wav` sind dieselben Aufnahmen wie die eingebauten ring_1–5.mp3 und werden deshalb nicht zusätzlich genutzt.
- `fenceSoft` gibt es nicht mehr: Auch Würfe an den Zaun nehmen jetzt Dateien (`fenceThrow`).
- Perfekter Korbwurf: Bahn geht mittig durch den Ring, kein Ringkontakt – es klingt nur `hoopNet` (korb_swish.mp3).
- Originale der v9-Dateien liegen lokal in `sounds/original/v9/` (nicht im Repo).
