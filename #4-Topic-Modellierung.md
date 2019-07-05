## 4.1 Topic Modelle

Ein Topic-Modell stellt die Publish-Subscribe-Kommunikation zwischen einzelnen Teilnehmern dar. Bei dieser Art von Kommunikation stellt ein Anbieter Nachrichten unter bestimmten Topics bereit, welche von dem Abonnent subscribed/abonniert werden.


## 4.2 Modell
![PubSub](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/blob/master/PubSubWBA2.png)

## 4.3 Umsetzung Pub/Sub Kommunikation

Die Publish Subscribe werden in Faye umgesetzt.

### FanGruppe

`fangroup/{team}/{location}`

* Der Dienstnutzer subscribed automatisch zu diesem Topic, sobald dieser nach einer bestimmten FanGruppe anhand von Team und ggf. Location sucht. Bei der Suche muss der User ein Team und gegebenenfalls eine Location angeben.
* Wenn ein Dienstnutzer eine neue FanGruppe erstellt, wird das Team und die Location von dieser FanGruppe übernommen und auf dieses Topic gepublished.

### FanEvent

`fanevent/{team}/{location}`

* Der Dienstnutzer subscribed automatisch zu diesem Topic, sobald dieser nach einem bestimmten FanEvent anhand von Team und ggf. Location sucht. Bei der Suche muss der User ein Team und gegebenenfalls eine Location angeben.
* Wenn ein Dienstnutzer ein neues FanEvent erstellt, wird das Team und die Location von diesem FanEvent übernommen und auf dieses Topic gepublished.

*** 
[Zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)