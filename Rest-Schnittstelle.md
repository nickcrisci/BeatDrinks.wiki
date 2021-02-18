## Ressource Preference
| URI | Methode |  Semantik | Content-Type (req) | Content-Type (res) | Statuscode |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| /preferences  | GET  | Liste gesetzter Präferenzen |   | JSON  | 200 |
| /preferences/{name}  | GET  | Informationen zu einzelner Präferenz  |   | JSON | 200 |
| /preferences/{name}  | SET | Präferenz erstellen  | JSON  | | 200 |
| /preferences/{name}  | PATCH | Präferenz aktualisieren | JSON  | | 200 |

## Cocktail&Musik Kombi Preference
| URI | Methode |  Semantik | Content-Type (req) | Content-Type (res) | Statuscode |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| /combination/track/:userId?limit={int}&market={}&mood={} | GET  | Kombination Anfragen |   | JSON  | 200 |
| /combination/playlist/:userId?limit={int}&market={}&mood={} | GET  | Kombination Anfragen |   | JSON  | 200 |

##User Ressource
| URI | Methode |  Semantik | Content-Type (req) | Content-Type (res) | Statuscode |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| /users/:id?limit={int}&page={int} | GET | User Anfrage | | JSON | 200 |
| /users | POST | User anlegen | JSON | JSON | 201 |
| /users/:id | DELETE | User löschen | | | 204, 404 |

***

## HTTP-Statuscodes
### 100er (informative Response)
| Code | Bedeutung |  Beschreibung |
| ------------- | ------------- | ------------- |
| 1xx  | aaa | bbb |
### 200er (erfolgreiche Antwort)
| Code | Bedeutung |  Beschreibung |
| ------------- | ------------- | ------------- |
| 2xx  | aaa | bbb |
### 300er (Umleitung der verlangten URI)
| Code | Bedeutung |  Beschreibung |
| ------------- | ------------- | ------------- |
| 3xx  | aaa | bbb |
### 400er (Client-Fehler)
| Code | Bedeutung |  Beschreibung |
| ------------- | ------------- | ------------- |
| 4xx  | aaa | bbb |
### 500er (Server-Fehler)
| Code | Bedeutung |  Beschreibung |
| ------------- | ------------- | ------------- |
| 5xx  | aaa | bbb |