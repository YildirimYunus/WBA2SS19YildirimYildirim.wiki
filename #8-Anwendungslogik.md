## 8.1 Dienstgeber

### 8.1.1 ID-Generierung

Wenn ein User erfolgreich ein POST auf eine der Ressourcen (User, FanEvent oder FanGruppe) ausführt und somit eine Instanz erzeugt wird, wird automatisch eine ID generiert.Somit sind Objekt-Instanzen der jeweiligen Ressourcen eindeutig identifizierbar.

### 8.1.2 Vorschläge von FanEvents und FanGruppen

Ein User kann in seinem Profil sein favorisiertes Team und seine Location angeben:

~~~~
{
       "id":0,
       "name":"Bill", 
       "nachname":"Snipet",
       "location":"Köln", 
       "username":"Trabzonee",
       "teams":"Trabzonspor"},
} 
~~~~

Die Angaben der location und der teams sind Topics, die der User subscribed bzw. abonniert. <br>
Sobald sich der User sich im System anmeldet wird er automatisch über die abonnierten Topics benachrichtigt, die gepublished wurden sind und mit den Angaben des Users übereinstimmen. <br>
Hierbei werden FanGruppen aller Art und aktuelle oder zukünftige FanEvents berücksichtigt.

### 8.1.3 Validierung

Sobald ein PUT oder POST Befehl ausgeführt wird, überprüft das System für die übergebene Instanz einer Ressource, ob die Attribute in der jeweiligen JSON-Datei vorhanden sind und ob diese korrekt eingetragen wurden. Im Fall der Übergabe von fehlerhaften Daten zeigt der Server dem User eine entsprechende Fehlermeldung an.

## 8.2 Dienstnutzer

### 8.2.1 FanGruppe/FanEvent suchen

Der User (1) besitzt die Möglichkeit nach bestimmten FanGruppen und/oder FanEvents zu suchen.
Dafür benötigt das System lediglich die Eingabe eines Teams und ggf. einer Location um die Suche auf einen Ort zu begrenzen. Anschließend gibt das System die entsprechenden Suchergebnisse sprich FanGruppen/FanEvents aus.
Gleichzeitig zu diesem Prozess subscribed der User die gesuchten Topics(Team und ggf. Location).
Sobald nun ein anderer User (2) mit POST eine FanGruppe bzw. ein FanEvent erstellt und somit zu bestimmten Topics published, wird der User (1) darüber benachrichtigt.

~~~~
client.subscribe('/' + team + '/' + location, function(message) {
		console.separate();		
		console.log(chalk.blue('Found a fangroup for: ' + team));
		console.log(message.data);
		console.separate();
});
~~~~
~~~~
client.publish('/'+ response.body.team + '/' + element, {
		data: response.body
});
~~~~
*** 
[Zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)