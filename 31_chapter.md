## Глава 31: Docker и Deployment

### 1\. "Наивный" Dockerfile

Самый простой способ упаковать приложение — скопировать JAR внутрь образа с Java.

```dockerfile
# Базовый образ (Linux + Java 17)
FROM eclipse-temurin:17-jre-alpine

# Рабочая директория внутри контейнера
WORKDIR /app

# Копируем наш собранный jar
COPY target/my-app-0.0.1-SNAPSHOT.jar app.jar

# Команда запуска
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Проблема:**
Spring Boot JAR весит много (например, 100 МБ), из которых 99 МБ — это библиотеки (Spring, Hibernate, Jackson), которые вы не меняете месяцами. А ваш код весит 1 МБ.
Docker кэширует слои. В "наивном" подходе, если вы измените одну строку кода, Docker пересооберет **весь** слой в 100 МБ. Это долго и забивает сеть при деплое.

-----

### 2\. Spring Boot Layered Jar (Профессиональный подход)

Spring Boot умеет разделять JAR на слои:

1.  Dependencies (Библиотеки).
2.  Spring Boot Loader (Загрузчик).
3.  Snapshot Dependencies (Ваши внутренние библиотеки).
4.  Application (Ваш код).

Мы используем **Multi-stage Build**, чтобы распаковать JAR и сложить слои по отдельности.

**Создайте файл `Dockerfile` в корне проекта:**

```dockerfile
# --- Stage 1: Builder (Распаковка) ---
FROM eclipse-temurin:17-jre-alpine as builder
WORKDIR /application
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} application.jar
# Волшебная команда, которая распаковывает слои
RUN java -Djarmode=layertools -jar application.jar extract

# --- Stage 2: Runner (Запуск) ---
FROM eclipse-temurin:17-jre-alpine
WORKDIR /application

# Копируем слои по отдельности (порядок важен для кэширования!)
# Сначала то, что меняется редко (Dependencies)
COPY --from=builder /application/dependencies/ ./
COPY --from=builder /application/spring-boot-loader/ ./
COPY --from=builder /application/snapshot-dependencies/ ./

# В конце то, что меняется часто (Ваш код)
COPY --from=builder /application/application/ ./

# Запускаем через JarLauncher (специальный класс Spring Boot)
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

**Результат:**
Когда вы поменяете код контроллера и пересоберете образ, Docker увидит, что первые 3 слоя не изменились, и возьмет их из кэша. Пересоберется только последний слой (несколько килобайт). Деплой станет мгновенным.

-----

### 3\. Docker Compose (Оркестрация локально)

Чтобы запустить приложение вместе с базой данных (Postgres) и Redis одной командой, используем `docker-compose.yml`.

```yaml
version: '3.8'
services:
  # Наше приложение
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_DATASOURCE_URL=jdbc:postgresql://postgres-db:5432/mydb
      - SPRING_DATA_REDIS_HOST=redis-db
    depends_on:
      - postgres-db
      - redis-db

  # База данных
  postgres-db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"

  # Кэш
  redis-db:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

Запуск: `docker-compose up --build`.
Всё окружение поднимется автоматически.

-----

### 4\. Graceful Shutdown (Аккуратное выключение)

В Kubernetes поды постоянно перезапускаются. Если просто "убить" процесс Java (`kill -9`), активные запросы пользователей оборвутся с ошибкой 500.

Spring Boot умеет завершать работу плавно:

1.  Перестать принимать новые запросы.
2.  Дождаться завершения текущих (например, 30 секунд).
3.  Выключиться.

Включаем в `application.yml`:

```yaml
server:
  shutdown: graceful # Включаем
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s # Ждем максимум 20 сек
```

-----