## Use Case 1: Suche nach FanGruppen


| Name  | Gruppensuche  |
|---|:--|
| Beschreibung  | Ein User sucht nach einer FanGruppe anhand von Standort und Team  | 
| Vorbedingung  | - Der User muss eingeloggt sein.<br> - Das Team, nach dem gesucht wird, muss existieren. <br>- Es muss eine entsprechende FanGruppe vorhanden sein.  | 
| Haupt-Szenario  | 1. Der User wählt die Funktion der Gruppensuche.<br> 2. Zunächst muss der User ein Team angeben, zu welchem er eine FanGruppe finden möchte.<br>3. Der User gibt den Standort der gewünschten FanGruppe an  | 
| Alternativ-Szenario  | / | 
| Ausnahme-Szenario  | 2.1 Das Team existiert nicht. <br>2.2 Für dieses Team sind keine FanGruppen vorhanden.<br>3.1 In diesem Standort existiert nicht die gewünschte FanGruppe  | 
| Nachbedingung  | Der User wird im Anschluss auf die Suche darüber benachrichtigt, ob die Suche erfolgreich war und zeigt die Suchergebnisse an.  |

## Use Case 2: FanEvent erstellen 

| Name  | Gruppensuche  |
|---|:--|
| Beschreibung  | Ein Nutzer erstellt ein FanEvent mit Angabe bestimmter Merkmale, welches gespeichert wird und daraufhin abrufbar ist.  | 
| Vorbedingung  |  1. Der Nutzer wird vom System anhand seiner UserID identifiziert  | 
| Haupt-Szenario  | 2. Der Nutzer erstellt das FanEvent und gibt dabei bestimmte Informationen an (Fußballpartie, Datum, Uhrzeit, Standort, Kapazität).<br> 3. Das System prüft, ob die Angaben gültig sind. <br>4. Das FanEvent wird gespeichert.  | 
| Alternativ-Szenario  | / | 
| Ausnahme-Szenario  | 3.1 Die Angaben sind nicht gültig und das System fordert den Nutzer auf, den Fehler zu korrigieren.<br>  | 
| Nachbedingung  | 1.1 Der Nutzer wird über die erfolgreiche Identifizierung und über den erfolgreichen Login benachrichtigt.<br>4.1 Der Nutzer wird über die erfolgreiche Erstellung des FanEvents benachrichtigt.  |

*** 
[Zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)