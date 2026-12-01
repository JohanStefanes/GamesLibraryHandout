# Endpunkte GamesLibrary-Backend

Basis-URL lokal: `http://localhost:8080` (Handout, alles auf einem Port).
Dokumentation: `/swagger-ui.html` (Swagger UI) und `/v3/api-docs` (OpenAPI als JSON), erzeugt von springdoc 3.2.0.

| Methode | Pfad | Zweck | Antworten |
|---|---|---|---|
| GET | `/api/games` | Alle Spiele als Liste abrufen | 200 |
| GET | `/api/games/{id}` | Ein Spiel per ID abrufen | 200, 404 wenn ID unbekannt |
| GET | `/api/games/search?title=…` | Spiele nach Titel suchen (Teilstring, gross/klein egal) | 200 (leere Liste, wenn nichts passt) |
| POST | `/api/games` | Neues Spiel anlegen | 201, 400 bei ungültigem Body |
| PUT | `/api/games/{id}` | Bestehendes Spiel überschreiben | 200, 400, 404 |
| DELETE | `/api/games/{id}` | Spiel löschen | 204, 404 |
| GET | `/api/steam/search?term=…` | Proxy zur Steam-Suche | 200, 500 bei Steam-Fehler |
| GET | `/api/steam/game/{appId}` | Proxy zu Steam-Spieldetails | 200, 500 bei Steam-Fehler |

Validierung beim Anlegen/Ändern (`Game`): `title` darf nicht leer sein, `releaseDate` ist Pflicht und darf nicht in der Zukunft liegen.
Ein 400 liefert `details` mit der Meldung pro Feld, z. B. `"title": "Titel darf nicht leer sein"`.

## Beobachtungen aus Swagger UI

- `GET /api/games/search?title=witcher 3` → 200, genau ein Treffer: «The Witcher 3: Wild Hunt» (id 2).
- In `/v3/api-docs` steht bei `/api/games/{id}` nur die Antwort `200`. Die 404 aus dem
  `GlobalExceptionHandler` erkennt springdoc nicht automatisch; dafür bräuchte es `@ApiResponse`-Annotationen am Controller.
