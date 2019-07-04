## 3.1 Rest Spezifikation

### Users

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /users  | POST  | Fügt einen neuen User hinzu  | application/json | application/json   | `200 (OK), 201 (Created), 204 (No Content)`  |
| /users| GET  | Gibt alle User aus  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /users/?name=search+team  | GET  | User-Liste wird nach bestimmten Parametern durchsucht  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /users/:userID  | GET  | Gibt Information zu einen bestimmten User zurück  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /users/:userID  | PUT  | Aktualisiert Informationen über bestimmten User | application/json  | application/json  | `200 (OK), 201 (Created), 204 (No Content)`  |
| /users/:userID  | DELETE | Löscht bestimmten User  | application/json  | application/json  | `202 (Accepted), 204 (No Content), 200 (OK), 404 (Not Found)`  |


### FanGruppen

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /groups  | POST  | Fügt eine neue Gruppe hinzu  | application/json | application/json   | `200 (OK), 201 (Created), 204 (No Content)`  |
| /groups| GET  | Gibt alle Gruppen aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /groups/:groupID  | GET  | Gibt eine bestimmte Gruppe aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /groups/:groupID  | PUT  | Aktualisiert Informationen über bestimmte Gruppe | application/json  | application/json  | `200 (OK), 201 (Created), 204 (No Content)`  |
| /groups/:groupID  | DELETE  | Löscht bestimmte Gruppe | application/json  | application/json  | `202 (Accepted), 204 (No Content), 200 (OK), 404 (Not Found)`  |
| /groups/?team=filter  | GET | Filtert Gruppen nach einem oder mehreren bestimmten Tag(s)  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

### Teams

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /teams  | GET    | Gibt alle Teams aus  | text/plain | application/json   | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/?name=search| GET  | Teams-Liste wird nach bestimmten Parameter durchsucht | text/plain  | application/json   | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/?tag=filter  | GET  | Filtert Teams nach einem bestimmten Tag | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/:gameID  | GET    | Gibt Information zu einen bestimmten Team zurück | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

### FanEvent

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /events | POST | Fügt ein neues FanEvent hinzu | application/json | application/json   | `200 (OK), 201 (Created), 204 (No Content)`  |
| /events | GET  | Gibt alle FanEvents aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /events/:eventID | GET  | Gibt ein bestimmtes FanEvent aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)` |
| /events/:eventID | PUT  | Aktualisiert Informationen über bestimmtes FanEvent | application/json  | application/json  | `200 (OK), 201 (Created), 204 (No Content)`  |
| /events/:eventID | DELETE  | Löscht bestimmtes FanEvent | application/json  | application/json  | `202 (Accepted), 204 (No Content), 200 (OK), 404 (Not Found)`  |
| /events/?team=filter | GET | Filtert FanEvents nach dem gewünschten Team  | text/plain | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

### FußballEvent

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /events | GET  | Gibt alle FußballEvents aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /events/?team=filter | GET | Filtert FußballEvents nach dem gewünschten Team  | text/plain | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |


## 3.2 Ressourcen

Die Definition der Ressourcen wurde abgeleitet von essentiellen Schlüsselwörtern aus dem Exposé.
Das Exposé beschreibt eine Gruppe von Nutzern (Ressource : User) und deren Zusammentreffen und gemeinsames Schauen in Gruppen (Ressource : FanGruppe) abhängig von der Mannschaft (Ressource : Teams), die sie unterstützen.
Außerdem existieren zeitlich begrenzte Veranstaltungen bzw. Fußballpartien (Ressource : FußballEvent), die von der API zur Verfügung gestellt werden. Für diese Fußballpartien können User bzw. FanGruppen ein gemeinsames Schauen/Public Viewing (Ressource : FanEvent) erstellen.

## 3.3 HTTP Statuscodes

| Statuscode  | Beschreibung | 
|---|:--|
|  `200 - OK` | Erfolgreiches Abrufen einer Repräsentation durch GET oder PUT  | 
|  `201 - Created` | Erfolgreiches Anlegen einer Ressource durch POST  |
|  `204 - No Content` | Löschen einer Ressource durch DELETE  |
|  `301 - Permanent Redirect` | Weiterleitung bei verschobener Ressource  |
|  `400 - Bad Request` | Die Anfrage wurde aufgrund von fehlerhafter Syntax nicht vom Server verstanden  |
|  `404 - Not Found` | Dienstnutzer versucht auf nicht vorhandene Ressource zuzugreifen  |
|  `405 - Method Not Allowed` | Anwendung dieser HTTP-Methode nicht erlaubt  |
|  `406 - Not Acceptable` | Ein bestimmter Content-Type einer Ressource steht nicht zur Verfügung  |
|  `408 - Request Timeout` | Client hat eine Anfrage nicht vollständig innerhalb des Zeitlimits erhalten  |
|  `409 - Conflict` |  Eine Anfrage konnte nicht beantwortet werden, weil eine bestimmte Ressource nicht mit dem derzeitigen Ressourcen-Zustand übereinstimmt |
|  `415 - Unsupported Media Type` | Dienstnutzer stellt eine Anfrage mit einem nicht unterstützten Content-Type  |
|  `500 - Internal Server Error` | Allgemeine Meldung, wenn ein unerwarteter Server-Fehler aufgetreten ist und die Anfrage aufgrund dessen nicht ausgeführt werden konnte  |
|  `501 - Not Implemented` | Die angeforderte Funktionalität einer Anfrage wird zu dem Zeitpunkt nicht bereitgestellt  |
|  `503 - Service Unavailable` | Der Server ist derzeit nicht verfügbar  |

*** 
[Zurück](https://github.com/YildirimYunus/WBA2SS19YildirimYildirim/wiki)