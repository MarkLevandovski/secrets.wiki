### SECRETS - an application that will store your deepest secrets

Main functionalities:
1. Save secret note
2. Get secret note
3. Get all secret notes
4. Delete secret note

Architecture:
1. DB
* NoSQL

- DB design:
One table with columns: ID, MESSAGE, TIMESTAMP

2. API
* RestTemplate/WebFlux with following endpoints:
- postSecretNote
- getSecretNote
- getAllSecretNotes
- deleteSecretNote

3. UI
* Dashboard page with:
- displayed all secret notes
- add secret note button that saves a new note


