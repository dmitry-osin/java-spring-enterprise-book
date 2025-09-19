## Глава 32: Архитектура Распределенных Систем

В монолите всё просто: один процесс, одна база данных.
В микросервисах у нас десятки процессов, сеть ненадежна, базы разделены, и всё это нужно как-то координировать.

### Часть 1: Microservices Patterns (Spring Cloud)

Spring Cloud — это набор инструментов, который решает главные боли распределенных систем:

1.  **Routing:** Как попасть в нужный сервис? (Gateway)
2.  **Resilience:** Что делать, если сервис упал? (Circuit Breaker)
3.  **Discovery:** Где находится сервис? (Service Discovery)

#### 1\. API Gateway (Spring Cloud Gateway)

В микросервисной архитектуре фронтенд не должен знать адреса всех 50 сервисов (`user-service:8081`, `order-service:8082`). Он должен знать **одну точку входа**.

**API Gateway** — это "вахтер". Он принимает все запросы, проверяет авторизацию (JWT) и маршрутизирует их дальше.

[Image of API Gateway pattern architecture]

**Конфигурация (`application.yml`):**

```yaml
spring:
  cloud:
    gateway:
      routes:
        # Маршрут к сервису пользователей
        - id: user-service
          uri: lb://user-service # lb = Load Balancer (балансировка нагрузки)
          predicates:
            - Path=/api/v1/users/** # Если путь начинается так...
          filters:
            - RemoveRequestHeader=Cookie # Можно удалять/добавлять заголовки

        # Маршрут к сервису заказов
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
```

#### 2\. Circuit Breaker (Resilience4j)

Представьте цепочку: `Shop -> OrderService -> InventoryService -> Warehouse (Legacy)`.
Если старый `Warehouse` зависнет, он потянет за собой `Inventory`, тот потянет `Order`, и весь магазин встанет.

Паттерн **Circuit Breaker ("Предохранитель")** следит за ошибками.

  * **CLOSED (Норма):** Запросы идут.
  * **OPEN (Сбой):** Если 50% запросов упали, предохранитель "выбивает". Запросы к сервису **мгновенно** отбиваются ошибкой, не нагружая систему ожиданием.
  * **HALF-OPEN (Проверка):** Через время пропускает 1 запрос. Если ок — закрывается обратно.

**Код (с использованием Resilience4j):**

```java
@Service
@RequiredArgsConstructor
public class InventoryClient {

    private final RestTemplate restTemplate;

    // name = имя настройки в yaml
    // fallbackMethod = какой метод вызвать, если предохранитель выбило
    @CircuitBreaker(name = "warehouse", fallbackMethod = "getDefaultStock")
    public int getStock(String productId) {
        // Если этот вызов будет падать или тормозить...
        return restTemplate.getForObject("http://warehouse/stock/" + productId, Integer.class);
    }

    // Fallback метод (должен совпадать по сигнатуре)
    public int getDefaultStock(String productId, Throwable t) {
        log.warn("Warehouse недоступен: {}", t.getMessage());
        return 0; // Возвращаем заглушку, чтобы не ломать весь процесс
    }
}
```

-----

### Часть 2: Kubernetes (K8s) для Java-разработчика

Kubernetes — это ОС для кластера. Вам не нужно быть DevOps-инженером, но вы обязаны знать, как ваше Spring-приложение взаимодействует с K8s.

Главная точка соприкосновения — **Probes (Пробы)**.

#### Liveness vs Readiness Probes

K8s постоянно спрашивает ваше приложение: "Ты живой?"
Java-приложения стартуют медленно (Spring context поднимается 10-30 секунд).

1.  **Liveness Probe (Жив ли процесс?):**
      * K8s спрашивает: "Нужно ли тебя перезагрузить?"
      * Если проверка упала (Deadlock, OutOfMemory) — K8s убьет под и создаст новый.
2.  **Readiness Probe (Готов ли принимать трафик?):**
      * K8s спрашивает: "Можно ли слать тебе пользователей?"
      * Пока Spring Context не поднялся и БД не подключилась, эта проба должна отвечать `false`. Иначе пользователи получат 500 ошибку.

**Интеграция Spring Boot Actuator и K8s:**

Вам не нужно писать это руками. Actuator делает это за вас.

**`application.yml`:**

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true # Включает спец. эндпоинты для K8s
```

**`deployment.yaml` (манифест K8s):**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-spring-app
spec:
  replicas: 3 # Запустить 3 экземпляра
  template:
    spec:
      containers:
        - name: java-app
          image: my-repo/app:v1
          ports:
            - containerPort: 8080
          # Настройка проб (ссылаемся на Actuator!)
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 15
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
```

-----

### Часть 3: System Design (Масштабирование Базы Данных)

Когда у вас миллионы пользователей, одна база данных (Master) не справится с нагрузкой.
Классическое решение — **Replication (Репликация)**.

  * **Master (Leader):** Принимает операции записи (INSERT, UPDATE).
  * **Slave (Replica):** Копия мастера. Принимает операции чтения (SELECT).

#### Как настроить это в Spring? (AbstractRoutingDataSource)

Spring умеет сам направлять `@Transactional(readOnly = true)` на реплику, а обычные транзакции — на мастер.

**Концепт реализации:**

1.  Определяем два DataSource: `masterDataSource` и `slaveDataSource`.
2.  Создаем маршрутизатор:

<!-- end list -->

```java
public class ReplicationRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        // Если транзакция read-only -> возвращаем ключ SLAVE
        if (TransactionSynchronizationManager.isCurrentTransactionReadOnly()) {
            return "SLAVE";
        }
        // Иначе -> MASTER
        return "MASTER";
    }
}
```

3.  В конфигурации:

<!-- end list -->

```java
@Bean
public DataSource dataSource() {
    ReplicationRoutingDataSource routingDataSource = new ReplicationRoutingDataSource();
    
    Map<Object, Object> dataSources = new HashMap<>();
    dataSources.put("MASTER", masterDataSource());
    dataSources.put("SLAVE", slaveDataSource());
    
    routingDataSource.setTargetDataSources(dataSources);
    routingDataSource.setDefaultTargetDataSource(masterDataSource());
    
    return routingDataSource;
}
```

Теперь, когда вы пишете:

```java
@Transactional(readOnly = true)
public List<User> getUsers() { ... }
```

Нагрузка автоматически уходит на реплику, разгружая основной сервер.

-----

### Часть 4: System Design (Идемпотентность)

**Проблема:**
Пользователь нажимает "Оплатить". Интернет лагает. Клиент не получает ответ и нажимает "Оплатить" второй раз.
**Результат:** Деньги списались дважды.

В распределенных системах мы должны гарантировать **Идемпотентность** — свойство, когда повторный вызов того же запроса не меняет состояние системы.

**Решение: Idempotency Key.**

1.  Клиент генерирует уникальный ID (UUID) при нажатии кнопки.
2.  Шлет заголовок: `Idempotency-Key: 123-abc`.
3.  Сервер проверяет: "Я уже видел этот ключ?"
      * **Да:** Возвращает сохраненный результат прошлого выполнения (не списывает деньги снова\!).
      * **Нет:** Выполняет операцию и сохраняет ключ + результат в Redis (на 24 часа).

**Пример реализации (Псевдокод):**

```java
@PostMapping("/pay")
public PaymentResponse pay(@RequestHeader("Idempotency-Key") String key, 
                           @RequestBody PaymentRequest request) {
    
    // 1. Проверка в Redis
    if (redis.hasKey(key)) {
        return redis.get(key); // Вернуть старый ответ
    }

    // 2. Блокировка (на случай если два запроса пришли одновременно)
    if (!redis.lock(key)) {
        throw new ConflictException("Запрос уже обрабатывается");
    }

    try {
        // 3. Реальная бизнес-логика
        PaymentResponse response = paymentService.process(request);
        
        // 4. Сохранение результата
        redis.save(key, response, Duration.ofHours(24));
        return response;
        
    } finally {
        redis.unlock(key);
    }
}
```

-----