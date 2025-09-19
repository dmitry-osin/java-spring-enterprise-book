## Глава 23: Production Ready & Observability

### Часть 1: Spring Boot Actuator

Actuator добавляет в ваше приложение набор готовых HTTP-эндпоинтов для мониторинга и управления.

#### 1\. Подключение

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Как только вы добавили эту зависимость и запустили приложение, по адресу `/actuator` появляются служебные ручки.

Самые важные эндпоинты:

  * `/actuator/health`: Состояние здоровья (UP/DOWN). Используется Kubernetes для перезагрузки зависших подов.
  * `/actuator/info`: Информация о версии приложения (обычно берется из `git.properties`).
  * `/actuator/metrics`: Метрики (CPU, RAM, GC, HTTP-запросы).
  * `/actuator/env`: Просмотр всех настроек и профилей (опасно\!).
  * `/actuator/loggers`: Позволяет менять уровень логирования (DEBUG/INFO) **на лету** без перезагрузки\!

#### 2\. Безопасность и Настройка

По умолчанию открыт только `health`. Остальные скрыты, так как могут содержать пароли.
В `application.yml` мы открываем то, что нужно:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,metrics,prometheus" # prometheus - стандарт для графиков
  endpoint:
    health:
      show-details: always # Показывает детали (почему именно DOWN)
```

-----

### 3\. Custom Health Indicator (Собственный Health Check)

Spring сам проверяет БД и диск. Но что, если ваше приложение зависит от внешнего API (например, SMS-шлюза)? Если шлюз лежит, ваше приложение технически работает, но бизнес-функцию не выполняет.

Напишем свой индикатор здоровья.

```java
import org.springframework.boot.actuate.health.Health;
import org.springframework.boot.actuate.health.HealthIndicator;
import org.springframework.stereotype.Component;

@Component("smsGateway") // Имя бина появится в JSON
public class SmsServiceHealthIndicator implements HealthIndicator {

    @Override
    public Health health() {
        boolean isSmsServiceUp = checkExternalService();

        if (isSmsServiceUp) {
            // Возвращаем статус UP и любые полезные данные
            return Health.up()
                    .withDetail("latency", "120ms")
                    .withDetail("location", "us-east-1")
                    .build();
        } else {
            // Возвращаем DOWN. Kubernetes, увидев это, может перезагрузить под
            // или убрать его из балансировки.
            return Health.down()
                    .withDetail("error", "Connection timeout")
                    .build();
        }
    }

    private boolean checkExternalService() {
        // Реальная логика ping внешнего сервиса
        return true; 
    }
}
```

**Результат (`GET /actuator/health`):**

```json
{
  "status": "UP",
  "components": {
    "db": { "status": "UP" },
    "diskSpace": { "status": "UP" },
    "smsGateway": { 
        "status": "UP",
        "details": { "latency": "120ms" }
    }
  }
}
```

-----

### 4\. Метрики (Micrometer)

Энтерпрайз не смотрит логи, чтобы понять нагрузку. Он смотрит графики в **Grafana**. Данные для графиков поставляет Actuator через интерфейс **Micrometer**.

Представьте, что вы хотите считать количество созданных заказов.

```java
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final Counter orderCounter;

    // MeterRegistry — это фасад Micrometer. Spring сам подставит нужную реализацию
    // (например, PrometheusMeterRegistry).
    public OrderService(MeterRegistry registry) {
        // Создаем счетчик с именем "orders.created" и тегом "type"
        this.orderCounter = Counter.builder("orders.created")
                .description("Total number of orders created")
                .tag("region", "RU")
                .register(registry);
    }

    public void createOrder() {
        // Логика создания заказа...
        
        // Увеличиваем счетчик
        orderCounter.increment();
    }
}
```

Теперь в системе мониторинга (Prometheus) появится метрика `orders_created_total`, и вы сможете построить график продаж в реальном времени.

-----

### Итоги:

1.  **Actuator** — это "приборная панель" приложения.
2.  **Health Checks** критичны для Cloud/Kubernetes окружения. Пишите кастомные чеки для внешних зависимостей.
3.  **Metrics (Micrometer)** позволяют бизнесу видеть, что происходит, без копания в логах.