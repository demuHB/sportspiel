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

Danach in `kits/kits.json` eintragen, welche Dateien es gibt:
```json
{ "metro": ["trikot_heim","hose_heim","stutzen_heim","trikot_ausw"] }
```
Für jedes fehlende Teil nimmt das Spiel weiter die bisherigen Farben.

### Kombinieren
Im Hauptmenü gibt es die Zeile **„Trikot / Hose / Stutzen“**. Dort wählst du mit ◀ ▶ für dein Team jede Kombination, z. B. *Heim / Ausw. / Heim*.
Sind die Farben einem Gegner zu ähnlich, wechselt der Gast automatisch auf das Auswärtstrikot.

Ein fertiges Beispiel liegt in `templates/beispiel/metro/`.

## Banden (1400 × 100 px, PNG)

`bande_vorlage.png` entspricht einem Bandenstück von 12 m Länge. Gut lesbar wird es, wenn Logo oder Text 3× nebeneinander stehen, wie in der Vorlage.

Ablegen unter `ads/`, dann in `ads/ads.json` auflisten:
```json
["sponsor1.png","sponsor2.png","sponsor3.png"]
```
Die Bilder wechseln sich entlang beider Längsseiten ab. Ist die Liste leer, bleiben die bisherigen Texte.
