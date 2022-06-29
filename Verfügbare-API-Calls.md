## `POST /api/users` - Registration eines neuen Users

**Request:**

- email: String
- password: String (Mindestlaenge von 6 Zeichen)

**Response:**

- Object: User

## `POST /api/sessions` - Einloggen bzw. das Erstellen einer gültigen Session

**Request:**

- email: String
- password: String

**Response:**

- accessToken: String
- refreshToken: String
- userId: String

## `POST /api/deleteUsers` - Löscht den Nutzer und alle vom Nutzer erstellten Verträge

**Request:**

- email: String
- password: String

**Response:**

- Obejct: User

## `PUT /api/changePassword/:email` - Ändern des Passworts eines Users

**URL-params:**

- email des Nutzers

**Request:**

- oldPassword: String
- password: String
- passwordConfirmation: String

**Response:**

- Object: User

## `PUT /api/forgotPassword` - Zurücksetzen des Passworts. passwordClear wird an registrierte Email versendet. passwordHashed wird im Backend erneut gehashed und in der DB hinerlegt.

**Request:**

- email: String
- passwordClear: String
- passwordHashed: String

**Response:**

- Object: User

## `GET /api/sessions` - Abfrage alle aktiven Sessions

**Request:**

- /

**Response:**

- Liste von aktiven Sessions

## `DELETE /api/sessions` - Ausloggen und löschen der aktiven Session des Users

**Request:**

- /

**Response:**

- accessToken: String
- refreshToken: String
- userId: String

## `POST /api/contracts` - Vertrag erstellen

**Request:**

- name: String (Pflichtfeld)
- betrag: String (Pflichtfeld)
- vertragspartner: String
- labelName: String
- images: String
- description: String
- intervall: String
- vertragsBeginn: String
- vertragsEnde: String
- kuendigungsfrist: String
- erstZahlung: String

**Response:**

- Object: Vertrag

## `PUT /api/contracts/:contractId` - Bearbeiten eines bereits existierenden Vertrages

**Url-params:**

- contractId: String

**Request:**

- name: String (Pflichtfeld)
- betrag: String (Pflichtfeld)
- vertragspartner: String
- labelName: String
- images: String
- description: String
- intervall: String
- vertragsBeginn: String
- vertragsEnde: String
- kuendigungsfrist: String
- erstZahlung: String

**Response:**

- Object: Vertrag

## `GET /api/contracts/:contractId` - spezifischen Vertrag abrufen

**URL-params:**

- contractId: String

**Request:**

- /

**Response:**

- Object: Vertrag

## `DELETE /api/contracts/:contractId` - löschen eines spezifischen Vertrags

**URL-params:**

- contractId: String

**Request:**

- /

**Response:**

- Object: Vertrag

## `GET /api/contractUser/:userId`

**URL-params:**

- userId: String

**Request:**

- /

**Response:**

- Liste mit allen Verträgen des Nutzers

## `POST /api/labels` - Erstellen eines Labels

**Request:**

- labelName: String 
- labelColor: String

**Response:**

- Object: Label

## `GET /api/labels` - Abfrage aller Labels

**Request:**

- /

**Response:**

- Liste aller Label Objects

## `GET /healthcheck` - Check ob Server läuft

**Request:**

- /

**Response:**

- HTTP Status Code 200
