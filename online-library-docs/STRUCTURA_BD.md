# online-library — structura bazei de date

MySQL 8.4, `utf8mb4`, schema doar prin Flyway. Banii: `DECIMAL(10,2)`.

| Migrare | Ce face | Feature |
|---|---|---|
| `V1__create_books.sql` | `books` | F1 |
| `V2__create_authors.sql` | `authors` + `book_authors` | F2 |
| `V3__create_loans.sql` | `loans` | F4 |
| `V4__seed_catalog.sql` | 6 autori, 15 cărți | F4 |

Nu există tabel de utilizatori: conturile stau în Keycloak (F3a și F3b nu au migrare).

## `books`

| Coloană | Tip | Reguli |
|---|---|---|
| `id` | `BIGINT` | PK, auto increment |
| `isbn` | `CHAR(13)` | NOT NULL, UNIQUE |
| `title` | `VARCHAR(200)` | NOT NULL |
| `published_year` | `SMALLINT` | NOT NULL |
| `total_copies` | `INT` | NOT NULL |
| `created_at` | `DATETIME(6)` | NOT NULL |

## `authors`

| Coloană | Tip | Reguli |
|---|---|---|
| `id` | `BIGINT` | PK, auto increment |
| `full_name` | `VARCHAR(120)` | NOT NULL, UNIQUE |

## `book_authors`

| Coloană | Tip | Reguli |
|---|---|---|
| `book_id` | `BIGINT` | NOT NULL, FK → `books.id` |
| `author_id` | `BIGINT` | NOT NULL, FK → `authors.id` |

PK pe (`book_id`, `author_id`).

## `loans`

| Coloană | Tip | Reguli |
|---|---|---|
| `id` | `BIGINT` | PK, auto increment |
| `member_id` | `VARCHAR(36)` | NOT NULL, `sub` din tokenul Keycloak |
| `member_email` | `VARCHAR(160)` | NOT NULL, emailul din token la împrumut |
| `member_name` | `VARCHAR(120)` | NOT NULL, numele din token la împrumut |
| `book_id` | `BIGINT` | NOT NULL, FK → `books.id` |
| `borrowed_at` | `DATE` | NOT NULL |
| `due_date` | `DATE` | NOT NULL |
| `returned_at` | `DATE` | NULL cât timp cartea e la membru |
| `renewed` | `BOOLEAN` | NOT NULL, implicit `FALSE` |
| `fine` | `DECIMAL(10,2)` | NOT NULL, implicit `0.00`; se scrie la retur |

Starea (`ACTIVE`, `OVERDUE`, `RETURNED`) nu are coloană: se calculează din `returned_at`, `due_date` și data de azi.
