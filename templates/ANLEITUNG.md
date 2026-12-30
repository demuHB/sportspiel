# Vorlagen für Trikots, Hosen, Stutzen und Banden

## Trikot, Hose, Stutzen (je 1024 × 1024 px, PNG)

| Vorlage | Inhalt |
|---|---|
| `trikot_vorlage.png` | Oben (3/4 des Bildes): Rumpf einmal rundherum, von links nach rechts: **rechte Seite, vorne, linke Seite, hinten**. Unten (1/4): rechter Ärmel (links im Bild) und linker Ärmel (rechts im Bild), jeweils mit einem schmalen Streifen für die Schulter. |
| `hose_vorlage.png` | Obere Hälfte: Hose rundherum (Bund oben, Schritt unten). Untere Hälfte: linkes und rechtes Hosenbein. |
| `stutzen_vorlage.png` | Das ganze Bild ist ein Stutzen rundherum (oben = unter dem Knie, unten = Knöchel). Er gilt für beide Beine. |

So gehst du vor:
1. Die Vorlage in einem Malprogramm öffnen und eine neue Ebene darüberlegen.
2. Das Design malen. Die Farben und Beschriftungen der Vorlage dienen nur zur Orientierung und kommen weg.
3. Ohne die Hilfsebene als PNG speichern.

Hinweise:
- Rückennummer und Nummer vorne setzt das Spiel selbst darüber. Die roten Kästen zeigen, wo sie landen.
- Kragen, Saum, Ärmelbündchen und Stutzenring zeichnet das Spiel in der Akzentfarbe des Teams.
- Linker und rechter Bildrand stoßen auf der rechten Seite zusammen. Was dort steht, sollte also nahtlos ineinander übergehen.

### Dateien ablegen

```
kits/<team>/trikot_heim.png    kits/<team>/trikot_ausw.png
kits/<team>/hose_heim.png      kits/<team>/hose_ausw.png
kits/<team>/stutzen_heim.png   kits/<team>/stutzen_ausw.png
```
Als `<team>` stehen zur Wahl: metro, eclipse, vanillas, vikings, galacticos, warriors, cyber, dragons.

**`kits/kits.json` musst du nicht anfassen.** Das erledige ich vor jedem Hochladen automatisch (Skript `tests/mk_kits_json.py`).
Dabei werden auch kleine Abweichungen korrigiert: Ein Ordner „Metro United“ wird zu `metro`, `Shirt-Home.jpg` zu `trikot_heim.png`, und andere Größen werden auf 1024 × 1024 gebracht.
Fehlt ein Teil, nimmt das Spiel dafür weiter die bisherigen Farben.

### Kombinieren
Nach der Teamwahl im Hauptmenü auf **„WEITER ▶ Trikots“**. Dort siehst du beide Teams mit Figur und wählst für **Trikot, Hose und Stutzen** jeweils *Heim* oder *Ausw.*
Sind sich die Trikots zu ähnlich, erscheint ein Hinweis.

Ein fertiges Beispiel liegt in `templates/beispiel/metro/`.

## Banden (1200 × 100 px, PNG)

Ein Bild = ein Bandenstück (ca. 10 m). Es besteht aus **3 Feldern zu je 400 × 100 px (4 : 1)**, das ganze Bild hat also 12 : 1.

| | x von – bis | Breite |
|---|---|---|
| Feld 1 | 0 – 399 | 400 px |
| Feld 2 | 400 – 799 | 400 px |
| Feld 3 | 800 – 1199 | 400 px |

Sicherer Bereich je Feld: 8 px Rand frei lassen (384 × 84 px, Rahmen in `bande_vorlage.png`).
Schärfer geht es mit 2400 × 200 px (3 × 800 × 200) – gleiches Verhältnis, wird genauso angezeigt.

Ablegen unter `ads/`, dann in `ads/ads.json` auflisten:
```json
["sponsor1.png","sponsor2.png","sponsor3.png"]
```
Die Bilder wechseln sich entlang beider Längsseiten ab. Ist die Liste leer, bleiben die bisherigen Texte.
