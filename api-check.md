
# HugoSMP Intelligence – API-Prüfung

## Ziel
Die HugoSMP-Intelligence-App soll echte Marktdaten von HugoSMP Market verwenden.

## Datenquelle
- Website: https://hugosmp-market.net/
- Live Feed: https://hugosmp-market.net/live
- Datenschutzerklärung: https://hugosmp-market.net/datenschutz

## Benötigte Daten
- Item-Name
- Item-Menge
- Auktionspreis
- Verkäufer
- Zeitpunkt des Angebots
- Auktionen und Orders
- Historische Preisentwicklung, falls verfügbar

## Bisher bestätigte Informationen
Die Live-Seite zeigt aktuelle Auktionen und Orders.

Die Datenschutzerklärung erwähnt vorgesehene Schnittstellen für Markt- und Spielerdaten. Einzelne Ansichten können einen Login oder Market+ voraussetzen.

## Noch zu prüfen
- Gibt es eine öffentlich dokumentierte API?
- Welche Endpunkte liefern Auktionen?
- Welche Endpunkte liefern Orders?
- Sind historische Preisdaten öffentlich abrufbar?
- Gibt es Zugriffsbeschränkungen oder Nutzungsbedingungen?

## Wichtige Regeln
- Keine Preise erfinden.
- Keine Beispieldaten als echte Live-Daten anzeigen.
- Keine Zugangsdaten oder privaten Tokens im öffentlichen Frontend speichern.
- Keine automatischen Benachrichtigungen.
- Daten nur bei manueller Aktualisierung abrufen.

## Status
API-Anbindung: Noch nicht eingerichtet.
Live-Daten: Noch nicht verbunden.
