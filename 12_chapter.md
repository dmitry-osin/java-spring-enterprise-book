## Глава 12: Миграция баз данных (Liquibase и Flyway)

### 1\. Как это работает (Общий принцип)

И Flyway, и Liquibase работают по одной схеме:

1.  При старте приложения инструмент проверяет специальную сервисную таблицу в БД (`flyway_schema_history` или `databasechangelog`).
2.  Он смотрит, какие скрипты из папки `resources/db/migration` уже были выполнены (по их имени или ID).
3.  Если находит новые скрипты — выполняет их по очереди и записывает факт выполнения в сервисную таблицу.
4.  Если скрипт был изменен **после** того, как он уже выполнился раньше — приложение **упадет с ошибкой** (Mismatch Checksum). Это защита целостности.

-----

### 2\. Flyway (Простота и SQL)

Flyway — это выбор для тех, кто любит чистый SQL. Он очень прост.

**Структура файлов:**
Файлы кладутся в `src/main/resources/db/migration`.
Имя файла строго регламентировано: `V<Version>__<Description>.sql`.
Пример: `V1__create_users_table.sql`.

**Пример скрипта (`V1__init.sql`):**

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE
);

INSERT INTO users (username, email) VALUES ('admin', 'admin@corp.com');
```

**Плюсы:**

  * Максимально просто и понятно (просто SQL).
  * Легко отлаживать.

**Минусы:**

  * SQL привязан к конкретной базе (скрипт для Postgres может не заработать на Oracle).

-----

### 3\. Liquibase (Гибкость и Абстракция)

Liquibase — стандарт де-факто в крупном энтерпрайзе (банки, финтех).
Главное отличие: он позволяет описывать изменения **независимо от БД** (XML, YAML, JSON), а нужный SQL генерирует сам под конкретный драйвер.

**Структура (YAML формат):**
Создаем мастер-файл `src/main/resources/db/changelog/db.changelog-master.yaml`.

**Пример Changeset (Набор изменений):**

```yaml
databaseChangeLog:
  - changeSet:
      id: 1-create-users-table  # Уникальный ID изменения
      author: developer_name
      changes:
        - createTable:
            tableName: users
            columns:
              - column:
                  name: id
                  type: bigint
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: username
                  type: varchar(255)
                  constraints:
                    nullable: false

  - changeSet:
      id: 2-add-email-column
      author: developer_name
      changes:
        - addColumn:
            tableName: users
            columns:
              - column:
                  name: email
                  type: varchar(255)
```

**Плюсы:**

  * **Database Agnostic:** Один и тот же скрипт развернет таблицы и на H2 (для тестов), и на PostgreSQL (prod).
  * **Rollbacks:** Liquibase умеет автоматически откатывать изменения (для некоторых операций) или позволяет написать скрипт отката вручную.
  * **Contexts:** Можно пометить скрипт `context: dev`, и он выполнится только на тестовом стенде (например, заливка тестовых данных).

-----

### 4\. Золотые правила миграции

1.  **Никогда не меняйте уже выполненные скрипты.**
    Если вы закоммитили файл `V1__init.sql`, и он ушел на прод, менять его нельзя. Если нужно добавить колонку — создавайте `V2__add_column.sql`. Иначе контрольная сумма (checksum) не совпадет, и приложение не запустится.

2.  **Не используйте `ddl-auto` вместе с миграциями.**
    В `application.yml` обязательно ставим:

    ```yaml
    spring:
      jpa:
        hibernate:
          ddl-auto: validate # Проверяет, что Entity совпадают с таблицами, но ничего не меняет
    ```

3.  **Идемпотентность (желательно).**
    Пишите скрипты так, чтобы их повторный запуск не ломал базу (например, `CREATE TABLE IF NOT EXISTS`), хотя инструменты миграции сами следят за очередностью.

-----

### Итоги:

1.  **Liquibase/Flyway** — обязательны для управления схемой БД.
2.  **Flyway** используем, если проект небольшой и база одна.
3.  **Liquibase** используем, если нужна кросс-платформенность, сложные условия отката или работа в большой команде.
4.  Схема БД становится частью кода и версионируется в Git.