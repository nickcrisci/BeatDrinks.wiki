Ressource Preference
| URI | Methode |  Semantik | Content-Type (req) | Content-Type (res) | Statuscode |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| /preferences  | GET  | Liste gesetzter Präferenzen |   | JSON  | 200 |
| /preferences/{name}  | GET  | Informationen zu einzelner Präferenz  |   | JSON | 200 |
| /preferences/{name}  | SET | Präferenz erstellen  | JSON  | | 200 |
| /preferences/{name}  | PATCH | Präferenz aktualisieren | JSON  | | 200 |

Cocktail&Musik Kombi Preference
| URI | Methode |  Semantik | Content-Type (req) | Content-Type (res) | Statuscode |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| /combination| GET  | Kombination Anfragen |   | JSON  | 200 |
