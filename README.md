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

Neu in v6:
- Tor breiter: 4 m statt 3 m (Höhe bleibt 2 m). Feld größer: 36 × 20 m statt 32 × 18 m; Korb, Zaun und Netz wandern mit.
- Option „Keeper nur auf der Linie“ (Einstellungen): kein Halbkreis, er geht nur seitlich mit.
- Ball in der Hand: nur rechte Hand, Ball sitzt an der Hand und schwingt beim Laufen mit. Beim Korbwurf kommt die linke Hand dazu.
- Handball-Sprungwurf: beim Aufladen mit Stick nach vorn weiterlaufen (max. 3,4 m/s, Schwung vom Anlauf bleibt), beim Loslassen Absprung (42 cm, 0,55 s); der Ball verlässt die Hand 0,14 s nach dem Absprung.
- Sound: insgesamt −6 dB (100 % = halb so laut wie vorher). Zaun-Datei nur bei Schüssen mit dem Fuß, sonst der eingebaute Zaun-Sound. Tornetz von außen (oben, hinten, seitlich) nur 30 % laut.
- Option „Kamera: Beide Spieler im Bild“ – zoomt heraus, damit beide Feldspieler (und der freie Ball) zu sehen sind.
- △-Pass frei: kein Einrasten auf den Mitspieler, kein Zufall – Richtung genau wie der Stick, Länge = Aufladung.

Neu in v7:
- Direktpass: Während der Ball zu dir unterwegs ist, X / △ / ○ halten = nächsten Pass vorbereiten (Kraft + Richtung mit dem Stick). Der Spieler läuft selbst zum Ball und spielt ihn ohne Annahme direkt weiter (auf den Mann / in den Lauf / hoch). Loslassen vor der Ankunft merkt sich den Pass (✓ an der Leiste), noch gehalten = wird beim Ankommen gespielt.
- Rote Zone bei Schuss und Wurf: Leiste füllt in 0,68 s statt 0,85 s, Rot beginnt bei 70 % statt 86 % (nach ca. 0,48 s statt 0,73 s). Im Roten geht der Ball meist drüber oder seitlich vorbei (am Anfang ~60 %, am Ende ~97 %). Der Mitspieler (KI) zieht nicht ins Rote.
- Neue Standards: Keeper nur auf der Linie, Kamera „beide Spieler im Bild“ (gilt einmalig auch für bisher gespeicherte Einstellungen; danach bleibt deine Wahl).
- Animation: Schuss mit Ausholen, Durchschwung und Nachschwingen, Oberkörper dreht mit, Arme zur Balance. Wurf mit weit zurückgenommenem Arm und Peitschenbewegung. Ball am Fuß leicht rechts neben dem Körper.
- Keeper macht Sidesteps (führendes Bein öffnet, hinteres zieht nach) statt zu gleiten.

Neu in v8:
- Bewegliches Tor vor dem Korb entfernt. Stattdessen ist der Korbwurf schwerer, wenn man ihn im Lauf ansetzt (grüner Bereich bis 55 % kleiner) oder der Verteidiger nah ist (unter 5,5 m, bis 60 % kleiner). Beides wirkt zusammen.
- Wurfzone (Option, Standard an): Innerhalb des ersten Bogens nach dem Torraum (15 m um den Korb, hellblau) ist kein Schuss mit dem Fuß erlaubt. Wer dort einen Direktschuss/Volley auflädt, fängt den Ball stattdessen. Auch der Mitspieler fängt dort.
- „Gehalten“ wird nicht mehr eingeblendet.
- Passgeber bleibt nach dem Pass 0,7 s stehen und läuft danach nie vor den Ball, sondern geht von der Passlinie weg. Die beiden Angreifer bleiben auf gegenüberliegenden Seiten, mindestens 8 m auseinander.
- Sprint in 5 Segmenten (je 1,5 s): Ist ein Segment leer, 3 s kein Sprint. Nach dem 5. Segment lädt die Leiste 10 s lang komplett – erst dann wieder Sprint. Jeder neue Angriff startet mit voller Leiste.
- Verteidiger (Option, Standard aus, blau): startet 8 m vor dem Tor und rückt heraus. Stellt den Passweg zu, fängt flache Pässe mit dem Fuß und hohe mit der Hand ab (harte Pässe seltener), blockt Schüsse, tackelt den Ballführer (am Boden oder aus der Hand) – beim Korbwurf mit höchster Priorität. Hat er den Ball, schlägt er ihn nach etwa 1 s weit raus = Ballverlust. Vorher: X = Tackling, um ihn zurückzuholen; den Befreiungsschlag kann man mit L1 fangen.
