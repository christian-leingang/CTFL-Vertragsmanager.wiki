### (1) POST '/api/users' - Registration eines neuen Users
Request:
* email: String
* password: String (Mindestlaenge von 6 Zeichen)

Response:
* Object: User 
### (2) POST '/api/sessions' - Einloggen bzw. das Erstellen einer gültigen Session

Request: 
* email: String
* password: String

Response:
* accessToken: String
* refreshToken: String
* userId: String
### (3) POST '/api/deleteUsers' - Löscht den Nutzer und alle vom Nutzer erstellten Verträge

Request:
* email: String
* password: String

Response: 
* Obejct: User
### (4) PUT /api/changePassword/:email - Ändern des Passworts eines Users

URL-params:
* email des Nutzers

Request: 
* oldPassword: String
* password: String
* passwordConfirmation: String

Response:
* Object: User
### (5) GET '/api/sessions' - Abfrage alle aktiven Sessions 

Request:
* /

Response:
* Liste von aktiven Sessions
### (6) DELETE '/api/sessions' - Ausloggen und löschen der aktiven Session des Users

Request:
* /

Response:
* accessToken: String
* refreshToken: String
* userId: String
### (7) POST '/api/products' - Vertrag erstellen

Request:
* name: String (Pflichtfeld)
* betrag: String (Pflichtfeld)
* vertragspartner: String
* labelName: String
* images: String
* description: String
* intervall: String
* vertragsBeginn: String
* vertragsEnde: String
* kuendigungsfrist: String
* erstZahlung: String

Response:
* Object: Vertrag
### (8) PUT '/api/products/:contractId' - Bearbeiten eines bereits existierenden Vertrages

Url-params:
* contractId: String

Request:
* name: String (Pflichtfeld)
* betrag: String (Pflichtfeld)
* vertragspartner: String
* labelName: String
* images: String
* description: String
* intervall: String
* vertragsBeginn: String
* vertragsEnde: String
* kuendigungsfrist: String
* erstZahlung: String

Response:
* Object: Vertrag
### (9) GET '/api/products/:contractId' - spezifischen Vertrag abrufen

URL-params:
* contractId: String

Request:
* /

Response:
* Object: Vertrag
### (10) DELETE '/api/products/:contractId' - löschen eines spezifischen Vertrags

URL-params:
* contractId: String

Request:
* /

Response:
* Object: Vertrag
### (11) GET '/api/contractUser/:userId

URL-params: 
* userId: String

Request:
* /

Response:
* Liste mit allen Verträgen des Nutzers
### (12) POST '/api/labels' - Erstellen eines Labels

Request:
* labelName: String
* labelColor: String

Response: 
* Object: Label
### (13) '/api/labels' - Abfrage aller Labels

Request:
* /

Response:
* Liste aller Label Objects
### (14) GET '/healthcheck' - Check ob Server läuft

Request:
* /

Response:
* HTTP Status Code 200