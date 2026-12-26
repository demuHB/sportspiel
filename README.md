# Sportspiel – Stufe A (Angriffs-Trainer)

Hybrid aus Fußball, Handball und Basketball. Zwei Feldspieler gegen den Keeper.
Punkte: Wurf ins Tor 1 · Direktschuss/Volley-Tor 2 · Korb 3.

Spielen: https://demuhb.github.io/sportspiel/ (Chrome oder Edge, DualSense per USB/Bluetooth, einmal eine Taste drücken).

Regeln v2: Vom Fuß zählt nur der Direktschuss (erster Kontakt nach Pass) oder Volley. Korbwurf nur aus der Hand.

Neu in v3: Netze wackeln stabil, kaum Text (nur Tor/Korb groß, Keeper-Ball/Torraum dezent), Hilfe standardmäßig aus (Touchpad/H),
□/R2/L1 mit Ball am Fuß = Ball aufnehmen (Bück-Animation), dann erneut drücken für Wurf/Korbwurf.
Keeper verkürzt Winkel im Torraum und blockt Korbwürfe aus kurzer Distanz; Volley schwerer zu halten als Direktschuss.
Bewegliches Tor in der Zaunlücke vor dem Korb. Torraum betretbar, aber Betreten = Fehler. Kein Pass zu sich selbst.

Neu in v4: Tornetz beult bei Treffern sichtbar aus und schwingt nach (Zaun bleibt starr), weichere Netz- und realistischere Alu-Sounds.
Keeper fängt Bälle, die direkt auf ihn kommen, und hält sie fest (dann ist der Angriff vorbei); abgewehrte Bälle bleiben im Spiel.
Keeper kommt bei Ball in der Hand weiter heraus, blockt Korbwürfe aus kurzer Distanz, Hände/Füße gehen zum Ball, steht nach dem Hechtsprung wieder auf.
Spieler kann ins Aus laufen (= Aus). Pässe laden langsamer (1,4 s), Richtung kommt vom Stick (Einrasten nur < 12°), zu lange Pässe/Flanken gehen ins Aus.
X während Schuss/Wurf/Korbwurf aufladen = abbrechen. L2 halten + □ = Heber (grüner Bereich der Leiste = gutes Timing).
Würfe und Schüsse streuen weniger. Rechter Stick (bzw. Numpad 8/4/5/6) lenkt den Mitspieler. Angreifer lockerer animiert.

Neu in v5:
- Keeper: darf nur im kleinen hellblauen Halbkreis (1,7 m) heraus, blockt keine Korbwürfe mehr, steht nach dem Hechtsprung schneller auf.
  Mitte hält er fast immer, Ecken (vor allem von nah mit der Hand) kaum. Bug behoben: Heber ins Tor wurde als „Keeper-Ball“ gewertet.
- Tor: keine hinteren Stangen mehr; nur die Pfosten vorn stehen, die hinteren Ecken sind mit Seilen am Zaun abgespannt.
  Netz ist jetzt ein echter Stoff (Gitter-Simulation) und beult an der Trefferstelle bis ~65 cm aus und schwingt nach.
- Steuerung: X = Pass auf den Mann (Stick ungefähr Richtung Mitspieler), △ = Pass in den Lauf, ○ = hoher Ball / Flanke (Tastatur: O oder Backspace).
  Ohne Stick geht jeder Pass in die Blickrichtung. Nach dem Pass bleibt der Passgeber kurz stehen (Passbewegung).
- Schuss zielen: □ halten bei ankommendem Ball = Spieler bleibt stehen, linker Stick zielt nur noch (alle Schüsse/Würfe außer Heber).
- Regel (Option, Standard an): in der gegnerischen Hälfte max. 2 Pässe, die 3. Aktion muss ein Abschluss sein.
- Ausdauer je Angriff: Sprint kostet, Erholung beim Laufen/Stehen; leer = kein Sprint, Abschlüsse bis gut doppelt so ungenau.
  Beim Sprint legt der Spieler sich den Ball weiter vor (~1 m).
- Eigene Sounds: Ordner `sounds/` + `sounds.json` (mehrere Stufen je Ereignis, von weich nach hart). Siehe `sounds/README.md`.
