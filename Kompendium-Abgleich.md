# Items aus Kompendium aktualisieren

Wenn sich Kompendiumseinträge ändern (Korrekturen, neue Felder, neue Effekte), bleiben bereits angelegte Items an Charakteren auf dem alten Stand. Der **Kompendium-Abgleich** gleicht sie nach.

**Vorher ein Backup der Welt anlegen.**

## Aufrufe

| Wo | Was |
|---|---|
| Kopfzeilen-Menü am Charakterbogen | gleicht die Items dieses Charakters ab |
| Button im Actor-Verzeichnis (SL) | gleicht alle Charaktere und Welt-Dokumente ab |
| Systemeinstellungen → Menü *Items aus Kompendium aktualisieren* | wie der Button im Verzeichnis |
| Makro / Konsole | `game.noreturn.syncCompendium()` |
| Start nach einem Systemupdate | die SL wird gefragt, wenn es Änderungen gibt (überspringbar) |

## Was abgeglichen wird

Name, Bild, Beschreibung, Hinweistext, Mechanikfelder, Modifikatoren und Effekte kommen aus dem Kompendium. Vom Spieler gepflegte Werte bleiben, zum Beispiel Menge, ausgerüstet, Munition und Ladezustand, Stufe und Marker. Generator-Varianten (Meisterschaft, Implantat-Skills) behalten ihren Namen bzw. ihre eigenen Werte.

Zusätzlich gleicht die SL-Variante **Welt-Dokumente** ab, die aus Systemkompendien importiert wurden: Makros, Würfeltabellen, Journale (Seiten über den Seitennamen, eigene Seiten bleiben) und Welt-Items. Zugeordnet wird dort nur über die Herkunft, nie über den Namen.

## Vorschau

Der Abgleich zeigt zuerst eine Vorschau mit den Änderungen je Eintrag und einem Häkchen. Zuordnungen, die nur über den Namen ohne Klammerzusatz gelingen, sind als **unsicher** markiert und standardmäßig abgewählt. **Verwaiste** Einträge (im Kompendium nicht mehr vorhanden) werden nur markiert und bleiben erhalten, außer man wählt sie zum Entfernen aus. Eigene Items ohne Kompendiumsquelle bleiben unberührt.

## Ausnehmen

Am Item lässt sich die Option **Nicht aus Kompendium aktualisieren** setzen (zum Beispiel für Hausregeln). In Welt-Dokumenten dient dazu das Flag `flags.noreturn.noSync`.

## Grenzen

Nicht verknüpfte Token-Actors werden nicht erfasst.
