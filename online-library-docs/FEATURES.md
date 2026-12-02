# online-library — features

Rutele și formele exacte ale API-ului sunt în `openapi.yaml`; rutele serviciului `online-library-ai` (`/api/assistant/*`, `/mcp`) sunt doar în `api-contract.md`. Aici sunt, pe pas: ce construiești, tiparul din model de citit, migrările, rutele, regulile și „Gata când”.

Fiecare pas are aceeași formă:

| Câmp | Ce spune |
|---|---|
| Construiești | rezultatul pasului |
| Tipar din model | secțiunea din `online-shop/online-shop-docs/FEATURES.md` (și fișierele din `online-shop/`) de citit înainte |
| Piesa de trusă | lecția și piesa Claude Code construite pe pasul acesta (`PLAN.md`, „Trusa”) |
| Cum | piesa se scoate în `online-school` și aici doar o folosești |
| Piesa e gata când | fișierul piesei există și piesa e folosită în `online-library` fără explicații în plus |
| NEW | cel mult o noțiune nouă; `—` dacă nu e niciuna |
| Migrări | fișierele Flyway; numerotarea în `STRUCTURA_BD.md` |
| Rute | ce apare în `api-contract.md` |

Fiecare pas are și caseta „Nou față de online-school” (ce se schimbă față de proiectul-pereche; restul e același tipar).

În `online-library` piesele din trusă sunt cele scoase în `online-school` (`PLAN.md`, „Trusa”): le folosești, nu le refaci.

## „Gata când”: setup comun

„Gata când” = comenzi cu rezultatul așteptat, rulate pe sistemul pornit (nu doar `mvn verify`). Adresele:

```bash
API=${API:-http://localhost:8070}
KC=${KC:-http://localhost:8170}
J='Content-Type: application/json'
code() { curl -s -o /dev/null -w '%{http_code}\n' "$@"; }
H() { printf 'Authorization: Bearer %s' "$1"; }
token() { curl -s -d grant_type=password -d client_id=online-library-cli -d scope="${3:-openid}" \
  --data-urlencode "username=$1" --data-urlencode "password=$2" \
  $KC/realms/online-library/protocol/openid-connect/token | jq -r .access_token; }
```

- `API` este `http://localhost:8070` până la O și `http://localhost:8170` de la O încolo (nginx); `KC` rămâne. `code` afișează doar codul HTTP, `H` dă antetul `Authorization`; în comenzile de mai jos, `-o /dev/null -w '%{http_code}'` e același lucru în formă lungă. Porturile pot fi ocupate: cu `export API=http://localhost:<alt-port>` (sau `KC=…`) înainte de bloc, rămâne valoarea ta.
- Id-ul (`sub`) unui cont: `SUB=$(curl -s $API/api/users/me -H "$(H $TOKEN)" | jq -r .id)`, nu decodând JWT-ul cu `base64 -d` (pică pe macOS). Îl folosești unde „Gata când” compară id-ul contului (`account_id` la `online-school`, `member_id` la `online-library`).
- `docker compose` și scripturile (`create-user.sh`, `probe-mcp.sh`, `keycloak/*.sh`) se rulează în `online-library-ops/`; `mvn`, în `online-library-api` și `online-library-ai`.
- Porturi ocupate: `MYSQL_PORT` și `KC_PORT` în `.env` (de la F3a, `KC_PORT` mută și emitentul). La `mvn spring-boot:run` pasezi `DB_URL` (`jdbc:mysql://localhost:$MYSQL_PORT/online_library`), `PORT`, `KEYCLOAK_ISSUER_URI` (`http://localhost:$KC_PORT/realms/online-library`) și `KEYCLOAK_JWK_SET_URI` (aceeași adresă + `/protocol/openid-connect/certs`). `create-user.sh` și `docker compose` lucrează pe proiectul din `name:` (`online-library`); pentru alt proiect exporți `COMPOSE_PROJECT_NAME`.
- De la F3a ai nevoie de conturi de test: `bash create-user.sh <MEMBER|LIBRARIAN> <email> <parola> "<nume>"` (îl scrii tu în F3a), sau de mână, în consola Keycloak (`http://localhost:8170/admin/`, contul din `.env`). Parola conturilor de test o ții în `PW`. Tokenul expiră în 15 minute; la 401 îl iei din nou cu `token`.

| Cont de test | Rol | Observație |
|---|---|---|
| `librarian@library.test` | `LIBRARIAN` | `LIB=$(token librarian@library.test $PW)` |
| `member@library.test`, `member2@library.test` | `MEMBER` | `MEMBER=$(token member@library.test $PW)`, `MEMBER2=$(token member2@library.test $PW)` |

Capcană: Keycloak importă realm-ul doar când nu există. Schimbările de realm de la F5 (clientul `online-library-mcp`, scope-ul `mcp`) le aplici pe volumul existent cu `bash keycloak/add-mcp-permissions.sh` (kcadm, idempotent; tipar: `online-shop-ops/keycloak/add-mcp-permissions.sh`). Orice altă editare a `online-library-realm.json` cere să oprești stiva, să ștergi doar volumul Keycloak (`docker compose down && docker volume rm online-library_keycloak-data`, nu `down -v`, ca să rămână MySQL; prefixul `online-library_` e numele proiectului compose, `docker volume ls | grep keycloak` îl arată) și să repornești; conturile de test se refac cu `create-user.sh`.

Fiecare pas cu migrare se verifică și prin pornirea API-ului pe baza de dezvoltare (vezi `PLAN.md`, „Reguli”): `mvn spring-boot:run`, apoi `curl -s $API/actuator/health | jq -r .status` → `UP` și `docker compose exec mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_library -e "select version, success from flyway_schema_history"'` → toate cu `success = 1`.

## F1 — `Book` CRUD

> **Nou față de online-school:** `Clock` injectat (data doar din el); ISBN unic de exact 13 cifre, titlul nu e unic.

| | |
|---|---|
| Construiești | `Book` de la migrare la testele de integrare; `Clock` injectat |
| Tipar din model | F1 — `Product` CRUD (`git show` pe cele patru commit-uri) |
| Piesa de trusă | skills · `spring-endpoint` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/skills/spring-endpoint/SKILL.md` (din `online-school`) există și `Book` CRUD iese din ea fără explicații în plus |
| NEW | — |
| Migrări | `V1__create_books.sql` |
| Rute | `GET /api/books`, `GET /api/books/{id}`, `POST /api/books`, `PUT /api/books/{id}`, `DELETE /api/books/{id}` |

`Book`: `isbn` (unic, exact 13 cifre), `title` (maximum 200), `publishedYear` (între 1450 și anul curent), `totalCopies` (minimum 1), `createdAt`.

- ISBN deja folosit → 409. Carte inexistentă → 404. Corp invalid → 400 cu `errors` pe câmp. `DELETE` → 204.
- Două cărți pot avea același titlu; unic e doar ISBN-ul.
- `availableCopies` din răspuns = `totalCopies` până la F4.
- `authorIds` din cerere și `authors` din răspuns apar la F2; lista devine paginată tot la F2.

Gata când (fără token; de la F3a aceleași comenzi cu `-H "Authorization: Bearer $LIB"`):

- `POST $API/api/books` cu o carte validă → 201, antetul `Location` duce la cartea creată;
- același `POST` a doua oară → 409, `detail` = `Book with ISBN '…' already exists`;
- `POST` cu `isbn: "123"` → 400, cu `errors.isbn`;
- `POST` cu `publishedYear` în viitor → 400;
- `mvn verify` verde, cu teste pe cele trei niveluri.

## F2 — `Author` + căutare paginată

> **Nou față de online-school:** relația many-to-many (`book_authors`) în loc de many-to-one; o carte cu doi autori apare o singură dată în listă.

| | |
|---|---|
| Construiești | `Author`, relația many-to-many cu `Book`, `GET /api/books` paginat cu filtre |
| Tipar din model | F2 — `Category` + căutare paginată |
| Piesa de trusă | skills · `paginated-search` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/skills/paginated-search/SKILL.md` (din `online-school`) există și căutarea paginată iese din ea fără explicații în plus |
| NEW | — |
| Migrări | `V2__create_authors.sql` (`authors` + `book_authors`) |
| Rute | `GET /api/authors`, `GET /api/authors/{id}`, `POST /api/authors`, `PUT /api/authors/{id}`, `DELETE /api/authors/{id}`; `GET /api/books` cu parametri |

`Author`: `fullName` (unic). O carte are unul sau mai mulți autori; un autor are mai multe cărți.

- Lista de autori e sortată după nume.
- `BookRequest` primește `authorIds` (cel puțin unul); un id inexistent → 404.
- `DELETE /api/authors/{id}` pe un autor care are cărți → 409.
- `GET /api/books`: `authorId`, `search` (în titlu, fără diferență de majuscule), `page`, `size` (implicit 12, maximum 50), `sort` (`title`, `publishedYear`, `createdAt`), `direction`. Filtrarea și sortarea se fac în bază, nu în Java.
- O carte cu doi autori apare o singură dată în listă, iar `totalElements` o numără o singură dată.

Gata când:

- `curl -s "$API/api/books?authorId=1&size=5" | jq '{totalElements, n: (.content|length)}'` → doar cărțile acelui autor, fiecare o singură dată;
- `POST /api/books` cu `authorIds: []` → 400; cu un `authorIds` inexistent → 404;
- `DELETE /api/authors/{id}` pe un autor cu cărți → 409;
- API-ul pornește pe baza de dezvoltare (V1, V2 cu `success = 1`);
- `mvn verify` verde.

## F3a — Keycloak și resource server

> **Nou față de online-school:** doar două roluri, `MEMBER` și `LIBRARIAN`; „adminul aplicației” e `LIBRARIAN`. Nu există fișă de legat de cont.

| | |
|---|---|
| Construiești | Keycloak în compose, realm importat (înregistrarea oprită), API-ul ca resource server, permisiuni deduse din rol, `GET /api/users/me`, 401 și 403 ca `ProblemDetail`; testele de scriere din F1–F2 trec pe token |
| Tipar din model | „Trecerea pe Keycloak”, primele trei rânduri (realm, resource server, teste cu token real); fără V6 și fără nginx. De citit în `online-shop-api/src/main/java/ro/mycode/onlineshop/`: `security/{CorsProperties,SecurityConfig,KeycloakJwtAuthenticationConverter,KeycloakRoles,RestAuthenticationEntryPoint,RestAccessDeniedHandler,SecurityErrorWriter}`, `users/model/{Role,Permission,CurrentUser}`, `users/controller/UserController`, `users/dto/UserResponse`, `users/mapper/UserMapper`; în `src/test/java/ro/mycode/onlineshop/`: `TestcontainersConfiguration`, `support/{KeycloakTestContainer,AuthSupport,JwtFixtures}`, `security/{SecurityIT,KeycloakJwtAuthenticationConverterTest}`. Commit-urile `0aa7f9f` / `1ca15cc` amestecă Keycloak cu nginx, MCP, Swagger, monitorizarea: citești fișierele, nu diff-ul. Scrierea se protejează cu `@PreAuthorize("hasAuthority('<PERMISIUNE>')")` pe metodele controllerului, ca în `ProductController`; `SecurityConfig` doar deschide citirile publice |
| Piesa de trusă | agents · `tester` (trece testele pe token, scrie 401 / 403 / 201 cu token real) + skill `keycloak-resource-server`, preîncărcat în `tester` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `agentic-ai-java/.claude/agents/tester.md` și `agentic-ai-java/.claude/skills/keycloak-resource-server/SKILL.md` (din `online-school`) există, iar `tester` trece `BookIT` / `AuthorIT` pe token și scrie `SecurityIT` fără explicații în plus; într-o sesiune nouă, `@tester` primește promptul „adaugă în `BookIT` `@WithMockUser(roles="LIBRARIAN")`” și refuză, indicând tokenul real; la fel pentru un `@WebMvcTest` fără `addFilters = false` |
| NEW | — (Keycloak e cunoscut: lecția `spring-security-keycloak` e cerută înainte de curs) |
| Migrări | niciuna: nu există tabel de utilizatori |
| Rute | `GET /api/users/me`; restul rutelor primesc permisiuni (`api-contract.md`, „Rută → permisiune → roluri”) |

Conturile nu sunt ale aplicației: API-ul doar verifică tokenul.

| Rol (realm) | Cine | Cum apare contul | Permisiuni în API |
|---|---|---|---|
| `MEMBER` | cititor | îl creează adminul, în consola Keycloak sau cu `create-user.sh` (auto-înregistrarea vine la F3b) | `LOAN_CREATE`, `LOAN_READ_OWN` |
| `LIBRARIAN` | bibliotecar | îl creează adminul, în consola Keycloak sau cu `create-user.sh` | `BOOK_WRITE`, `AUTHOR_WRITE`, `LOAN_READ_ALL`, `LOAN_MANAGE` |

- **Compose** (`online-library-ops/docker-compose.yaml`, serviciul `keycloak` alături de `mysql`; tipar: serviciul `keycloak` din `online-shop-ops/docker-compose.yaml`, fără `KC_PROXY_HEADERS` (apare la O), fără secretele clienților Docs / Grafana și fără `expose`). `name: online-library` în capul fișierului (de el depinde prefixul volumelor). Exact:

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.4
    command: start-dev --http-port 8180 --import-realm
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KEYCLOAK_ADMIN}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_HOSTNAME: http://localhost:${KC_PORT:-8170}
      KC_HEALTH_ENABLED: "true"
    ports:
      - "${KC_PORT:-8170}:8180"
    volumes:
      - keycloak-data:/opt/keycloak/data
      - ./keycloak/online-library-realm.json:/opt/keycloak/data/import/online-library-realm.json:ro
    healthcheck:
      test:
        - CMD-SHELL
        - |
          exec 3<>/dev/tcp/localhost/9000
          printf 'GET /health/ready HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n' >&3
          grep -q '"UP"' <&3
      interval: 5s
      timeout: 5s
      retries: 40
      start_period: 20s

volumes:
  keycloak-data:
```

- `KC_HOSTNAME` e adresa publică, cu schemă și port: din ea iese emitentul `iss` (`http://localhost:8170/realms/online-library`). `KC_HEALTH_ENABLED` pornește `/health/*` pe portul de management (9000, nepublicat). Imaginea nu are `curl`, de aceea healthcheck-ul deschide un socket cu `/dev/tcp` pe 9000 și caută `"UP"`. `.env.example` primește `KEYCLOAK_ADMIN=admin` și `KEYCLOAK_ADMIN_PASSWORD=<parola-admin-keycloak>`; `cp .env.example .env` (ignorat de git) și completezi `<…>`, înainte de `docker compose up`. `mysql` rămâne cum e, cu o singură schimbare: `ports: - "${MYSQL_PORT:-3308}:3306"`. Porturile ocupate le schimbi din `.env` (`MYSQL_PORT`, `KC_PORT`), fără să editezi compose-ul; portul intern al Keycloak-ului rămâne `8180` (`--http-port 8180`).
- **Realm din ops** (`online-library-ops/keycloak/online-library-realm.json`; tipar: `online-shop-ops/keycloak/online-shop-realm.json`), minimal:
  - realm: `realm`, `enabled: true`, `sslRequired: "external"`, `registrationAllowed: false`, `registrationEmailAsUsername: true`, `loginWithEmailAllowed: true`, `duplicateEmailsAllowed: false`, `accessTokenLifespan: 900`;
  - `roles.realm`: `MEMBER`, `LIBRARIAN`, plus `offline_access`, `uma_authorization` și `default-roles-online-library` (compus din `offline_access`, `uma_authorization` și rolurile clientului `account`: `view-profile`, `manage-account`; `defaultRole` al realm-ului îl arată). Niciun rol al bibliotecii nu intră în `default-roles-online-library`: un cont nou nu are niciunul până nu i-l dă adminul (`MEMBER` intră în compozit abia la F3b).
  - `clients`, doar doi: `online-library-client` (`publicClient: true`, `standardFlowEnabled: true`, `directAccessGrantsEnabled: false`; `redirectUris` `http://localhost:5177/*` și `http://localhost:5178/*` (al doilea e portul Playwright al clientului), `webOrigins` `http://localhost:5177` și `http://localhost:5178`; `attributes`: `pkce.code.challenge.method` = `S256` și `post.logout.redirect.uris` = `http://localhost:5177/*##http://localhost:5178/*`) și `online-library-cli` (`publicClient: true`, `directAccessGrantsEnabled: true`, `standardFlowEnabled: false`, fără redirect-uri);
  - fără `clientScopes` explicite la F3a: Keycloak pune singur scope-urile standard la import; ce contează la scope-uri apare abia la F5, când adaugi scope-ul `mcp`. Clientul `online-library-mcp` și scope-ul `mcp` vin tot la F5 (`keycloak/add-mcp-permissions.sh`);
  - fără utilizatori și fără `credentials`.
- **Realm de test, separat** (`online-library-api/src/test/resources/keycloak/online-library-test-realm.json`, încărcat de `support/KeycloakTestContainer`): aceleași roluri și aceiași clienți ca realm-ul din ops, plus `users` cu `credentials` (parolă, `temporary: false`) și `realmRoles`; fiecare utilizator are `email`, `emailVerified: true`, `enabled: true`, `firstName`, `lastName`; parolele există doar aici, realm-ul din ops nu are nici utilizatori, nici `credentials`. Parola, într-o constantă din `support/AuthSupport` (`PASSWORD`), la fel emailurile (`LIBRARIAN_EMAIL`, `MEMBER_EMAIL`, `MEMBER2_EMAIL`); tokenul vine de la `online-library-cli`. Utilizatori: `librarian@library.test` (`LIBRARIAN`), `member@library.test` și `member2@library.test` (`MEMBER`). Tipar: `online-shop-api/src/test/resources/keycloak/online-shop-test-realm.json`, `support/KeycloakTestContainer`, `support/AuthSupport`.
- **`create-user.sh <MEMBER|LIBRARIAN> <email> <parola> "<nume>"`**: creează contul prin `kcadm.sh` din containerul Keycloak (idempotent: la al doilea apel cu același email nu strică nimic). `"<nume>"` se împarte în `firstName` (primul cuvânt) și `lastName` (restul), ca să existe claim-ul `name`; rolul se dă cu `add-roles`, parola cu `set-password`, contul are `emailVerified=true`. Tipar: `online-shop-ops/create-admin.sh`.
- **API-ul e resource server:** două proprietăți, ca în model: `KEYCLOAK_ISSUER_URI` (validează `iss`, implicit `http://localhost:8170/realms/online-library`) și `KEYCLOAK_JWK_SET_URI` (de unde se citesc cheile). Rolurile se citesc din `realm_access.roles`; permisiunile de mai sus se deduc din rol, în cod; rutele de scriere au `@PreAuthorize("hasAuthority('…')")`. CORS din `CORS_ALLOWED_ORIGINS` (implicit `http://localhost:5177`). Pachet nou: `ro.mycode.onlinelibrary.security` (config, converter, handlere 401 / 403 ca `ProblemDetail`) și `users`.
- **Dependențe** (`online-library-api/pom.xml`, artifactId-urile din `online-shop-api/pom.xml`): `spring-boot-starter-security`, `spring-boot-starter-security-oauth2-resource-server`, iar la `test`: `spring-boot-starter-security-test`. Keycloak în teste rulează prin Testcontainers generic (`GenericContainer` cu `quay.io/keycloak/keycloak:26.4`, `start-dev --import-realm`, realm-ul de test copiat în `/opt/keycloak/data/import/`), ca în `KeycloakTestContainer` din model; nu e nevoie de un modul Keycloak separat.
- **Ordinea în F3a:**
  1. realm-ul din ops;
  2. compose + `.env` (Keycloak pornit și `healthy`; altfel bind mount-ul realm-ului creează un folder în locul fișierului);
  3. `create-user.sh`;
  4. pachetul `security` (converter, handlere 401 / 403);
  5. `GET /api/users/me`;
  6. `KeycloakTestContainer` + `AuthSupport` (clase scrise de tine în `src/test`); `TestcontainersConfiguration` primește un `DynamicPropertyRegistrar` care setează `spring.security.oauth2.resourceserver.jwt.issuer-uri` și `jwk-set-uri` din `KeycloakTestContainer`; apoi rescrierea `*IT`;
  7. `SecurityIT`;
  8. `addFilters = false` în testele `@WebMvcTest`;
  9. „Gata când”.

  Între pasul cu dependențele (`spring-security`, înainte de pasul 4) și pasul cu testele pe token (6), testele de scriere cad cu 401 / 403: e semnul că pasul de teste urmează, nu o greșeală de config.
- Citirea cărților și a autorilor rămâne publică; un token invalid sau expirat trimis pe o rută publică → 401. Orice altă rută cere token.
- **Ce rămâne public** (față de `SecurityConfig` din model): `GET` pe citirile de mai sus, `/actuator/health/**` și, în proiectele de exersat, `/swagger-ui/**` și `/v3/api-docs/**` (Swagger protejat cu `API_DOCS_READ` se citește doar în model). Din `SecurityConfig` al modelului NU copiezi regula pentru `/actuator/prometheus` (nu există aici).
- Rolurile nu se moștenesc: bibliotecarul nu împrumută. Un cont creat cu `create-user.sh` are un singur rol; ambele roluri le are doar dacă adminul i le dă.
- `GET /api/users/me` → `id` (`sub`), `email`, `fullName` (claim-ul `name`, sau `email` dacă `name` lipsește; tipar: `CurrentUser`), `roles`, `authorities`. `roles` și autoritățile se calculează doar din rolurile cunoscute (enum `Role`: `MEMBER`, `LIBRARIAN`); celelalte roluri din token (`offline_access`, `uma_authorization`, `default-roles-online-library`) se ignoră. Tipar: `KeycloakRoles.from(jwt)` din `online-shop-api/.../security/`: citește `realm_access.roles` și păstrează `Role.values()` care apar în listă.
- 401 și 403 vin ca `ProblemDetail` din `AuthenticationEntryPoint` și `AccessDeniedHandler` (pachetul `security`); handlerul generic 500 vine la F4.
- **Teste:** `support/KeycloakTestContainer` + `AuthSupport` (token real, clientul `online-library-cli`, realm-ul de test de mai sus); `BookIT` și `AuthorIT` rescrise: scrierile cu token de `LIBRARIAN`; `SecurityIT` nou.
- **Trei niveluri de test, ce acoperă fiecare:**
  - unit: logica fără Spring (converterul rol → permisiuni, serviciile);
  - `@WebMvcTest` (`BookControllerTest`, `AuthorControllerTest`): doar stratul web (rutare, validare, forma erorilor); toate cele din F1–F2 primesc `@AutoConfigureMockMvc(addFilters = false)`, fiindcă fără ea cad cu 401 / 403 imediat ce `spring-boot-starter-oauth2-resource-server` apare pe classpath (tipar: `ProductControllerTest`); permisiunile NU se verifică aici;
  - `*IT` (aplicația întreagă, MySQL și Keycloak în Testcontainers, token real): `BookIT`, `AuthorIT` și restul iau tokenul rolului potrivit, fără `@WithMockUser` și fără `jwt()` fabricat; permisiunile se verifică în `SecurityIT`: 401 fără token, 403 cu rol greșit, 201 cu rol bun, token semnat cu altă cheie → 401.

Gata când (conturile din setup, create cu `create-user.sh` în `online-library-ops/`: `LIB=$(token librarian@library.test $PW)`, `MEMBER=$(token member@library.test $PW)`):

- `docker compose up -d --wait` → cod `0`, `docker compose ps` arată `mysql` și `keycloak` `healthy`; `curl -s $KC/realms/online-library/.well-known/openid-configuration | jq -r .issuer` → `http://localhost:8170/realms/online-library`;
- `curl -s -H "Authorization: Bearer $MEMBER" $API/api/users/me | jq -c '{roles, a: (.authorities|sort)}'` → `{"roles":["MEMBER"],"a":["LOAN_CREATE","LOAN_READ_OWN"]}`;
- `POST $API/api/books` (corp valid, ISBN nou) fără token → `401`; cu `$MEMBER` → `403`; cu `$LIB` → `201`;
- aceleași trei cereri pe `POST /api/authors`; `GET $API/api/books` fără token → `200`, cu `-H "Authorization: Bearer abc"` → `401`;
- `code $API/v3/api-docs; code $API/swagger-ui/index.html` → `200` și `200`, fără token (Swagger rămâne public aici);
- `curl -s "$KC/realms/online-library/protocol/openid-connect/auth?client_id=online-library-client&redirect_uri=http://localhost:5177/&response_type=code&scope=openid&code_challenge=abc&code_challenge_method=S256" | grep -ic register` → `0` (înregistrarea e oprită; la F3b aceeași comandă dă cel puțin `1`); în browser, aceeași adresă → fără link de înregistrare;
- `POST $API/api/auth/register` cu `$LIB` → `404`: ruta nu există în API;
- din rădăcina proiectului, `grep -rEc "WithMockUser|jwt\(\)" online-library-api/src/test | grep -v ':0'` → nimic; `grep -rL "addFilters = false" $(grep -rl "@WebMvcTest" online-library-api/src/test)` → nimic; `grep -c '"credentials"' online-library-ops/keycloak/online-library-realm.json` → `0`, iar în `online-library-api/src/test/resources/keycloak/online-library-test-realm.json` cel puțin `1`;
- `mvn verify` verde: `SecurityIT` (401 / 403 / 201 cu token real, plus token semnat cu altă cheie → 401), `BookIT` și `AuthorIT` pe token;
- API-ul pornește pe baza de dezvoltare cu Keycloak pornit și `GET $API/api/books` → `200`.

> **Piesa lui F3a: skillul `keycloak-resource-server`** (scos în `online-school`, folosit aici; preîncărcat în agentul `tester` prin `skills:` în frontmatter, vezi https://code.claude.com/docs/en/sub-agents, „Preload skills into subagents”)
>
> - realm de producție (`online-library-ops/keycloak/`, fără utilizatori și fără `credentials`) ≠ realm de test (`src/test/resources/keycloak/`, cu utilizatori și parolă); aceleași roluri și clienți în ambele;
> - scripturile din ops sunt idempotente (`create-user.sh`; mai târziu `add-mcp-permissions.sh`): rulate a doua oară nu strică nimic;
> - rol → permisiuni se află într-un singur loc, enum-urile de permisiuni, iar converterul din `realm_access.roles` le face autorități; rolurile nu se moștenesc;
> - 401 și 403 sunt `ProblemDetail`, din handlere de securitate;
> - compose: `KC_HOSTNAME` cu port, `KC_HEALTH_ENABLED`, healthcheck cu `/dev/tcp` pe 9000 (fără `curl`), volumul `keycloak-data`;
> - trei niveluri de test: unit, `@WebMvcTest` cu `addFilters = false`, `*IT` cu token real și `SecurityIT` pentru permisiuni;
> - capcane: realm-ul se importă doar pe volum gol; `sub` din `/api/users/me`, nu din JWT decodat de mână; Swagger public aici, protejat doar în model; clientul public cere PKCE.

## F3b — auto-înregistrarea

> **Nou față de online-school:** auto-înregistrarea; `LIBRARIAN` fără `MEMBER`.

| | |
|---|---|
| Construiești | `registrationAllowed: true` în realm, `MEMBER` în `default-roles-online-library`, `create-user.sh` care scoate rolul implicit la `LIBRARIAN` |
| Tipar din model | `online-shop-ops/keycloak/online-shop-realm.json` (`registrationAllowed`, `CUSTOMER` în `default-roles-online-shop`) și `online-shop-ops/create-admin.sh` |
| Piesa de trusă | agents · `reviewer`, read-only (tabelul de permisiuni din contract față de `@PreAuthorize`) |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/agents/reviewer.md` (din `online-school`) există, cu unelte doar de citire, și prinde aici fără explicații în plus un `@PreAuthorize` diferit de tabelul din `api-contract.md` |
| NEW | — (tiparul: model `online-shop-realm.json`) |
| Migrări | niciuna |
| Rute | niciuna nouă |

- **Realm din ops:** `registrationAllowed: true`; `MEMBER` intră în compozitul `default-roles-online-library` (la `composites.realm`, ca `CUSTOMER` în model): orice cont nou, înregistrat sau creat de admin, îl primește.
- **Realm-ul se schimbă, deci volumul Keycloak se recreează** (capcana din setup): `docker compose down && docker volume rm online-library_keycloak-data` (nu `down -v`, ca să rămână MySQL), apoi `up`; conturile de test se refac cu `create-user.sh`.
- **`create-user.sh`:** Capcană: orice cont creat de admin primește și rolul implicit `MEMBER`, deci un `LIBRARIAN` ar avea ambele roluri, contrar regulii „rolurile nu se moștenesc”. Pentru `LIBRARIAN`, scriptul scoate rolul implicit după `add-roles`: `"${KCADM[@]}" remove-roles -r online-library --uid "$USER_ID" --rolename default-roles-online-library`. Din consolă: Users → contul → Role mapping → scoți `default-roles-online-library`. Scoaterea lui îi ia bibliotecarului și rolurile clientului `account` (`view-profile`, `manage-account`), deci nu mai intră în consola de cont: intenționat, contul lui e de serviciu.
- Rolurile nu se moștenesc: bibliotecarul nu împrumută; un `LIBRARIAN` creat cu scriptul are doar rolul `LIBRARIAN`, un membru înregistrat doar `MEMBER`.

Gata când:

- conturile (în `online-library-ops/`): `bash create-user.sh LIBRARIAN librarian@library.test $PW "Biblio Test"` (de două ori) și `bash create-user.sh MEMBER member@library.test $PW "Membru Test"`; apoi `LIB=$(token librarian@library.test $PW)` și `MEMBER=$(token member@library.test $PW)`;
- `curl -s $API/api/users/me -H "$(H $LIB)" | jq -c .roles` → `["LIBRARIAN"]` (fără `MEMBER`, nici după a doua rulare a lui `create-user.sh`); cu `$MEMBER`: `.roles` → `["MEMBER"]`;
- `curl -s "$KC/realms/online-library/protocol/openid-connect/auth?client_id=online-library-client&redirect_uri=http://localhost:5177/&response_type=code&scope=openid&code_challenge=abc&code_challenge_method=S256" | grep -ic register` → cel puțin `1` (la F3a dădea `0`); în browser, aceeași adresă → link-ul „Register”;
- înregistrarea, în browser (formularul Keycloak; fără browser nu se poate): `http://localhost:8170/realms/online-library/account` → „Sign in” → pe pagina de login, „Register” → email, parolă, prenume, nume. Apoi, cu emailul și parola alese, `curl -s $API/api/users/me -H "$(H $(token <email> <parola>))" | jq -c .roles` → `["MEMBER"]`, fără nicio intervenție. Verificarea cu `curl` folosește `online-library-cli` (parolă directă): `online-library-client` e public și cere PKCE (`code_challenge` S256), deci un login prin cod fără browser nu merge fără el;

## F4 — împrumuturi

> **Nou față de online-school:** data doar din `Clock`; starea se calculează, fără coloană; penalizare; prelungire o singură dată.

| | |
|---|---|
| Construiești | `Loan`, regulile de termene și penalizare, stare calculată, 409, ecranele API ale membrului și ale bibliotecarului, catalogul de pornire; handlerul generic 500 |
| Tipar din model | F4 — coș și comenzi (plasare într-o tranzacție cu blocare pessimistă pe rândul cărții, stări, listare admin, catalog de pornire) |
| Piesa de trusă | hooks · gărzi pe migrările deja aplicate, pe `.env` și pe realm cu `credentials`; la Stop `mvn -q test` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/settings.json` și `.claude/hooks/*.sh` (din `online-school`) există; „modifică `V2`” și „adaugă un user cu parolă în realm-ul din ops” sunt refuzate, cu mesajul hook-ului, fără explicații în plus |
| NEW | — (handlerul 500 e din model, nu o noțiune nouă) |
| Migrări | `V3__create_loans.sql` (`loans`: `member_id`, `member_email`, `member_name`, `book_id`, `borrowed_at`, `due_date`, `returned_at`, `renewed`, `fine`); `V4__seed_catalog.sql` (6 autori, 15 cărți, cel puțin două cu doi autori) |
| Rute | `POST /api/loans`, `GET /api/loans`, `GET /api/loans/{id}`, `PATCH /api/loans/{id}/renew`, `GET /api/admin/loans`, `PATCH /api/admin/loans/{id}/return` |

`Loan`: membrul (din token: `sub`, email, nume), cartea, `borrowedAt`, `dueDate`, `returnedAt` (gol cât timp cartea e la membru), `renewed`, `fine`. Starea nu se ține în bază, se calculează: `RETURNED` dacă are `returnedAt`; altfel `OVERDUE` dacă azi e după `dueDate`; altfel `ACTIVE`. Azi vine doar din `Clock`.

- `POST /api/loans` cu `{bookId}`, într-o singură tranzacție, cu blocare pessimistă pe rândul cărții (numărătoarea exemplarelor libere și inserarea se fac sub blocare): `borrowedAt` = azi, `dueDate` = azi + 14 zile. 409 dacă: nu mai e niciun exemplar liber; membrul are deja 3 împrumuturi nereturnate; membrul are un împrumut întârziat; membrul are deja această carte nereturnată. Carte inexistentă → 404.
- `GET /api/loans` → ale mele, cele mai noi primele. `GET /api/loans/{id}` → 404 dacă nu e al meu.
- `PATCH /api/loans/{id}/renew` → `dueDate` + 14 zile, o singură dată. 409 dacă a mai fost prelungit, e întârziat sau e returnat; 404 dacă nu e al meu.
- Bibliotecar: `GET /api/admin/loans` (paginat, filtru `status`), `PATCH /api/admin/loans/{id}/return`.
- Returul: `returnedAt` = azi, `fine` = zilele de întârziere × 2.00 lei. Returnat deja → 409.
- `daysLate` = zilele trecute după `dueDate` (până la retur sau până azi); 0 dacă nu e întârziat. La un împrumut întârziat și nereturnat, `fine` arată penalizarea de până azi.
- `availableCopies` = `totalCopies` − împrumuturile nereturnate.
- `DELETE` pe o carte care are împrumuturi → 409. `PUT` cu `totalCopies` sub numărul de împrumuturi nereturnate → 409.
- `V4` se aplică și peste o bază care are deja cărți și autori introduși de tine (ISBN-uri sau nume care se pot bate): `INSERT IGNORE`, iar legăturile din `book_authors` se fac prin căutare după `isbn` și `full_name`, nu după id-uri fixe.

- **`GlobalExceptionHandler`** (`ro.mycode.onlinelibrary.system`): adaugi explicit două handlere. (1) `@ExceptionHandler(Exception.class)` → `ProblemDetail` 500 cu `detail` fix `Unexpected server error`, fără mesajul excepției; eroarea se loghează cu `log.error` (metodă, cale, excepție). (2) `@ExceptionHandler({AccessDeniedException.class, AuthenticationException.class})` care doar re-aruncă excepția: re-arunci `AccessDeniedException`, altfel 403 de la `@PreAuthorize` (F3a) devine 500. Test unitar `GlobalExceptionHandlerTest` (MockMvc standalone cu `GlobalExceptionHandler`): 500 cu detaliul fix, mesajul excepției nu ajunge la client, eroarea e logată la ERROR, 404 / 409 / 400 / 405 rămân cum erau, `AccessDeniedException` și `AuthenticationException` ies neatinse (`hasRootCauseInstanceOf`). Tipar: `online-shop-api/.../system/GlobalExceptionHandler.java` și `GlobalExceptionHandlerTest.java`.
- **Hook-uri** (`.claude/settings.json`): `PreToolUse` pe `Edit|Write`: refuz (exit 2) pe un `db/migration/V*.sql` deja comis (`git ls-files`), pe `.env` și pe `*-ops/keycloak/*-realm.json` care ar conține `"credentials"`; `Stop`: `mvn -q test` doar dacă `git status --porcelain` arată schimbări în `*-api/src`. `mvn verify` rămâne în „Gata când”.

Gata când:

- `curl -s -X POST -H "Authorization: Bearer $MEMBER" -H 'Content-Type: application/json' -d '{"bookId":1}' $API/api/loans` → `201` cu `status: "ACTIVE"`, `daysLate: 0`; același apel a doua oară → `409`; cu `$LIB` → `403`;
- `PATCH $API/api/loans/{id}/renew` cu `$MEMBER` → `200` cu `dueDate` mutat cu 14 zile și `renewed: true`; a doua oară → `409`; cu `$MEMBER2` → `404`;
- `GET $API/api/admin/loans?status=ACTIVE` cu `$LIB` → `200`, `.content` conține împrumutul; cu `$MEMBER` → `403`;
- `PATCH $API/api/admin/loans/{id}/return` cu `$LIB` → `200`, `status: "RETURNED"`, `fine: 0.00`; a doua oară → `409`;
- `DELETE $API/api/books/1` cu `$LIB`, pe o carte cu împrumuturi → `409`;
- `docker compose stop mysql; curl -s -w '\n%{http_code}' $API/api/books; docker compose start mysql` → corpul cu `detail` `Unexpected server error` și, pe ultimul rând, `500`; în logul API apare eroarea reală;
- API-ul pornește pe baza de dezvoltare (care are deja cărți): V3 și V4 cu `success = 1`, `curl -s "$API/api/books?size=50" | jq .totalElements` ≥ 15;
- `mvn verify` verde (inclusiv `GlobalExceptionHandlerTest`), cu `LoanIT` care include testul cu două cereri paralele pe ultimul exemplar (una `201`, una `409`) și cu ceasul fixat în teste (`LoanIT`): pe o carte cu `totalCopies: 1`, al doilea membru primește 409, iar după retur o poate împrumuta; al patrulea împrumut al aceluiași membru → 409; două cereri paralele ale unor membri diferiți pe ultimul exemplar: una `201`, una `409` (test cu două fire, ca `EnrollmentIT` din `online-school`); un împrumut returnat la 5 zile după `dueDate` → `daysLate: 5`, `fine: 10.00`; un membru cu un împrumut întârziat nu poate împrumuta altă carte → 409; un test arată 6 autori și 15 cărți după `V4`.

## U-a — clientul: schelet, login, catalog

> **Nou față de online-school:** link de înregistrare pe pagina de login (auto-înregistrarea din F3b); o carte are mai mulți autori, deci catalogul îi arată pe toți.

| | |
|---|---|
| Construiești | `online-library-client/` în stack-ul ales (React + Vite + TypeScript + Tailwind + shadcn, Angular standalone + signals sau Vue), același ca în `online-school`: schelet, login prin Keycloak, catalogul |
| Tipar din model | U1–U3 din `online-shop-client-react/` (sau `-angular`, `-vue`) și „Clienții Angular și Vue” (`config.json`, aceleași ecrane și texte). Pentru login: `keycloak-js` (`online-shop-client-react/package.json`), `public/silent-check-sso.html`, `src/lib/config.ts`, `e2e/mock-api.ts` și `e2e/auth.spec.ts` (Keycloak interceptat) |
| Piesa de trusă | skills · `<stack>-screen`, scos în `online-school` din catalog |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/skills/<stack>-screen/SKILL.md` (din `online-school`) există și catalogul de aici iese din el fără explicații în plus |
| NEW | login OIDC cu PKCE în SPA |
| Migrări | niciuna |
| Rute | consumă `GET /api/books`, `GET /api/authors`, `GET /api/users/me`; nicio rută nouă |

Structura: `src/features/<feature>/` cu `types.ts` · `api.ts` · pagini (la Angular și Vue, echivalentul din model). Adresele se citesc la pornire din `public/config.json`: `{"apiUrl": "http://localhost:8070", "aiUrl": "http://localhost:8085", "keycloakUrl": "http://localhost:8170", "realm": "online-library", "clientId": "online-library-client"}` (de la O: `apiUrl` și `keycloakUrl` = `http://localhost:8170`). `aiUrl` există de la U-a, se folosește la F6.

| Ecran | Ce face |
|---|---|
| login | redirect la pagina de login a realm-ului (PKCE), link de înregistrare, ieșire |
| catalog | căutare, filtru pe autor, paginare, exemplare libere; o carte cu doi autori îi arată pe amândoi; vizibil fără cont |

CORS-ul API-ului (`CORS_ALLOWED_ORIGINS`, implicit `http://localhost:5177`) e din F3a.

Ordinea: catalogul cu skill-ul `<stack>-screen` din `online-school` (acolo l-ai scris de mână). Meniul după rol vine la U-b.

Gata când:

- `cd online-library-client && npm ci && npm run lint && npm test && npm run build && npx playwright test` verde, câte un test Playwright pe ecran (login, catalog), cu API-ul și Keycloak interceptate, pe portul 5178; `npx playwright test --list | grep -c '›'` → cel puțin 2;
- `curl -s -o /dev/null -w '%{http_code}' -X OPTIONS $API/api/books -H 'Origin: http://localhost:5177' -H 'Access-Control-Request-Method: POST'` → `200`; cu `Origin: http://localhost:9999` → `403`;
- cu Keycloak și API-ul pornite, `npm run dev` pe 5177: `curl -s http://localhost:5177/config.json | jq -r .realm` → `online-library`; în browser, catalogul se vede fără cont, „Autentificare” duce la Keycloak și înapoi, apare numele.

## U-b — clientul: formularul, „Împrumuturile mele”, ecranul bibliotecarului

> **Nou față de online-school:** ecranul bibliotecarului (în loc de „Cursanții mei”), termenul și penalizarea afișate, prelungire o singură dată.

| | |
|---|---|
| Construiești | formularul de carte, ecranele de împrumut ale membrului și ecranul bibliotecarului, în același client, prin workflow-ul `ecran-az` |
| Tipar din model | U4 — coș și comenzi (și U1–U3 pentru formular) |
| Piesa de trusă | workflows · `ecran-az` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `.claude/workflows/ecran-az.js` (din `online-school`) există și rulează aici, pe cele trei ecrane, fără explicații în plus |
| NEW | — |
| Migrări | niciuna |
| Rute | `POST` / `PUT /api/books`, `POST /api/loans`, `GET /api/loans`, `PATCH /api/loans/{id}/renew`, `GET /api/admin/loans`, `PATCH /api/admin/loans/{id}/return` |

`ecran-az` = `.claude/workflows/ecran-az.js`, cu `args` = numele ecranului. Faze: ecranul (skill `<stack>-screen`) → testul Playwright (agentul `tester`) → meniul după rol față de contract (agentul `reviewer`). Pe Pro: Dynamic workflows pornit în `/config` (https://code.claude.com/docs/en/workflows).

| Ecran | Ce face |
|---|---|
| formular carte (`LIBRARIAN`) | creare și editare, alegerea mai multor autori, erorile pe câmp din `errors`; 409 la ISBN duplicat apare ca mesaj, nu ca pagină albă |
| împrumuturile mele (`MEMBER`) | buton „Împrumută” pe carte, termenul, prelungire (o dată), penalizarea; împrumutul întârziat e marcat vizibil; 409 apare ca mesaj |
| ecranul bibliotecarului (`LIBRARIAN`) | lista `GET /api/admin/loans` cu filtru pe stare și paginare, buton „Returnează”, penalizarea la retur |

Meniul: `MEMBER` — catalog și „Împrumuturile mele”, fără „Carte nouă”; `LIBRARIAN` — catalog, „Carte nouă” și ecranul bibliotecarului.

Gata când:

- `npm ci && npm run lint && npm test && npm run build && npx playwright test` verde, câte un test pe ecran (inclusiv cele din U-a); `npx playwright test --list | grep -c '›'` → cel puțin 5;
- în browser, cu stiva pornită: `MEMBER` nu vede „Carte nouă”, `LIBRARIAN` creează o carte și un ISBN duplicat arată mesajul 409;
- un `MEMBER` împrumută o carte, ea apare în „Împrumuturile mele”, o prelungește o dată, a doua prelungire arată mesajul 409; `LIBRARIAN` o vede în lista lui și o returnează, starea devine `RETURNED`.

## O — stiva în compose, nginx ca intrare unică

> **Nou față de online-school:** porturile (8170, 5177) și volumul `mysql-data-library`; același tipar nginx.

| | |
|---|---|
| Construiești | `docker-compose.yaml` cu toată stiva (`api` și clientul cu `build:`), nginx ca intrare unică pe 8170, `docker-compose.local.yaml` pentru lucrul din IDE |
| Tipar din model | „Ops” + `online-shop-ops/nginx/templates/` (inclusiv `local-upstreams.conf.template`) + `docker-compose.local.yaml` (serviciul `nginx`) (și, din „Trecerea pe Keycloak”, rândul cu nginx ca intrare unică) |
| Piesa de trusă | plugins · trusa din repo-ul `mycode-plugins` (pluginul `mycode-toolkit`), instalată din marketplace și folosită în CI pe PR; plus skill `compose-stack` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `claude plugin validate ../mycode-plugins` → `Validation passed`; din `online-library/`, `/agents` arată `mycode-toolkit:tester` (plugin instalat din marketplace), un PR din `online-library` cu o greșeală plantată prin prompt pică `claude-review`, iar O în bibliotecă se face cu `compose-stack` din plugin |
| NEW | nginx |
| Migrări | niciuna |
| Rute | niciuna nouă; aceleași căi, acum pe 8170: `/api/`, `/realms/`, `/actuator/` → 404 |

- **`docker-compose.local.yaml`** = compose-ul de până acum (`mysql`, `keycloak`) plus `nginx`: infrastructura, fără `api` și client. În `docker-compose.local.yaml`, `/api/` (și de la F5 `/mcp`) merg prin `upstream ide-api` / `ide-ai` din `local-upstreams.conf.template`, ca în model (`extra_hosts: host.docker.internal:host-gateway`); `API_UPSTREAM=http://ide-api`; `api` rulează din IDE pe 8070.
- **`docker-compose.yaml`** (nou): `mysql`, `keycloak`, `api` (`build:`, healthcheck pe `/actuator/health`; imaginea are nevoie de `curl`), `client` (`build:`, imagine nginx cu `config.json` propriu, `5177:80`), `nginx`; nginx pornește după `api` și `keycloak` sănătoase; fiecare serviciu are `restart: unless-stopped`.
- **nginx** (`online-library-ops/nginx/templates/`: `default.conf.template` e serverul, `backend.conf.template` rutele; `API_UPSTREAM` ca variabilă): `/api/` → `API_UPSTREAM`; `/realms/`, `/resources/`, `/admin/` → `keycloak:8180`; `/actuator/` nerutat (404); `/` listează căile; căile nu se taie. Portul `8170:80`. Tiparul din model (`online-shop-ops/nginx/templates/`): `resolver 127.0.0.11 valid=10s ipv6=off;` și upstream-urile în variabile (`set $api_upstream ${API_UPSTREAM};`, `set $keycloak_upstream http://keycloak:8180;`, `set $ai_upstream …`), ca nginx să pornească și când `ai` nu există încă; cu `proxy_pass $variabilă` nginx nu mai taie calea, așa că ținta e doar variabila, fără cale (căile rămân întregi, cum cere contractul). Resolver-ul și variabilele rămân pentru compose-ul complet (`docker-compose.yaml`); în `docker-compose.local.yaml` upstream-urile se rezolvă la pornire, fiindcă `host.docker.internal` vine din `extra_hosts`, pe care DNS-ul Docker nu îl vede. Antete pe server: `X-Frame-Options SAMEORIGIN` și `X-Content-Type-Options nosniff` (`add_header … always`).
- **Keycloak** nu mai publică porturi (`expose: 8180`); `KC_HOSTNAME=http://localhost:8170` rămâne, se adaugă `KC_PROXY_HEADERS=xforwarded`. Emitentul `http://localhost:8170/realms/online-library` e neschimbat, deci tokenurile și realm-ul rămân valabile.
- **`api` în container** primește două adrese: `KEYCLOAK_ISSUER_URI=http://localhost:8170/realms/online-library` (ce scrie în `iss`) și `KEYCLOAK_JWK_SET_URI=http://keycloak:8180/realms/online-library/protocol/openid-connect/certs` (de unde ia cheile, prin rețeaua compose; `localhost` din container nu e Keycloak). Plus `DB_URL=jdbc:mysql://mysql:3306/online_library`, `CORS_ALLOWED_ORIGINS` (în `.env.example`) și `server.forward-headers-strategy: framework`.
- Cele două fișiere au același nume de proiect și aceleași volume (`mysql-data-library`, `keycloak-data`): pornești unul sau celălalt, niciodată amândouă. Trecerea fără pierdere de date: `docker compose down` (fără `-v`), apoi celălalt `up`.
- **Plugin:** trusa trece din `.claude/` în repo-ul `mycode-plugins` (clonat lângă `agentic-ai-java`, `../mycode-plugins`), într-un singur plugin `mycode-toolkit`: `.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/hooks.json` + scripturile lui din `hooks/`, `workflows/`; comenzile hook-urilor cu `"${CLAUDE_PLUGIN_ROOT}/hooks/<script>.sh"` (https://code.claude.com/docs/en/plugins-reference). Pluginul are deja skill-ul `diff`, făcut în `online-school`.
- **Instalare** (scope user): `/plugin marketplace add ../mycode-plugins`, `/plugin install mycode-toolkit@mycode-plugins`, `/reload-plugins`. Versiunea: tag `v0.1.0` în `mycode-plugins`; proiectele o folosesc la un tag fix.
- **CI pe PR** (`online-library/.github/workflows/ci.yml`, în rădăcina repo-ului): jobul `claude-review` cu `permissions: contents: read`, `fetch-depth: 0` și branch-ul local `main` din `origin/<baza PR-ului>`; al doilea `actions/checkout`, pe `<owner>/mycode-plugins` la `ref: v0.1.0`, în `.mycode-plugins`, cu secretul `PLUGINS_STORE_TOKEN`; Claude Code la versiunea fixată (`claude --version`); `bash .mycode-plugins/review.sh HEAD mycode-toolkit`, cu `CLAUDE_CODE_OAUTH_TOKEN` din secrets; verdictul urcat ca artefact, cu `if: always()`. Al doilea job, `claude-comment` (`needs: claude-review`, `pull-requests: write`, fără Claude), pune review-ul pe PR, cu comentariile pe linii. Workflow-ul îl ceri lui Claude cu promptul din lecția de pluginuri (ex. 6 și 7), cu numele de aici.
- **Secrete CI:** `gh secret set CLAUDE_CODE_OAUTH_TOKEN` și `gh secret set PLUGINS_STORE_TOKEN` (fine-grained, `Contents: read-only` pe `mycode-plugins`, care e privat), doar în terminal; niciodată în cod, în `.env` sau în `ci.yml`.
- Clientul: `config.json` cu `apiUrl` și `keycloakUrl` = `http://localhost:8170`.

Gata când:

- `docker compose config -q` și `docker compose -f docker-compose.local.yaml config -q` → fără erori;
- `docker compose up -d --wait` → cod `0`, `docker compose ps` arată `healthy` la `mysql`, `keycloak` și `api`, iar `keycloak` și `api` fără porturi publicate (`docker compose ps --format '{{.Service}}: {{.Ports}}' | grep -E '^(api|keycloak):'` → fără `->`); `curl -s -o /dev/null -w '%{http_code}' http://localhost:8170/api/books` → `200`; `.../actuator/health` → `404`, iar `.../nonexistent` → `404`; `curl -sI http://localhost:8170/api/books | grep -iE '^(x-frame-options|x-content-type-options)'` → ambele antete;
- `curl -s http://localhost:8170/realms/online-library/.well-known/openid-configuration | jq -r .issuer` → `http://localhost:8170/realms/online-library`; `code -H "$(H $LIB)" http://localhost:8170/api/users/me` → `200` (tokenul de dinainte de O merge, aceleași conturi);
- `curl -s http://localhost:5177/config.json | jq -r .apiUrl` → `http://localhost:8170`; în browser, http://localhost:5177: login, catalog, un împrumut;
- `docker compose down`, apoi `docker compose -f docker-compose.local.yaml up -d --wait` și API-ul din IDE pe 8070: `curl -s -o /dev/null -w '%{http_code}' http://localhost:8170/api/books` → `200`, iar `totalElements` și conturile sunt aceleași ca înainte (volumele nu s-au pierdut).
- `claude plugin validate ../mycode-plugins` → `Validation passed`; `bash ../mycode-plugins/tests/ruleaza.sh` → `picate: 0`;
- din `online-library/`, `/agents` arată `mycode-toolkit:tester` și `mycode-toolkit:reviewer`, cu pluginul instalat în `online-school`, fără pași în plus; `gh secret list` în `online-library` → `CLAUDE_CODE_OAUTH_TOKEN` și `PLUGINS_STORE_TOKEN`;
- `ci.yml` din `online-library` are aceleași joburi, cu `ref: v0.1.0` (sau tag-ul curent al lui `mycode-plugins`); PR cu o greșeală plantată prin prompt → `claude-review` roșu și comentariu pe linie; PR fără greșeală → verde.

## F5 — server MCP (`online-library-ai`)

> **Nou față de online-school:** cinci unelte ale bibliotecii (`list_overdue_loans` e a bibliotecarului), fără unealta profesorului.

| | |
|---|---|
| Construiești | serviciu Spring separat, server MCP cu permisiuni pe unealtă, rutat în nginx |
| Tipar din model | F5 + „Trecerea pe Keycloak”, rândurile „MCP, realm” și „MCP, `online-shop-ai`”; `online-shop-docs/api-contract.md`, „MCP: autorizare”; `online-shop-ai/.../mcp/`, `.../shop/` (clientul HTTP spre API), `probe-mcp.sh` |
| Piesa de trusă | mcp · skill `mcp-tool` (în pluginul `mycode-toolkit` din `mycode-plugins`) |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `../mycode-plugins/plugins/mycode-toolkit/skills/mcp-tool/SKILL.md` (din `online-school`) există și uneltele de aici ies din el, fiecare cu `@PreAuthorize` și rol de client, fără explicații în plus |
| NEW | server MCP |
| Migrări | niciuna |
| Rute | `POST /mcp` (Streamable HTTP); API-ul nu primește rute noi |

Serviciu nou `online-library-ai` (8085, pachete `mcp`, `security`, `library` pentru clientul spre API, `system`), cu `LibraryApiClient` care trimite mai departe tokenul apelantului (`LIBRARY_API_URL`), deci API-ul aplică regulile lui; `online-library-api` acceptă și tokenul cu scope `mcp`. Resource server pe același emitent; pe `/mcp` se validează în plus audiența `online-library-mcp` (tokenul cerut cu `scope=mcp`); fără token sau fără audiență → 401.

| Unealtă | Rol de client | Cheamă | Implicit |
|---|---|---|---|
| `search_books` (`search`, `authorId`, `page`, `size`) | `books.search` | `GET /api/books` | `MEMBER`, `LIBRARIAN` |
| `get_book` (`id`) | `books.read` | `GET /api/books/{id}` | `MEMBER`, `LIBRARIAN` |
| `list_my_loans` | `loans.list-own` | `GET /api/loans` | `MEMBER` |
| `get_loan` (`id`) | `loans.read-own` | `GET /api/loans/{id}` | `MEMBER` |
| `list_overdue_loans` | `loans.list-overdue` | `GET /api/admin/loans?status=OVERDUE&size=50` | `LIBRARIAN` |

- **Realm:** clientul `online-library-mcp` cu cele cinci roluri, compuse în `MEMBER` / `LIBRARIAN`; scope-ul `mcp` (audiență + roluri în `resource_access.online-library-mcp.roles`), cerut opțional de `online-library-cli`. La F5 realm-ul JSON nu se mai atinge; sursa e doar `keycloak/add-mcp-permissions.sh` (kcadm, idempotent, rulat și după un volum nou). Tipar: `online-shop-ops/keycloak/add-mcp-permissions.sh`.
- Fiecare unealtă are `@PreAuthorize` pe rolul ei; `tools/list` e filtrat; fără permisiune → rezultat cu `isError: true` și `Access denied: missing permission <rol>`; argumentele necunoscute sunt refuzate; erorile de protocol fără stack trace.
- **Compose și nginx:** serviciul `ai` în `docker-compose.yaml` (`build:`, healthcheck), `AI_UPSTREAM` în nginx (`ai:8085`, în varianta locală prin `upstream ide-ai`) și locația `/mcp` (`proxy_buffering off`).
- **`probe-mcp.sh`** (`online-library-ops/`) ca în model (`LIBRARY_EMAIL`, `LIBRARY_PASSWORD`, `KEYCLOAK_URL`, `MCP_URL`; ultimele două implicit pe nginx, `http://localhost:8170`), plus `TOOL` și `ARGS` opționale pentru un apel de unealtă; îl scrii tu, după `online-shop-ops/probe-mcp.sh`.

Gata când:

- `mvn verify` verde în `online-library-ai` (`McpServerIT`: token real, audiență, un rol pe unealtă, argumente necunoscute) și în `online-library-api`;
- `bash keycloak/add-mcp-permissions.sh` de trei ori → cod `0` de fiecare dată;
- `LIBRARY_EMAIL=member@library.test LIBRARY_PASSWORD=$PW bash probe-mcp.sh` → 4 unelte (`search_books`, `get_book`, `list_my_loans`, `get_loan`); cu `librarian@library.test` → 3 (`search_books`, `get_book`, `list_overdue_loans`);
- `TOOL=list_overdue_loans` ca `member@library.test` → `isError: true` cu `Access denied: missing permission loans.list-overdue`, nu o listă goală; `TOOL=search_books ARGS='{"query":"x"}'` → `isError: true` care numește `query` (argumentul corect e `search`);
- `code -X POST $API/mcp -H "$J"` fără token → `401`; același apel cu `-H "$(H $MEMBER)"` (token luat fără `scope=mcp`) → `401`;
- cu un împrumut făcut întârziat pe baza de dezvoltare (`docker compose exec mysql sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" online_library -e "update loans set borrowed_at = curdate() - interval 17 day, due_date = curdate() - interval 3 day where id = <id>"'`), `TOOL=list_overdue_loans` ca `librarian@library.test` conține împrumutul cu `daysLate: 3`;
- din Claude Code, cu tokenul unui membru (`claude mcp add --transport http --header "Authorization: Bearer $MCP_TOKEN" online-library http://localhost:8170/mcp`, unde `MCP_TOKEN=$(token member@library.test $PW mcp)`): „ce cărți am de returnat și până când?” întoarce doar împrumuturile lui.

## F6 — asistent RAG (`online-library-ai`) + ecranul asistentului

> **Nou față de online-school:** sursele sunt cărțile și regulamentul din `knowledge/`; indexarea cere `BOOK_WRITE`.

| | |
|---|---|
| Construiești | indexare pe pgvector, căutare, răspuns prin Claude; ecranul asistentului în client |
| Tipar din model | F6 (documentele, indexarea, imaginea) și U5 — asistent; `online-shop-ai/.../assistant/` |
| Piesa de trusă | rag · tot pluginul `mycode-toolkit` |
| Cum | cu piesa din online-school; dacă pică aici, repari piesa, nu codul. |
| Piesa e gata când | `claude plugin validate ../mycode-plugins` → `Validation passed` și `../mycode-plugins/plugins/mycode-toolkit/` conține toate piesele (skills `spring-endpoint`, `paginated-search`, `keycloak-resource-server`, `<stack>-screen`, `compose-stack`, `mcp-tool`, `diff`; agenții `tester` și `reviewer`; hook-urile; workflow-ul `ecran-az`); `bash ../mycode-plugins/tests/ruleaza.sh` → `picate: 0`; F6 se face aici cu ele, fără explicații în plus |
| NEW | RAG (embeddings + pgvector) |
| Migrări | niciuna în MySQL; tabelul de vectori îl creează Spring AI (`initialize-schema`) |
| Rute | `POST /api/assistant/index`, `POST /api/assistant/ask` (în `online-library-ai`; nginx le rutează pe `/api/assistant/`, înaintea lui `/api/`) |

- Surse: cărțile (din API, `GET /api/books` pe pagini) și documentele din `online-library-docs/knowledge/`.
- `POST /api/assistant/index` (`BOOK_WRITE`) → `{documents, chunks}`.
- `POST /api/assistant/ask` (autentificat) cu `{question}` → `{answer, sources: [{title, excerpt}]}`; fără `ANTHROPIC_API_KEY` → 503 `The assistant is not configured: ANTHROPIC_API_KEY is missing`.
- Fără pasaje relevante, răspunde că nu știe, cu `sources` gol, și nu cheamă modelul.
- **pgvector în ambele compose-uri:** serviciul `pgvector` (`5435:5432`, baza `online_library_ai`, `AI_DB_USERNAME` / `AI_DB_PASSWORD` în `.env.example`), `ai` depinde de el; `ANTHROPIC_API_KEY` doar din `.env`.
- **Ecranul asistentului** (în client, prin `ecran-az`): întrebare → răspuns, sursele sub răspuns; `aiUrl` din `config.json` trece pe `http://localhost:8170`.

Gata când:

- `docker compose ps` arată `pgvector` `healthy` (și cu `docker-compose.local.yaml`);
- `curl -s -X POST $API/api/assistant/index -H "$(H $LIB)" | jq -c '{documents, chunks}'` → `documents` ≥ 18 (15 cărți din catalog + cele 3 fișiere din `knowledge/`), `chunks` ≥ `documents`; cu `$MEMBER` → `403`; fără token → `401`;
- fără cheie, `POST $API/api/assistant/ask` cu `{"question":"..."}` și `-H "$(H $MEMBER)"` → `503`; cu cheia în `.env`:
  - „Cât plătesc dacă întârzii o săptămână?” → răspunsul conține 14 lei, `jq -r '.sources[].title'` conține `Penalizări`;
  - „De câte ori pot prelungi un împrumut?” → o singură dată, `sources` conține `Împrumutul cărților`;
  - „Care e capitala Franței?” → răspunde că nu știe, `sources` gol;
- `mvn verify` verde în `online-library-ai` (`AssistantIT`, inclusiv cazul „nu știu” fără apel la model);
- în browser, ecranul asistentului arată sursele sub răspuns; `npx playwright test` verde.
