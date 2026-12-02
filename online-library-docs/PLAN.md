# online-library — planul

Bibliotecă online: cărți cu mai mulți autori, pe care membrii le împrumută pe termen fix. Același schelet ca `online-shop`, cu două diferențe: regulile sunt pe date și termene, nu pe cantități, iar rolurile și permisiunile sunt ale unei biblioteci (membru, bibliotecar).

Scopul cursului „AI toolkit — Java”: citești un tipar în modelul terminat `online-shop`, scoți din el o piesă de trusă Claude Code (skill, agent, hook, workflow, plugin, MCP, RAG) și o folosești aici, după ce ai scos-o în `online-school`. Fiecare pas: întâi în `online-school` (al doilea exemplu, după model) → scoți piesa → o folosești în `online-library` la același pas (dovada că e generală) → abia apoi pasul următor. Ordinea de mai jos e aceeași în ambele proiecte.

## Foldere

| Folder | Ce e | Port | Apare la |
|---|---|---|---|
| `online-library-api/` | Spring Boot 4.1, Java 21, MySQL, Flyway; de la F3a resource server pe tokenuri Keycloak | 8070 | F1 |
| `online-library-ai/` | Spring AI: server MCP (F5), asistent RAG pe pgvector, Claude (F6) | 8085 | F5 |
| `online-library-client/` | UN singur client, în stack-ul ales de tine (React + Vite, Angular sau Vue), același și în `online-school` | 5177 (Playwright: 5178) | U-a |
| `online-library-ops/` | `docker-compose.yaml`, `.env.example`, `keycloak/online-library-realm.json`, `create-user.sh` (F3a); `docker-compose.local.yaml` și `nginx/templates/` (`default.conf.template`, `backend.conf.template`) (O); `probe-mcp.sh` și `keycloak/add-mcp-permissions.sh` (F5) | MySQL 3308, Keycloak 8170 (de la O: nginx 8170), pgvector 5435 | F3a |
| `online-library-docs/` | `PLAN.md`, `FEATURES.md`, `api-contract.md`, `openapi.yaml`, `STRUCTURA_BD.md`, `knowledge/` | — | — |

La pornire există scheletul API-ului (aplicația Spring Boot goală, fără feature-uri) și un `docker-compose.yaml` doar cu MySQL; F1–F2 le construiești tu.

Evoluția compose-ului:

| Moment | `docker-compose.yaml` | `docker-compose.local.yaml` |
|---|---|---|
| până la F3a | `mysql` | — |
| F3a | `mysql` + `keycloak` (publicat pe 8170, realm importat) | — |
| O | stiva întreagă: `mysql`, `keycloak` (nepublicat), `api` și `client` cu `build:`, `nginx` pe 8170 | fostul compose: `mysql`, `keycloak`, `nginx` spre `api` din IDE (8070) prin `upstream ide-api` |
| F5 | + `ai` cu `build:` | `nginx` spre `ai` din IDE (8085) prin `upstream ide-ai` |
| F6 | + `pgvector` | + `pgvector` |

## Documentele

| Fișier | La ce folosește |
|---|---|
| `FEATURES.md` | pentru fiecare pas: ce construiești, tiparul din model de citit, migrările, rutele, regulile și „Gata când” |
| `api-contract.md` | adresa, rutele, codurile, permisiunile, clienții din realm, autorizarea MCP |
| `openapi.yaml` | contractul complet al API-ului; de la el pornește orice endpoint |
| `STRUCTURA_BD.md` | tabelele și migrarea în care apare fiecare |
| `knowledge/` | regulamentul bibliotecii, pentru asistentul din F6 |

## Trusa

Trusa stă în repo-ul `mycode-toolkit` (config Claude), clonat pe disc ca folderul de lucru `agentic-ai-java`: `CLAUDE.md`, `.claude/`, `docs/`, iar `online-shop` / `online-school` / `online-library` clonate înăuntru. Numele sunt aceleași la toți elevii. Pluginurile stau în alt repo, `mycode-plugins`, clonat lângă `agentic-ai-java`.

Piesele se scot în `online-school` și aici doar se folosesc. Până la O stau în `agentic-ai-java/.claude/`, în părintele celor două repo-uri (le scoți în `online-school`, la F1 și F2: `skills/spring-endpoint` și `skills/paginated-search`), nu în `online-library/` sau `online-school/`:

| Piesă | Unde stă |
|---|---|
| skills | `agentic-ai-java/.claude/skills/<nume>/SKILL.md` |
| agenți | `agentic-ai-java/.claude/agents/<nume>.md` |
| hooks | `agentic-ai-java/.claude/settings.json` + `.claude/hooks/*.sh` |
| workflows | `agentic-ai-java/.claude/workflows/<nume>.js` |
| plugin (de la O) | repo-ul separat `mycode-plugins`, clonat lângă `agentic-ai-java` (`../mycode-plugins`): marketplace + pluginul `mycode-toolkit`, cu toată trusa mutată din `.claude/` |

Frontmatter: agent = `name`, `description`, `tools`, `model`, `skills`; skill = `name`, `description` (`templates/` lângă `SKILL.md` e opțional).

`mycode-plugins` are forma magazinului din lecția de pluginuri (`claude-ai/plugins`, `plugins-store`): `.claude-plugin/marketplace.json`, `plugins/mycode-toolkit/` (`.claude-plugin/plugin.json`, `skills/`, `agents/`, `hooks/`, `workflows/`), `review.sh`, `verdict.schema.json`, `tests/`. Marketplace-ul are numele repo-ului. Pluginul se instalează din el și rulează în CI-ul proiectelor, pe PR; lecția de pluginuri se parcurge înainte de O.

Fiecare pas are în `FEATURES.md` rândul „Piesa e gata când”: fișierul piesei există și piesa e folosită în `online-library` fără explicații în plus. Dacă pică aici, repari piesa, nu codul. Fiecare pas are și caseta „Nou față de online-school” (ce se schimbă față de proiectul-pereche).

## Ordinea

Aceeași în `online-library` și în `online-school`, cu aceleași nume de pași.

Cerut înainte de U-a: lecția de client în stack-ul ales (componente, rutare, fetch) și Playwright.

| Pas | Ce construiești | Tipar din model | NEW | Piesa (scoasă în școală, folosită aici) |
|---|---|---|---|---|
| F1 | `Book` CRUD, cu `Clock` injectat | F1 | — | skills · `spring-endpoint` |
| F2 | `Author` many-to-many + căutare paginată | F2 | — | skills · `paginated-search` |
| F3a | Keycloak în compose (8170), realm fără înregistrare, roluri `MEMBER` și `LIBRARIAN`, permisiuni deduse din rol în cod, `GET /api/users/me`, 401 / 403 ca `ProblemDetail`; testele de scriere din F1–F2 trec pe token | „Trecerea pe Keycloak”: realm, resource server, `SecurityIT` | — (lecția `spring-security-keycloak` e cerută înainte de curs) | agents · `tester` + skill `keycloak-resource-server` preîncărcat în el |
| F3b | auto-înregistrarea: `registrationAllowed: true`, `MEMBER` în rolul implicit, `create-user.sh` scoate rolul implicit la `LIBRARIAN` | `online-shop-realm.json` (`registrationAllowed`, `CUSTOMER` implicit) | — | agents · `reviewer`, read-only (contract ↔ `@PreAuthorize`) |
| F4 | împrumuturi: termene, stare calculată, penalizare, 409; migrările `loans` (`member_id`, `member_email`, `member_name`) și catalogul de pornire; handlerul generic 500 | F4 | — (+ handlerul 500) | hooks · gărzi pe migrări, `.env` și realm, la Stop `mvn -q test` |
| U-a | clientul: schelet, login, catalog; `config.json`; câte un test Playwright pe ecran | U1–U3 + „Clienții Angular și Vue” | login OIDC cu PKCE în SPA | skills · `<stack>-screen` |
| U-b | clientul: formularul de carte, „Împrumuturile mele” și ecranul bibliotecarului | U4 | — | workflows · `ecran-az` (skill → `tester` → `reviewer`) |
| O | stiva în compose: `api` și clientul cu `build:`, nginx ca intrare unică pe 8170; compose-ul de până atunci devine `docker-compose.local.yaml` | Ops + nginx + `docker-compose.local.yaml` | nginx | plugins · `mycode-plugins` (`mycode-toolkit`) + skill `compose-stack`, CI pe PR |
| F5 | `online-library-ai`: server MCP, token cu scope `mcp`, un rol de client pe unealtă, `/mcp` în nginx | F5 + „MCP cu permisiuni” | server MCP | mcp · skill `mcp-tool` |
| F6 | RAG pe cărți + regulamentul din `knowledge/`, pgvector în ambele compose-uri, ecranul asistentului în client | F6 + U5 | RAG (embeddings + pgvector) | rag · tot `mycode-toolkit` |

Un pas se închide doar cu „Gata când” verificat prin rulare, cu „Piesa e gata când” îndeplinit și cu `mvn verify` verde (în `online-library-api`; de la F5 și în `online-library-ai`).

## Rămân doar de citit în model

Nu se construiesc aici:

| Ce | De ce nu |
|---|---|
| Swagger protejat prin `oauth2-proxy` | infrastructură de autentificare în plus, fără piesă nouă de trusă; `openapi.yaml` îți dă contractul oricum; aici `/swagger-ui/**` și `/v3/api-docs/**` rămân publice |
| Monitorizarea (Prometheus, Grafana, Tempo, Loki) | ține de traseul proiectului final, nu de trusa Claude Code |
| Serverul cu HTTPS | e lecția de deploy (DevOps / AWS), nu a cursului de toolkit |
| Al doilea și al treilea client | același tipar ca primul; `ecran-az` îl arată deja pe un client |
| Suita e2e `online-shop-e2e/` | se citește, nu se construiește: rulează pe o stivă completă (trei clienți, Grafana, Swagger protejat) pe care proiectul nu o are |
| Imaginile în Docker Hub | publicarea e deploy, nu cod; `build:` în compose ajunge |
| Descoperirea OAuth pentru MCP (`/.well-known`, login din Claude Code prin browser) | confort, nu cerință: tokenul din antet ajunge pentru „Gata când”; de aceea nu există nici clientul `online-library-mcp-client` |

## Reguli

- Contractul din `openapi.yaml` nu se schimbă ca să se potrivească codului; codul se potrivește contractului.
- Schema doar prin Flyway (`ddl-auto: validate`); o migrare aplicată nu se mai editează, se adaugă alta. Numerotarea e în `STRUCTURA_BD.md`.
- **Pornirea API-ului pe baza de dezvoltare face parte din „Gata când”.** `mvn verify` pornește mereu o bază goală (Testcontainers) și nu prinde o migrare care pică peste date. La orice pas cu migrare: `mvn spring-boot:run` pe baza ta (cu cărțile și autorii introduși de tine), `curl $API/actuator/health` → `{"status":"UP"}` și toate rândurile din `flyway_schema_history` cu `success = 1`. O coloană obligatorie pe un tabel cu rânduri se scrie în trei pași (nulabilă → completare → `NOT NULL`).
- **O singură stivă pornită odată** (memorie Docker): `docker compose down` (fără `-v`) înainte să pornești alta. Nu pornești odată stiva lui `online-school`, nici pe cea a modelului; nici `docker-compose.yaml` și `docker-compose.local.yaml` împreună (același proiect `online-library`, aceleași porturi și volume). Recomandare de resurse, nu conflict de porturi: Testcontainers pornește singur un MySQL și un Keycloak pe porturi aleatorii, deci `mvn verify` merge și cu stiva ta pornită; dacă mașina e strâmtă, oprește stiva înainte de `mvn verify` și de Playwright, fiindcă Keycloak, `ai` cu modelul de embeddings și clientul se adună pe aceeași mașină.
- MySQL fixează parolele la prima pornire (crearea volumului): completezi `.env` ÎNAINTE de primul `docker compose up`; dacă ai greșit, `docker compose down -v` și iei de la capăt.
- Secretele (`KEYCLOAK_ADMIN_PASSWORD`, `ANTHROPIC_API_KEY`, parolele bazelor) doar din variabile de mediu; `.env` nu se comite. Fișierul de realm din ops nu conține utilizatori, parole sau `credentials`; realm-ul de test (`online-library-api/src/test/resources/keycloak/online-library-test-realm.json`) are utilizatori cu parolă, doar pentru teste.
- Conturile stau în Keycloak: membrii se înregistrează singuri pe pagina Keycloak (de la F3b), bibliotecarii îi creează adminul, iar `create-user.sh` le scoate rolul implicit `MEMBER` (un `LIBRARIAN` are doar rolul `LIBRARIAN`). Doar două roluri: „adminul aplicației” e `LIBRARIAN`. API-ul nu are rute de login sau de înregistrare și nu ține parole.
- Data de azi doar dintr-un `Clock` injectat, niciodată `LocalDate.now()` fără argument; testele fixează ceasul.
- Trei niveluri de teste pe fiecare feature de backend: unit, `@WebMvcTest` (doar stratul web, cu `addFilters = false` de la F3a), integrare `*IT`; de la F3a, `*IT` cu token real de la Keycloak (Testcontainers), fără `@WithMockUser`; permisiunile se verifică în `SecurityIT` (ce acoperă fiecare nivel: `FEATURES.md`, F3a).
- Mapper static, id `Long`, `delete` = `void` + 204, mesaje de eroare în engleză ca `ProblemDetail`, fără comentarii în cod (excepție: `// Arrange`, `// Act`, `// Assert` în teste).
- Filtrarea, sortarea și paginarea în bază, nu în Java. `mvn`, nu `mvnw`.
- Un singur client, în stack-ul ales: același în `online-library` și `online-school`.
- Până la O adresele din „Gata când” sunt pe `http://localhost:8070`; de la O pe intrarea nginx, `http://localhost:8170` (emitentul tokenurilor rămâne `http://localhost:8170/realms/online-library`).
- Commit-uri în engleză, Conventional Commits cu scope-ul feature-ului (`feat(loans): …`).
