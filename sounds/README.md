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
