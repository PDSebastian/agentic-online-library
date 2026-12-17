# online-library — contractul API

Contractul dintre `online-library-api`, `online-library-ai` și `online-library-client`. JSON peste tot, erori ca `ProblemDetail`. Forma completă a API-ului: `openapi.yaml`.

## Adresa de bază

| Etapă | API | AI (`/api/assistant/`, `/mcp`) |
|---|---|---|
| până la O (api din IDE) | `http://localhost:8070` | `http://localhost:8085` |
| de la O (nginx, intrare unică) | `http://localhost:8170` | `http://localhost:8170` |

De la O, nginx rutează: `/api/assistant/` și `/mcp` → `online-library-ai`, `/api/` → `online-library-api`; `/actuator/` → 404. Căile rămân cele de mai jos, nginx nu taie prefixe. Clientul își citește adresele din `config.json`.

## Erori

```json
{"status": 409, "title": "Conflict", "detail": "Book with ISBN '9789734612345' already exists"}
```

La 400 de validare apare și `errors`: `{"isbn": "must have exactly 13 digits"}`.

| Cod | Când |
|---|---|
| 400 | corp sau parametri invalizi |
| 401 | rută protejată fără token sau cu token invalid / expirat; login greșit (pe rutele publice un token invalid se ignoră) |
| 403 | token valid, fără permisiunea cerută |
| 404 | resursa nu există (sau nu e a ta) |
| 409 | regulă de business încălcată |
| 500 | eroare neașteptată: `ProblemDetail` cu `detail` fix `Unexpected server error`, fără mesajul excepției; cauza se vede în logul serviciului |

## Autentificare

Conturile stau în API, în tabela `users` (de la F3a). Tokenul îl emite API-ul la login și se trimite în `Authorization: Bearer <token>`.

| Cine | Cum apare contul | Rol |
|---|---|---|
| membru | se înregistrează singur, `POST /api/auth/register` | `MEMBER`, mereu (cererea nu are câmp de rol) |
| bibliotecar | creat la pornirea API-ului din `ADMIN_EMAIL` / `ADMIN_PASSWORD`, dacă emailul nu există | `LIBRARIAN` |

| Rută | Acces | Corp | Răspuns |
|---|---|---|---|
| `POST /api/auth/register` | public | `RegisterRequest` | 201 `UserResponse` / 400 / 409 |
| `POST /api/auth/login` | public | `LoginRequest` | 200 `TokenResponse` / 400 / 401 |
| `GET /api/users/me` | autentificat | — | 200 `UserResponse` / 401 |

```
RegisterRequest {email, password (min. 8), fullName}
LoginRequest    {email, password}
TokenResponse   {accessToken, tokenType: "Bearer", expiresIn: 900}
UserResponse    {id, email, fullName, roles: [string], authorities: [string]}
```

- `id` este id-ul din `users` (același cu `sub` din token); `roles` = `["<rolul contului>"]`, `authorities` = permisiunile rolului.
- Email folosit → 409 `Email '…' is already registered`. Email inexistent și parolă greșită → același 401, `Invalid email or password`.
- Tokenul: HS256, semnat cu `JWT_SECRET`, valabil 15 minute. Claim-uri: `sub` (id-ul contului), `email`, `name`, `role`, `permissions`. Permisiunile se deduc din rol la login și se citesc din `permissions` la fiecare cerere.

```bash
curl -s -X POST http://localhost:8070/api/auth/login -H 'Content-Type: application/json' \
  -d '{"email":"<email>","password":"<parola>"}' | jq -r .accessToken
```

| Rol | Permisiuni |
|---|---|
| `MEMBER` | `LOAN_CREATE`, `LOAN_READ_OWN` |
| `LIBRARIAN` | `BOOK_WRITE`, `AUTHOR_WRITE`, `LOAN_READ_ALL`, `LOAN_MANAGE` |

Rolurile nu se moștenesc: bibliotecarul nu împrumută.

Secțiunile despre `online-library-ai` și MCP sunt încă scrise pe Keycloak; se adaptează la conturile din API când ajungi la ele (F5, F6).

## Rută → permisiune → roluri

| Rută | Permisiune | Roluri |
|---|---|---|
| `POST /api/auth/register`, `POST /api/auth/login` | public | oricine |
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
