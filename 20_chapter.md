## Глава 20: Брокеры сообщений (Apache Kafka)

### 1\. Конфигурация (JSON Serializer)

Kafka работает с байтами. Чтобы передавать Java-объекты (DTO), их нужно сериализовать в JSON.

**Зависимость:**

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

**Настройка `application.yml`:**
Это "больное место" новичков. Если не настроить сериализаторы, получите ошибку `ClassCastException` или "мусор" в топике.

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092 # Адрес брокера
    consumer:
      group-id: my-app-group # Обязательно для консьюмера
      auto-offset-reset: earliest # Если подключились впервые, читать с начала
      # Превращаем байты из Kafka обратно в JSON
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        # Доверяем всем пакетам при десериализации (для безопасности можно ограничить)
        spring.json.trusted.packages: "*"
    producer:
      # Превращаем Java-объект в байты JSON
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
```

-----

### 2\. Producer (Отправка сообщений)

Для отправки используется бин **`KafkaTemplate`**.

```java
@Service
@RequiredArgsConstructor
public class OrderProducer {

    // K = String (ключ, например ID заказа), V = OrderEvent (наш DTO)
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public void sendOrderEvent(OrderEvent event) {
        System.out.println("Отправка события в Kafka: " + event);

        // 1. Асинхронная отправка
        // Метод возвращает CompletableFuture. Мы не ждем ответа брокера в этом потоке.
        var future = kafkaTemplate.send("orders-topic", event.getOrderId(), event);

        // 2. Callback (что делать, когда брокер ответил)
        future.whenComplete((result, exception) -> {
            if (exception != null) {
                System.err.println("Ошибка отправки: " + exception.getMessage());
                // Тут можно сохранить в БД "failed_events" для ретрая
            } else {
                System.out.println("Успешно записано в offset: " 
                    + result.getRecordMetadata().offset());
            }
        });
    }
}
```

-----

### 3\. Consumer (@KafkaListener)

Чтобы читать сообщения, достаточно одной аннотации. Spring сам создаст бесконечный цикл `poll()`, будет коммитить оффсеты и обрабатывать ошибки.

```java
@Service
public class OrderConsumer {

    // topics = имя топика
    // groupId = идентификатор группы консьюмеров (важно для масштабирования)
    @KafkaListener(topics = "orders-topic", groupId = "inventory-service")
    public void consume(OrderEvent event) {
        
        System.out.println("Получено событие: " + event);
        
        // ... Ваша бизнес логика (резервирование товара) ...
        
        // Если здесь вылетит Exception:
        // 1. По умолчанию Spring будет пытаться обработать сообщение снова (Retry).
        // 2. После N попыток сообщение будет просто пропущено (или отправлено в Dead Letter Topic, если настроено).
    }
}
```

-----

### 4\. Consumer Groups (Масштабирование)

Это фундаментальное понятие Kafka.
Зачем нужен `groupId`?

  * **Сценарий 1 (Распределение нагрузки):**
    Если вы запустите **3 экземпляра** сервиса "Склад" с **одним и тем же `groupId`**, Kafka разделит партиции топика между ними. Каждое сообщение обработает **только один** экземпляр.

  * **Сценарий 2 (Broadcasting/Fan-out):**
    Если вы хотите, чтобы сообщение получил и "Склад" (зарезервировать), и "Сервис уведомлений" (отправить SMS), вы запускаете их с **РАЗНЫМИ `groupId`**. Kafka доставит копию сообщения каждой группе.

-----

### 5\. Кратко о JMS (@JmsListener)

В вашем списке был **JMS**.
**JMS (Java Message Service)** — это стандарт Java EE (ActiveMQ, IBM MQ).
В Spring он работает **точно так же**, как Kafka, только аннотации чуть другие.

```java
// Отправка
jmsTemplate.convertAndSend("queue_name", message);

// Прием
@JmsListener(destination = "queue_name")
public void receive(String message) { ... }
```

**Отличие:** Kafka — это лог (сохраняет историю), JMS — это очередь (прочитал и удалил). Для энтерпрайза сегодня Kafka — стандарт №1.

-----

### Итоги:

1.  **Kafka** позволяет сервисам общаться асинхронно и надежно.
2.  **`KafkaTemplate`** отправляет сообщения (обязательно обрабатывайте `Future` на случай сбоев сети).
3.  **`@KafkaListener`** читает сообщения.
4.  Настройте **`JsonSerializer`**/**`JsonDeserializer`**, чтобы работать с Java-объектами, а не строками.