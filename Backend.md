Als Laufzeitumgebung wird im Backend NodeJS verwendet. Der Grund dafür ist vor allem die vielzahl an bereits verfügbaren Modulen und die bereits gesammelte Erfahrung der Projektteilnehmer. 
Das Backend wird in TypeScript implementiert. Dies dient zur Weiterbildung, da bisher noch kein Backend in TypeScript implementiert wurde. Die von Microsoft entwickelte Programmiersprache TypeScript ist eine Obermenge von JavaScript und ergänzt somit JS mit weiteren Funktionen. Des Weiteren wurden eine Vielzahl von Frameworks und Libraries zur Umsetzung verwendet:
* Express
* Mongoose
* Zod
* bcrypt
* Json Web Token

### Express
[Express](http://expressjs.com/) ist ein einfaches, flexibles und zugleich das beliebteste NodeJS Framework, welches zahlreiche Features und Funktionen für Webanwendungen und mobile Anwendungen bereitstellt. Die Verwendung von Express ermöglicht somit die effizientere Entwicklung von REST-API's. 
### MongoDB / Mongoose
Um Daten Geräteübergreifend für den Nutzer bereitstellen zu können, bedarf es dem Backend an einer Datenbank. Dazu wurde eine [MongoDB](https://www.mongodb.com/de-de) verwendet.
Das zugehörige NodeJS Framework ist [Mongoose](https://mongoosejs.com/). Mongoose vereinfacht den Zugriff und die Objektmodellierung in einer MongoDB. 
### Zod
Um Daten in einer MongoDB zu speichern, wird mit Hilfe von Mongoose ein Schema für das Objekt angelegt. Dort werden beispielsweise die Attribute des Objekts defininiert. Die Library [Zod](https://github.com/colinhacks/zod) dient zur Schema validation. In unserem Backend wird Zod als Middleware verwendet, um fehlerhafte und unvollständige JSON Objects aus dem Frontend abzufangen.
### bcrypt
bcryptjs ist eine Library für JavaScript, um Passwörter zu ver- und entschlüsseln. Passwörter werden vor dem Speichern in der Datenbank mit SHA256 verschlüsselt und als Hash-Wert gespeichert. Zur Password validation bei der Anmeldungen werden nicht die Passwörter, sondern die entsprechenden Hash-Werte miteinander verglichen.
### Json Web Token (JWT)
JSon Web Tokens ermöglichen den Austausch von verifizierbaren Claims. Es wird in einer REST-API typischerweise zur An- und Abmeldung verwendet. Dabei werden Access- und Refreshtokens generiert, die den Nutzer zur Anmeldung verifizieren.

### Verfügbare API - Calls
```typescript
app.post('/api/users', validateResource(createUserSchema), createUserHandler); //Registrieren
app.post('/api/sessions', validateResource(createSessionSchema), createUserSessionHandler); //Einloggen
app.get('/api/sessions', requireUser, getUserSessionsHandler); //Aktive Sessions returnen
app.delete('/api/sessions', requireUser, deleteSessionHandler); //Ausloggen
app.post('/api/products', [requireUser, validateResource(createProductSchema)], createProductHandler); //Vertrag anlegen
app.put('/api/products/:productId', [requireUser, validateResource(updateProductSchema)], updateProductHandler); //Vertrag bearbeiten
app.get('/api/products/:productId', validateResource(getProductSchema), getProductHandler); //Vertrag abrufen
app.delete('/api/products/:productId', [requireUser, validateResource(deleteProductSchema)], deleteProductHandler); //Vertrag löschen
app.post('/api/labels', validateResource(createLabelSchema), createLabelHandler); //Label anlegen
app.get('/api/labels', getLabelHandler); //ALLE labels returnen
app.get('/api/productsUser/:userId', validateResource(getProductByIDSchema), getProductByUserIDHandler); //ALLE Verträge eines Users returnen
 app.get('/healthcheck', (req: Request, res: Response) => res.sendStatus(200)); //Check ob Server läuft
```