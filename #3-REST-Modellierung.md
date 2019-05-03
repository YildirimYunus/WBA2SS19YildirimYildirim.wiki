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