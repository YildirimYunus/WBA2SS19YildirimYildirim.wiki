## 3.1 Rest Spezifikation

### Users

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /users  | POST  | Fügt einen neuen User hinzu  | application/json | application/json   | `200 (OK), 201 (Created), 204 (No Content)`  |
| /users| GET  | Gibt alle User aus  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /users/?name=search+term  | GET  | User-Liste wird nach bestimmten Parametern durchsucht  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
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
| /groups/?tag=filter  | GET | Filtert Gruppen nach einem oder mehreren bestimmten Tag(s)  | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

### Teams

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /teams  | GET    | Gibt alle Teams aus  | text/plain | application/json   | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/?name=search| GET  | Game-Liste wird nach bestimmten Parameter durchsucht | text/plain  | application/json   | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/?tag=filter  | GET  | Filtert Games nach einem bestimmten Tag | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /teams/:gameID  | GET    | Gibt Information zu einen bestimmten Game zurück | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

### Events

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /events | POST | Fügt ein neues Event hinzu | application/json | application/json   | `200 (OK), 201 (Created), 204 (No Content)`  |
| /events | GET  | Gibt alle Events aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |
| /events/:eventID | GET  | Gibt ein bestimmtes Event aus | text/plain  | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)` |
| /events/:eventID | PUT  | Aktualisiert Informationen über bestimmtes Event | application/json  | application/json  | `200 (OK), 201 (Created), 204 (No Content)`  |
| /events/:eventID | DELETE  | Löscht bestimmtes Event | application/json  | application/json  | `202 (Accepted), 204 (No Content), 200 (OK), 404 (Not Found)`  |
| /events/?tag=filter | GET | Filtert Events nach einem bestimmten Tag  | text/plain | application/json  | `200 (OK), 404 (Not Found), 400 (Bad Request)`  |

## 3.2 Ressourcen

Die Definition der Ressourcen wurde abgeleitet von essentiellen Schlüsselwörtern aus dem Exposé.
Das Exposé beschreibt eine Gruppe von Nutzern (Ressource : User) und deren Zusammentreffen und gemeinsames Schauen in Gruppen (Ressource : FanGruppe) abhängig von der Mannschaft (Ressource : Teams), die sie unterstützen.
Außerdem existieren zeitlich begrenzte Veranstaltungen bzw. Fußballpartien (Ressource : Event), die ein Nutzer erstellen oder betreten kann.

## 3.3 HTTP Statuscodes
