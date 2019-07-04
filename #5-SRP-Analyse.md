Laut Definition sagt das SRP in der objektorientierten Programmierung aus, dass jede Klasse nur eine fest definierte Aufgabe zu erfüllen hat. In einer Klasse sollten lediglich Funktionen vorhanden sein, die direkt zur Erfüllung dieser Aufgabe beitragen. <br>
Die Bezeichnung Single-Responsibility Prinzip wurde erstmalig von Robert C. Martin eingeführt und setzt einen anderen Schwerpunkt:
> „Es sollte nie mehr als einen Grund geben, eine Klasse zu ändern.“ [Martin2002]

Demnach wird im Folgenden ein Entwurf zum Single Responsibility Prinzip im Bezug auf unsere Web-Applikation beschrieben. <br>
Hierbei machen wir Auusagen zu den Funktionen einzelner Klassen, welche zur Erfüllung von bestimmten Aufgaben beitragen sollen.

## 6.1 Dienstgeber Funktionen

### FanGruppen

* Erstellen/Speichern von FanGruppen
* Bearbeitung von FanGruppen
* Löschen von FanGruppen
* Hinzufuegen von GruppenLocation
* Entfernen von GruppenLocation
* Bereitstellung aller FanGruppen
* Filterung von FanGruppen über GruppenLocation
* Filterung von FanGruppen über Team

### FanEvents

* Erstellen/Speichern von FanEvents
* Bearbeiten von FanEvents
* Löschen von FanEvents
* Hinzufuegen von EventLoc
* Entfernen von EventLoc
* Bereitstellung aller FanEvents
* Filterung von FanEvents über EventLoc
* Filterung von FanEvents über Team

### Users

* Erstellen/Speichern von Usern
* Bearbeitung von Usern
* Bereitstellung von Usern
* Suche nach Usern


## 6.2 Dienstnutzer Funktionen 

* Beziehung der Daten von Dienstgeber
* Suche nach einer FanGruppe
* Suche nach FanEvents
* Abonnieren von FanGruppen
* Abonnieren von GroupLocation in Gruppen
* Abonnieren von EventLoc in Events

*** 
[Zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)