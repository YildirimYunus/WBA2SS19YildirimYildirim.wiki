## 3.1 Rest Spezifikation

### Users

| Ressource  | Methode  | Semantik  | Content-type (req)  | Content-type (res)  | Status Codes  |
|---|:--|:--|:--|:--|:--|
| /users  | POST  | Fügt einen neuen User hinzu  | application/json | application/json   |   |
| /users| GET  | Gibt alle User aus  |   | application/json  |   |
| /users/?name=search+term  | GET  | User-Liste wird nach bestimmten Parametern durchsucht  |   | application/json  |   |
| /users/:userID  | GET  | Gibt Information zu einen bestimmten User zurück  |   | application/json  |   |
| /users/:userID  | PUT  | Aktualisiert Informationen über bestimmten User | application/json  | application/json  |   |
| /users/:userID  | DELETE | Löscht bestimmten User  | application/json  | application/json  |   |