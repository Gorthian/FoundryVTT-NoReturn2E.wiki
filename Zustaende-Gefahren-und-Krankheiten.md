# Zustände, Gefahren und Krankheiten

## Zustände im Token-HUD

Das Token-HUD zeigt nur noch die Zustände des Systems (die Standardliste von Foundry ist ersetzt, nur „Besiegt“ bleibt):

- **Extreme Temperatur** in drei Stufen (−1W, −2W, −3W auf alle Werte),
- **Verstrahlt** (mit Kategorie),
- **Erkrankt**,
- **Andauernder Schaden**.

Die Temperaturstufen wirken als Effekt auf den Malus des Charakters.

## Gefahren auslösen (SL)

Das Makro **Gefahr auslösen** (Compendium *SL-Makros*, API `game.noreturn.hazard()`) wirkt auf die markierten Tokens. Es deckt ab: extreme Temperatur, Fress-Regen, Sandsturm, Todesnebel, toxische Gewässer und Verstrahlung (mit Kategorie und der Angabe, ob die Schutzkleidung dicht ist), außerdem „Strahlungsgebiet verlassen“. Das Makro setzt den passenden Zustand, wendet Schaden mit Widerstandsprobe an und zieht Organismus ab. Die Werte stammen aus dem Corebook, im Dialog steht jeweils ein eigener Kurzhinweis.

Gefahrenschaden trifft die Zone 7 (Rumpf).

## Krankheiten

Krankheiten sind ein eigener Item-Typ. Am Charakterbogen (Reiter Eigenschaften) gibt es

- die **Infektionsprobe** gegen die Infektionsresistenz,
- **einen Tag vorrücken** im Krankheitsverlauf,
- **Heilen**.

Eine Krankheit hat Intensität, Identifizierungs-Mindestwurf, Inkubationszeit, Maluswürfel und Verlaufsschritte (Organismus, Psyche und Schaden je X Tage). Aktive Krankheiten setzen den Zustand „Erkrankt“ samt Malus. Das Compendium **Krankheiten** enthält neun Einträge (zum Beispiel Fleischrost, Grippe, Nemo-Virus, Yesterday-Grippe), das Makro **Krankheit übertragen** steckt markierte Tokens an.

Einige Besonderheiten (Eskalation bei Fleischrost, Wissensmalus der Yesterday-Grippe) stehen nur als Hinweistext am Item.

## Flora

Das Compendium **Flora** (Item-Typ „Flora“) enthält 12 Pflanzen und Pilze mit Verbreitung, Preis und Wirkung.

## Zeit vergeht

Das Makro **Zeit vergeht** rückt Krankheitsverläufe um Tage oder Zonate vor und wendet die Strahlungsregel an (nur im Strahlungsgebiet und ohne dichte Schutzkleidung). Zusätzlich reagiert das System auf die [Zeitsteuerung](Zeitsteuerung): Läuft die Weltzeit, geschieht das automatisch (Einstellung *Zeitablauf wirkt auf Krankheiten und Strahlung*).

## Hinweise

- Seit dem Update fehlte in manchen Welten die Registrierung der Typen Krankheit und Flora. Mit der aktuellen Version ist das behoben; danach die Welt neu laden.
- Die Seitenverweise zu den Regeln stehen an den Einträgen. Wörtliche Regeltexte enthält das System nicht.
