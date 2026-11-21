# Kampf und Schaden

Der Kampf läuft über Chat-Karten mit Buttons. Die Reihenfolge entspricht dem Regelablauf des Corebooks (Kapitel 2).

## Ablauf

1. **Angriff** (Waffe im Kampf-Reiter einsetzen, Ziel anvisieren)
   - Feuermodi **RM/HM/SM/VM/GM/SP**
   - Rückstoß gegen RD (inkl. ST/5)
   - Zielen und Auflage
   - **Reichweiten-Mindestwurf** aus der Token-Entfernung
   - Munition und Sondermunition (Verbrauch automatisch)
2. **Verteidigung** durch das Ziel (Button an der Angriffskarte)
   - steigender Malus je Defensivaktion in der Runde
   - Parade, Blocken, Ausweichen, PSI
3. **Gute Treffer** und **Schaden** (Trefferzone per Rolltable, Flächenschaden an allen Zonen)
4. **Widerstand** des Ziels
   - Konstitutionsprobe + Rüstung
   - panzerbrechend, Wucht gegen MK:A
   - Nicht-letal-Schaden, Strukturschaden

### Schaden ohne Ziel

Ist kein Ziel markiert, bietet die Angriffskarte **Schaden würfeln (ohne Ziel)** an (bei Mehrfachangriffen je Angriff). Die Schadenskarte kann den Schaden danach auf markierte oder ausgewählte Tokens anwenden und für sie den Widerstand würfeln.

### Schaden über Zeit

Effekte mit Schaden je Kampfrunde (zum Beispiel Brandschaden durch PSI-Apps) werden zu Beginn jeder neuen Runde automatisch angewandt, siehe [Zeitsteuerung](Zeitsteuerung).

## Körperzonen

Jeder Charakter hat **11 Körperzonen** mit eigenen TP, Rüstung/MK und Schadensschwelle. Wundmalus, Bewusstlosigkeit, Regeneration und Blutpunkte werden daraus abgeleitet.

## Initiative

Per **Reaktion** (Mexican Standoff). Ein Rundenwechsel setzt die Defensivaktionen zurück. Die Option *Automatische Regeneration* lässt Kämpfer mit Regeneration zu Beginn ihres Zuges regenerieren. Der Bogen zeigt Regeneration einheitlich als Geschwindigkeit und Pool (zum Beispiel „5/Runde · Pool 60/80“).

## Mehrfachangriff

Mehrfachangriffe (Akimbo, Dual Wielding, Storm of Fists u. a.) sind im Angriffsdialog möglich: je Angriff ein Verteidigungsknopf. Details: [Style-Skills](Style-Skills).

## Manuelle Eingriffe

Der Schadensdialog (`game.noreturn.manualDamageDialog`) erlaubt freie Schadenswürfe, etwa für Sturz oder Umweltschaden. Heilung per Dialog am Bogen.

## Nicht automatisiert

Sperrfeuer, Verbluten, Taped-Ware-Defekte, CT-Verwandlung und Crafting-Dauer bleiben bewusst Spielleiterentscheidung. Weitere Lücken (Sturzschaden, Unterstützende Aktion, Coup de Grace u. a.): [Bekannte Lücken](Bekannte-Luecken).
