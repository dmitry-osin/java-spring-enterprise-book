## Глава 24: Продвинутое Логирование (MDC, SLF4J, Logback)

### 1\. Основы SLF4J

Вместо создания логгера вручную в каждом классе, мы используем Lombok аннотацию **`@Slf4j`**.

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

@Slf4j // Создает поле private static final Logger log
@Service
public class PaymentService {

    public void processPayment(String orderId) {
        // Уровни логирования (от "шумного" к критичному):
        log.trace("Вход в метод processPayment"); // Для глубокой отладки
        log.debug("Обработка заказа: {}", orderId); // {} - это плейсхолдер (быстрее, чем конкатенация строк!)
        log.info("Платеж успешно проведен");      // Штатная работа
        log.warn("Долгое время ответа от банка"); // Странно, но не упали
        log.error("Ошибка проведения платежа!", new RuntimeException("Timeout")); // Критично
    }
}
```

-----

### 2\. Конфигурация (`logback-spring.xml`)

Для серьезной настройки (ротация файлов, JSON-формат для ELK стека) `application.yml` недостаточно. Создаем файл `src/main/resources/logback-spring.xml`.

**Ключевые концепции:**

  * **Appender:** Куда писать (Консоль, Файл, Logstash, Slack).
  * **Encoder/Pattern:** В каком формате писать (`Дата [Поток] Уровень - Сообщение`).
  * **RollingPolicy:** Как архивировать старые логи (разбивать по дням или по размеру).

<!-- end list -->

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/app.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/app-%d{yyyy-MM-dd}.log</fileNamePattern>
            <maxHistory>30</maxHistory>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE" />
        <appender-ref ref="FILE" />
    </root>
    
    </configuration>
```

-----

### 3\. MDC (Mapped Diagnostic Context) — Главный секрет

Представьте ситуацию: 1000 пользователей одновременно делают запросы. В логах у вас "каша" из строк. Вы видите ошибку `NullPointerException`, но не понимаете, **какому именно пользователю** она прилетела и какие логи были *перед* ней в том же запросе.

**MDC** — это `ThreadLocal` мапа (Map), которая привязана к текущему потоку.
Если вы положите туда `requestId` в начале запроса, он автоматически добавится **во все** строки логов этого потока.

#### Шаг А. Создаем Фильтр

Фильтр перехватывает запрос до того, как он попадет в контроллер.

```java
import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.UUID;

@Component
public class RequestIdFilter extends OncePerRequestFilter {

    private static final String REQUEST_ID_KEY = "requestId";

    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        try {
            // 1. Генерируем уникальный ID для запроса (или берем из заголовка X-Request-ID)
            String requestId = request.getHeader("X-Request-ID");
            if (requestId == null) {
                requestId = UUID.randomUUID().toString();
            }

            // 2. Кладем в MDC. Теперь logback видит эту переменную.
            MDC.put(REQUEST_ID_KEY, requestId);
            
            // Добавим в хедер ответа, чтобы фронтенд тоже знал этот ID
            response.setHeader("X-Request-ID", requestId);

            // 3. Пропускаем запрос дальше (к контроллеру)
            filterChain.doFilter(request, response);

        } finally {
            // 4. ОЧЕНЬ ВАЖНО: Очищаем MDC после запроса.
            // Потоки в Tomcat переиспользуются (Thread Pool). 
            // Если не очистить, следующий запрос в этом потоке получит чужой ID.
            MDC.clear();
        }
    }
}
```

#### Шаг Б. Настраиваем паттерн лога

В `logback-spring.xml` добавляем `%X{requestId}`:

```xml
<pattern>%d [%thread] [%X{requestId}] %-5level %logger - %msg%n</pattern>
```

#### Результат

Теперь логи выглядят так:

```text
14:00:01 [http-nio-1] [a1b2-c3d4] INFO  UserService - Начинаем поиск пользователя
14:00:02 [http-nio-1] [a1b2-c3d4] DEBUG UserRepo - SQL: select * from users...
14:00:03 [http-nio-1] [a1b2-c3d4] ERROR OrderService - Ошибка создания заказа
```

Даже если параллельно другие потоки пишут логи, вы можете отфильтровать файл по `a1b2-c3d4` и увидеть полную историю **одного конкретного** запроса. Это делает отладку на продакшне возможной.

-----

### Итоги:

1.  Используйте **`@Slf4j`** и плейсхолдеры `{}`.
2.  Настраивайте **Logback** через XML для ротации файлов (чтобы не забить диск).
3.  **MDC** — обязательный инструмент. Всегда генерируйте уникальный `requestId` на входе в систему.