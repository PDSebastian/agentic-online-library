# online-library — contractul API

Contractul dintre `online-library-api`, `online-library-ai` și `online-library-client`. JSON peste tot, erori ca `ProblemDetail`. Forma completă a API-ului: `openapi.yaml`.

## Adresa de bază

| Etapă | API | AI (`/api/assistant/`, `/mcp`) | Keycloak |
|---|---|---|---|
| până la O (api din IDE) | `http://localhost:8070` | `http://localhost:8085` | `http://localhost:8170` |
| de la O (nginx, intrare unică) | `http://localhost:8170` | `http://localhost:8170` | `http://localhost:8170` |

De la O, nginx rutează: `/api/assistant/` și `/mcp` → `online-library-ai`, `/api/` → `online-library-api`, `/realms/` → Keycloak; `/actuator/` → 404. Căile rămân cele de mai jos, nginx nu taie prefixe. Keycloak nu mai e publicat direct, dar emitentul rămâne `http://localhost:8170/realms/online-library` în toate etapele. Clientul își citește adresele din `config.json`.

## Erori

```json
{"status": 409, "title": "Conflict", "detail": "Book with ISBN '9789734612345' already exists"}
```

La 400 de validare apare și `errors`: `{"isbn": "must have exactly 13 digits"}`.

| Cod | Când |
|---|---|
| 400 | corp sau parametri invalizi |
| 401 | fără token sau token invalid (și pe rutele publice, dacă trimiți un token invalid sau expirat) |
| 403 | token valid, fără permisiunea cerută |
| 404 | resursa nu există (sau nu e a ta) |
| 409 | regulă de business încălcată |
| 500 | eroare neașteptată: `ProblemDetail` cu `detail` fix `Unexpected server error`, fără mesajul excepției; cauza se vede în logul serviciului |

## Autentificare

Token Keycloak în `Authorization: Bearer <token>`. API-ul nu are rute de login sau de înregistrare și nu ține parole: membrii se înregistrează singuri pe pagina Keycloak, bibliotecarii îi creează adminul.

| Cine | Cum apare contul | Rol |
|---|---|---|
| membru | se înregistrează singur, pe pagina de înregistrare a Keycloak (de la F3b) | `MEMBER`, dat automat |
| bibliotecar | îl creează adminul, în consola Keycloak sau cu `online-library-ops/create-user.sh` | `LIBRARIAN` (doar acesta: `create-user.sh` scoate rolul implicit `MEMBER`; din consolă îl scoți tu) |

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `GET /api/users/me` | autentificat | — | 200 `UserResponse` / 401 |

```
UserResponse  {id, email, fullName, roles: [string], authorities: [string]}
```

`id` este id-ul contului din Keycloak (`sub`).

Tokenul: RS256, emis de realm-ul `online-library`. API-ul verifică semnătura și `iss`. Folosește `sub`, `email`, `name` și `realm_access.roles`; permisiunile se deduc din rol, în cod. `roles` și `authorities` din `UserResponse` vin doar din rolurile cunoscute (`MEMBER`, `LIBRARIAN`); `offline_access`, `uma_authorization` și `default-roles-online-library` se ignoră. `online-library-ai` validează același token, față de același emitent.

Clienții din realm:

| Client | Tip | Pentru |
|---|---|---|
| `online-library-client` | public, PKCE | clientul web; redirect `http://localhost:5177/*` și `http://localhost:5178/*` (portul Playwright), origini `http://localhost:5177` și `http://localhost:5178` |
| `online-library-cli` | public, parolă directă; poate cere scope-ul `mcp` | curl, Postman, teste, Claude Code |
| `online-library-mcp` | resursa serverului MCP, fără login propriu | poartă rolurile uneltelor (vezi „MCP: autorizare”), din F5 |

Nu există client public pentru aplicații MCP (în model: `online-shop-mcp-client`): fără descoperirea OAuth, nu are cine să-l folosească; tokenul pentru Claude Code se ia cu `online-library-cli`.

```bash
curl -s -d grant_type=password -d client_id=online-library-cli \
  --data-urlencode "username=<email>" --data-urlencode "password=<parola>" \
  http://localhost:8170/realms/online-library/protocol/openid-connect/token | jq -r .access_token
```

Pentru `/mcp` se adaugă `-d scope=mcp`.

| Rol | Permisiuni |
|---|---|
| `MEMBER` | `LOAN_CREATE`, `LOAN_READ_OWN` |
| `LIBRARIAN` | `BOOK_WRITE`, `AUTHOR_WRITE`, `LOAN_READ_ALL`, `LOAN_MANAGE` |

Rolurile nu se moștenesc: bibliotecarul nu împrumută. Un cont creat cu `create-user.sh` are un singur rol; ambele roluri le are doar dacă adminul i le dă.

Înregistrarea se face doar în browser (formularul Keycloak): `http://localhost:8170/realms/online-library/account` → „Sign in” → „Register”. `online-library-client` e public și cere PKCE (S256), deci un login prin cod fără browser nu merge fără `code_challenge`; pentru curl și teste se folosește `online-library-cli` (parolă directă).

## Rută → permisiune → roluri

| Rută | Permisiune | Roluri |
|---|---|---|
| `GET /api/users/me` | autentificat | `MEMBER`, `LIBRARIAN` |
| `GET /api/authors`, `GET /api/authors/{id}` | public | oricine |
| `GET /api/books`, `GET /api/books/{id}` | public | oricine |
| `POST /api/authors`, `PUT /api/authors/{id}`, `DELETE /api/authors/{id}` | `AUTHOR_WRITE` | `LIBRARIAN` |
| `POST /api/books`, `PUT /api/books/{id}`, `DELETE /api/books/{id}` | `BOOK_WRITE` | `LIBRARIAN` |
| `POST /api/loans`, `PATCH /api/loans/{id}/renew` | `LOAN_CREATE` | `MEMBER` |
| `GET /api/loans`, `GET /api/loans/{id}` | `LOAN_READ_OWN` | `MEMBER` |
| `GET /api/admin/loans` | `LOAN_READ_ALL` | `LIBRARIAN` |
| `PATCH /api/admin/loans/{id}/return` | `LOAN_MANAGE` | `LIBRARIAN` |
| `GET /actuator/health/**` | public | oricine (nerutat de nginx) |
| `GET /swagger-ui/**`, `GET /v3/api-docs/**` | public în proiectele de exersat (protejat doar în model) | oricine |
| `POST /api/assistant/index` (`ai`) | `BOOK_WRITE` | `LIBRARIAN` |
| `POST /api/assistant/ask` (`ai`) | autentificat | `MEMBER`, `LIBRARIAN` |
| `POST /mcp` (`ai`) | token cu scope `mcp`; fiecare unealtă cere rolul ei | vezi „MCP: autorizare” |

## Autori

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `GET /api/authors` | public | — | 200 `[AuthorResponse]`, sortați după nume |
| `GET /api/authors/{id}` | public | — | 200 / 404 |
| `POST /api/authors` | `AUTHOR_WRITE` | `{fullName}` | 201 + `Location` / 409 nume duplicat |
| `PUT /api/authors/{id}` | `AUTHOR_WRITE` | `{fullName}` | 200 / 404 / 409 |
| `DELETE /api/authors/{id}` | `AUTHOR_WRITE` | — | 204 / 404 / 409 dacă are cărți |

```
AuthorResponse  {id, fullName}
```

## Cărți

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `GET /api/books` | public | — | 200 `PageResponse<BookResponse>` |
| `GET /api/books/{id}` | public | — | 200 / 404 |
| `POST /api/books` | `BOOK_WRITE` | `BookRequest` | 201 + `Location` / 409 ISBN duplicat / 404 autor |
| `PUT /api/books/{id}` | `BOOK_WRITE` | `BookRequest` | 200 / 404 / 409 |
| `DELETE /api/books/{id}` | `BOOK_WRITE` | — | 204 / 404 / 409 dacă are împrumuturi |

Parametri la listă: `authorId`, `search` (în titlu, fără diferență de majuscule), `page` (implicit 0), `size` (implicit 12, maximum 50), `sort` (`title`, `publishedYear`, `createdAt`; implicit `title`), `direction` (`asc` / `desc`; implicit `asc`).

```
BookRequest      {isbn, title, publishedYear, totalCopies, authorIds: [id]}
BookResponse     {id, isbn, title, publishedYear, totalCopies, availableCopies, createdAt, authors: [AuthorResponse]}
PageResponse<T>  {content: [T], page, size, totalElements, totalPages}
```

`isbn`: exact 13 cifre. `authorIds`: cel puțin unul. `availableCopies` = `totalCopies` − împrumuturile nereturnate.

## Împrumuturi

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `POST /api/loans` | `LOAN_CREATE` | `{bookId}` | 201 + `Location` `LoanResponse` / 400 corp invalid / 404 carte / 409 (vezi mai jos) |
| `GET /api/loans` | `LOAN_READ_OWN` | — | 200 `[LoanResponse]`, cele mai noi primele |
| `GET /api/loans/{id}` | `LOAN_READ_OWN` | — | 200 / 404 dacă nu e al tău |
| `PATCH /api/loans/{id}/renew` | `LOAN_CREATE` | — | 200 / 404 dacă nu e al tău / 409 prelungit deja, întârziat sau returnat |
| `GET /api/admin/loans` | `LOAN_READ_ALL` | — | 200 `PageResponse<LoanResponse>` (`page`, `size`, `status`) |
| `PATCH /api/admin/loans/{id}/return` | `LOAN_MANAGE` | — | 200 / 404 / 409 returnat deja |

```
LoanResponse  {id, status, borrowedAt, dueDate, returnedAt, renewed, daysLate, fine, memberEmail, memberName, bookId, bookTitle}
```

`POST /api/loans` rulează într-o tranzacție cu blocare pessimistă pe rândul cărții; două cereri simultane pe ultimul exemplar: una 201, una 409. 409 dacă: nu e niciun exemplar liber; membrul are 3 împrumuturi nereturnate; membrul are un împrumut întârziat; membrul are deja cartea.

Termene: împrumut pe 14 zile; o singură prelungire, cu încă 14 zile. Penalizare: 2.00 lei pe zi de întârziere.

`status` se calculează: `RETURNED` dacă are `returnedAt`, altfel `OVERDUE` dacă azi e după `dueDate`, altfel `ACTIVE`. Datele (`borrowedAt`, `dueDate`, `returnedAt`) sunt zile, fără oră: `2026-12-01`.

## Asistent (`online-library-ai`)

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `POST /api/assistant/ask` | autentificat (același token) | `{question}` | 200 `{answer, sources: [{title, excerpt}]}` / 400 / 503 fără `ANTHROPIC_API_KEY` |
| `POST /api/assistant/index` | `BOOK_WRITE` | — | 200 `{documents, chunks}` |

Serverul MCP: `POST /mcp` (Streamable HTTP), vezi „MCP: autorizare”.

## MCP: autorizare

`/mcp` primește doar tokenuri din realm cu audiența `online-library-mcp`, adică cerute cu scope-ul `mcp` (îl poate cere `online-library-cli`; un token obișnuit are `aud: account` și e refuzat cu 401). Fiecare unealtă cere o permisiune proprie, care este un rol de client al `online-library-mcp`; rolurile apar în token la `resource_access.online-library-mcp.roles`, iar `online-library-ai` le transformă în autorități `MCP_<rol>`.

| Unealtă | Permisiune (rol de client) | Autoritate | Implicit | Cheamă în API |
|---|---|---|---|---|
| `search_books` | `books.search` | `MCP_books.search` | `MEMBER`, `LIBRARIAN` | `GET /api/books` (`search`, `authorId`) |
| `get_book` | `books.read` | `MCP_books.read` | `MEMBER`, `LIBRARIAN` | `GET /api/books/{id}` |
| `list_my_loans` | `loans.list-own` | `MCP_loans.list-own` | doar `MEMBER` | `GET /api/loans` |
| `get_loan` | `loans.read-own` | `MCP_loans.read-own` | doar `MEMBER` | `GET /api/loans/{id}` |
| `list_overdue_loans` | `loans.list-overdue` | `MCP_loans.list-overdue` | doar `LIBRARIAN` | `GET /api/admin/loans?status=OVERDUE&size=50` |

`MEMBER` și `LIBRARIAN` sunt roluri compuse peste aceste roluri de client; nu se schimbă cod ca să dai sau să iei o unealtă, ci rolurile din consola Keycloak (Realm roles → rolul → Associated roles → clientul `online-library-mcp`; sau Users → Role mapping). Schimbarea se vede la tokenul următor (15 minute).

Comportament:

- fără token sau cu token fără audiența `online-library-mcp`: 401, cu `WWW-Authenticate: Bearer`;
- `tools/list` arată doar uneltele permise: `MEMBER` 4 (`search_books`, `get_book`, `list_my_loans`, `get_loan`), `LIBRARIAN` 3 (`search_books`, `get_book`, `list_overdue_loans`);
- unealtă chemată fără permisiune (inclusiv una ascunsă din listă): rezultat MCP cu `isError: true` și textul `Access denied: missing permission <rol>`, nu o listă goală;
- argumentele necunoscute sunt refuzate, nu ignorate: `search_books {"query":"monitor"}` → `isError: true` cu un mesaj care numește argumentul (parametrul corect e `search`);
- uneltele trimit mai departe tokenul apelantului către `api`, care aplică regulile lui: `list_my_loans` vede doar împrumuturile membrului din token; `list_overdue_loans` merge pe ruta bibliotecarului. Tokenul cu scope-ul `mcp` e acceptat și de `api`;
- erorile de protocol (sesiune lipsă 400, sesiune necunoscută 404) sunt obiecte JSON-RPC `{code, message}`, fără stack trace.
