# Zeitsteuerung und zeitliche Effekte

Das System kennt eine eigene **NoReturn-Zeitrechnung** und lässt Dauern, Heilung und Schaden über Zeit mit der Weltzeit mitlaufen. Die Zeitsteuerung ist der Spielleitung vorbehalten.

## Kalender (IPK)

Der Kalender folgt der NoReturn-Zeitrechnung: **5-Tage-Woche, 18 Zonate zu je 20 Tagen, Befreiungswoche nach Zonat 9**, 365 Tage im Jahr. Weltzeit 0 entspricht Jahr 5408, Zonat 1, Tag 1, 00:00. Eine **Kampfrunde dauert 3 Sekunden**; Foundry schaltet die Weltzeit beim Rundenwechsel entsprechend weiter (rückwärts läuft sie zurück).

## Zeit-HUD

Das Zeitfenster zeigt Datum, Uhrzeit und ein Tag/Nacht-Symbol. Die Spielleitung kann darin

- Datum und Uhrzeit setzen,
- die Zeit um Kampfrunden, Minuten, Stunden, Tage, Wochen oder Zonate vor- und zurückschieben (Schnellwahl-Knöpfe),
- für markierte Tokens **rasten** lassen (4, 6 oder 8 Stunden),
- die Szenenbeleuchtung pro Szene an die Tageszeit koppeln oder davon lösen.

Per Makro öffnet `game.noreturn.time.openHud()` das Fenster. Weitere Funktionen der API: `getDate`, `formatDate`, `advance`, `setDate`, `toWorldTime`, `darknessAt`. Nach jeder Zeitänderung löst das System den Hook `noreturn.timeAdvanced` aus, auf den eigene Makros und Module reagieren können.

### Systemeinstellungen (Welt)

| Einstellung | Standard | Wirkung |
|---|---|---|
| Automatischer Zeitverlauf | an | Die Weltzeit läuft im Kampf mit (3 s je Runde). |
| Zeit-HUD anzeigen | an | Zeigt das Zeitfenster mit Kalender. |
| Zeit-HUD für Spieler | aus | Spieler sehen Datum und Uhrzeit, können aber nichts ändern. |
| Szenenbeleuchtung an Tageszeit koppeln | aus | Die Dunkelheit der Szene folgt der Uhrzeit (Dämmerung). |
| Zeitabläufe automatisieren | an | Natürliche Heilung, Medikation, Blutpunkte und Aufladung laufen mit der Weltzeit. |
| Natürliche Heilung je Tag | an | Je 24 Stunden heilen verletzte Charaktere automatisch. |
| Schaden über Zeit im Kampf | an | Schaden je Kampfrunde wird zu Beginn jeder Runde angewandt. |
| Zeitablauf wirkt auf Krankheiten und Strahlung | an | Verstrichene Tage und Zonate rücken Krankheitsverläufe vor und lösen Strahlungsverluste aus. |

## Zeitliche Effekte

Effekte mit begrenzter Dauer (in Kampfrunden, Minuten, Stunden oder Tagen) laufen über die Weltzeit ab. Ist der Zeitverlauf ausgeschaltet, zählen Rundeneffekte mit dem Kampf-Tracker herunter. Abgelaufene Effekte werden entfernt und per Flüsternachricht gemeldet.

- **PSI-Apps** mit Dauer legen bei gelungener Probe einen Effekt an, entweder auf die Wirkenden selbst oder auf die markierten Ziele. Die Dauer ist eine Formel mit KS, zum Beispiel `KS*2`.
- **Schaden über Zeit:** Apps und Effekte mit Schaden je Kampfrunde richten ihn zu Beginn jeder neuen Runde automatisch an, bei „addiert sich“ steigend. Die Widerstandsprobe würfelt die Spielleitung.
- **Bonus- und Maluswürfel** mit Dauer (zum Beispiel durch Style-Skills wie Der Doktor oder Mixology) laufen von selbst ab.
- Am Charakterbogen (Reiter Kampf) stehen aktive zeitliche Effekte mit Restzeit und einem Knopf zum vorzeitigen Beenden.

## Weitere Abläufe mit der Weltzeit

- **Natürliche Heilung** je 24 Stunden Spielzeit.
- **Chronische Erkrankung** und Langzeit-Medikation: täglich eine Dosis, sonst Organismusverlust.
- **Blutpunkte** bei Sonnenaufgang (bis zum Maximum).
- **Aufladung** biologischer Eigenschaften: Das Feld „Aufladung“ gibt an, nach wie vielen Stunden eine Ladung zurückkommt.
- **Krankheiten und Strahlung** über Tage und Zonate, siehe [Zustände, Gefahren und Krankheiten](Zustaende-Gefahren-und-Krankheiten).

Alles, was von Situation, Kontakt oder Spielleiterentscheid abhängt (etwa Allergien oder Dauer von Blenden), bleibt ein Hinweistext und ist nicht automatisiert. Der Stand steht in [Bekannte Lücken](Bekannte-Luecken).
