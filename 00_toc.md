# Оглавление

## Глава 1: Spring IoC, Контейнер и Bean Scope

- 1. ApplicationContext vs BeanFactory
- 2. Bean Scope (Область видимости бина)
- Практика: Config, Scope и DI

## Глава 2: Жизненный цикл бина (Bean Lifecycle)

- Почему недостаточно конструктора?
- Этапы жизни Singleton-бина
- Практика: @PostConstruct и @PreDestroy
- Важный нюанс: Prototype Scope

## Глава 3: Конфигурация и Внедрение зависимостей (DI)

- 1. Стереотипные аннотации (Stereotypes)
- 2. Типы внедрения зависимостей (Dependency Injection)
- 3. Разрешение конфликтов (@Primary и @Qualifier)
- 4. Component Scan (Сканирование пакетов)

## Глава 4: Внешняя конфигурация (External Configuration)

- 1. Yaml vs Properties
- 2. Spring Profiles (Профили)
- 3. Чтение настроек: Способ А — `@Value`
- 4. Чтение настроек: Способ Б — `@ConfigurationProperties` (Enterprise Way)
- 5. Приоритет конфигурации (Externalized Configuration Hierarchy)

## Глава 5: SPEL и Работа с ресурсами (Resources)

- 1. Spring Expression Language (SPEL)
- 2. Работа с Ресурсами (Resources)

## Глава 6: Conditional Annotations (Магия "Если")

- 1. @ConditionalOnProperty (Самая популярная)
- 2. @ConditionalOnBean и @ConditionalOnMissingBean
- 3. @ConditionalOnClass (Для библиотек)
- Практика: Mock vs Real Service (Энтерпрайз паттерн)

## Глава 7: Написание собственного Spring Boot Starter

- Архитектура Стартера
- Практический пример: `company-sms-starter`
- Как это использует разработчик (Consumer)?

## Глава 8: AOP (Aspect Oriented Programming)

- 1. Как это работает: Паттерн Proxy
- 2. Терминология (Словарь AOP)
- Практика: Замер времени выполнения (Benchmark)
- 3. Главная ловушка AOP: Self-Invocation (Вызов самого себя)

## Глава 9: JPA, Hibernate и Жизненный цикл сущности

- 1. JPA vs Hibernate
- 2. EntityManager и Persistence Context
- 3. Жизненный цикл сущности (Entity Lifecycle)
- Практика: Работа с EntityManager
- 4. Проблема Detached объектов

## Глава 10: Spring Data JPA (Repository, Derived Methods, JPQL)

- 1. Иерархия Репозиториев
- 2. Derived Query Methods (Магия имен)
- 3. @Query и JPQL
- 4. Projections (Проекции) — Оптимизация

## Глава 11: Управление транзакциями (@Transactional)

- 1. Как это работает (Под капотом)
- 2. Propagation (Распространение транзакции)
- 3. Isolation (Уровни изоляции)
- 4. Rollback Rules (Правила отката) — Критический момент\!
- 5. Read Only Транзакции

## Глава 12: Миграция баз данных (Liquibase и Flyway)

- 1. Как это работает (Общий принцип)
- 2. Flyway (Простота и SQL)
- 3. Liquibase (Гибкость и Абстракция)
- 4. Золотые правила миграции

## Глава 13: Audit (Аудит данных) и Envers

- 1. Spring Data JPA Auditing (Базовый уровень)
- 2. Hibernate Envers (Полная история изменений)

## Глава 14: Object Mapping и MapStruct

- 1. Почему MapStruct?
- 2. Настройка (`pom.xml`)
- 3. Создание Маппера
- 4. Использование в Сервисе
- 5. Обновление существующего бина (`@MappingTarget`)

## Глава 15: Архитектура Spring MVC и Жизненный цикл запроса

- 1. Жизненный цикл HTTP-запроса (The Request Lifecycle)
- 2. @Controller vs @RestController
- 3. Практика: Пишем REST Controller
- 4. Разбор нюансов

## Глава 16: Обработка ошибок (ControllerAdvice и ErrorHandler)

- 1. Стандарт ответа об ошибке (Error DTO)
- 2. Глобальный обработчик (@RestControllerAdvice)
- 3. Валидация данных (@Valid) и её обработка

## Глава 17: Документация API (Swagger/OpenAPI и AsyncAPI)

- 1. Swagger (OpenAPI 3.0)
- 2. AsyncAPI (Документация событий)

## Глава 18: UI слой (Thymeleaf, WebJars, Static Resources)

- 1. Thymeleaf: "Натуральные шаблоны"
- 2. Static Resources (CSS, JS, Images)
- 3. WebJars (Библиотеки фронтенда через Maven)

## Глава 19: Асинхронность (@Async) и Планирование (@Scheduled)

- 1. Асинхронность (@Async)
- 2. Планирование задач (@Scheduled)

## Глава 20: Брокеры сообщений (Apache Kafka)

- 1. Конфигурация (JSON Serializer)
- 2. Producer (Отправка сообщений)
- 3. Consumer (@KafkaListener)
- 4. Consumer Groups (Масштабирование)
- 5. Кратко о JMS (@JmsListener)

## Глава 21: HTTP Клиенты (FeignClient vs WebClient)

- 1. Подключение и Настройка
- 2. Создание Клиента
- 3. Обработка ошибок (ErrorDecoder)
- 4. Feign vs WebClient (Что выбрать?)

## Глава 22: Продвинутое планирование (Quartz Scheduler)

- 1. Основные понятия Quartz
- 2. Подключение и Создание Job
- 3. Динамическое планирование (Programmatic Scheduling)
- 4. Хранение задач в БД (JobStore)

## Глава 23: Production Ready & Observability

- Часть 1: Spring Boot Actuator
- 3. Custom Health Indicator (Собственный Health Check)
- 4. Метрики (Micrometer)

## Глава 24: Продвинутое Логирование (MDC, SLF4J, Logback)

- 1. Основы SLF4J
- 2. Конфигурация (`logback-spring.xml`)
- 3. MDC (Mapped Diagnostic Context) — Главный секрет

## Глава 25: Безопасность соединения (SSL, HTTPS и SSL Bundles)

- 1. Keystore vs Truststore
- 2. Генерация сертификата (для локального теста)
- 3. SSL Bundles (Новый подход Spring Boot 3.1+)
- 4. Горячая перезагрузка (Hot Reloading)
- 5. Использование SSL Bundles в коде (RestTemplate)

## Глава 26: Архитектура Spring Security (AuthN, AuthZ и FilterChain)

- 1. Authentication vs Authorization
- 2. Как это работает: Filter Chain
- 3. Security Context Holder
- 4. Практика: Настройка в Spring Boot 3 (Lambda DSL)
- 5. UserDetailsService и UserDetails

## Глава 27: JWT (JSON Web Token) и Stateless Архитектура

- 1. Анатомия JWT
- 2. Реализация на Spring Boot

## Глава 28: Тестирование (JUnit 5, Mockito и @SpringBootTest)

- 1. Unit Testing: JUnit 5 + Mockito
- 2. Integration Testing: @SpringBootTest
- 3. Test Slices (Тестовые срезы)

## Глава 29: Testcontainers (Честные тесты с Docker)

- 1. Как это работает
- 2. Настройка (Spring Boot 3.1+)
- 3. Написание теста
- 4. Тестирование других сервисов (Redis, Kafka)
- 5. Оптимизация (Singleton Containers)

## Глава 30: Высокая производительность и Кэширование (Redis)

- 1. Подключение и Абстракция
- 2. Основные аннотации
- 3. Настройка Redis (Конфигурация)
- 4. Проблема: TTL (Time To Live) для разных кэшей
- 5. Частые ошибки (Anti-patterns)

## Глава 31: Docker и Deployment

- 1. "Наивный" Dockerfile
- 2. Spring Boot Layered Jar (Профессиональный подход)
- 3. Docker Compose (Оркестрация локально)
- 4. Graceful Shutdown (Аккуратное выключение)

## Глава 32: Архитектура Распределенных Систем

- Часть 1: Microservices Patterns (Spring Cloud)
- Часть 2: Kubernetes (K8s) для Java-разработчика
- Часть 3: System Design (Масштабирование Базы Данных)
- Часть 4: System Design (Идемпотентность)

## Глава 33: Корпоративные паттерны

- 1. CQRS (Command Query Responsibility Segregation)
- 2. Transactional Outbox (Проблема Dual Write)
- 3. Transactional Inbox (Идемпотентность на входе)
- 4. Saga Pattern (Распределенные транзакции)
- 5. Event Sourcing (ES)
