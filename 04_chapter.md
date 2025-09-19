## Глава 4: Внешняя конфигурация (External Configuration)

### 1\. Yaml vs Properties

Традиционно в Java использовали `.properties` файлы.

```properties
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/db
app.service.timeout=5000
```

В современном мире стандартом стал **YAML (`.yml`)**. Он читабельнее, поддерживает иерархию и списки.
Тот же конфиг в YAML:

```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/db
app:
  service:
    timeout: 5000
    retry-attempts: [1, 3, 5] # Списки удобнее писать в YAML
```

*Совет:* Приучайтесь сразу писать в YAML.

-----

### 2\. Spring Profiles (Профили)

Профили позволяют иметь разные наборы настроек для разных сред (Local, Dev, Test, Prod).

Как это работает:

1.  **`application.yml`** — Общие настройки (базовые).
2.  **`application-{profile}.yml`** — Настройки конкретного профиля (переопределяют общие).

**Пример структуры:**

  * `application.yml`: (Общее имя приложения, дефолтные таймауты)
  * `application-dev.yml`: (URL базы данных `localhost`, логирование `DEBUG`)
  * `application-prod.yml`: (URL базы данных боевого сервера, логирование `ERROR`)

**Активация профиля:**
При запуске приложения вы указываете активный профиль:
`-Dspring.profiles.active=prod`

-----

### 3\. Чтение настроек: Способ А — `@Value`

Простой способ внедрить одиночное значение.

**В `application.yml`:**

```yaml
custom:
  welcome-message: "Привет, Сотрудник!"
```

**В коде:**

```java
@Service
public class WelcomeService {

    // Внедряем значение по ключу
    @Value("${custom.welcome-message}")
    private String message;

    // Можно указать дефолтное значение через двоеточие, если ключа нет в конфиге
    @Value("${custom.retry:3}") 
    private int retryCount;

    public void sayHello() {
        System.out.println(message); // Выведет "Привет, Сотрудник!"
    }
}
```

  * **Минусы:**
      * Нет проверки типов на этапе компиляции.
      * Если настроек много, класс засоряется аннотациями `@Value`.
      * Сложно группировать настройки.

-----

### 4\. Чтение настроек: Способ Б — `@ConfigurationProperties` (Enterprise Way)

Это профессиональный подход: маппинг части YAML-файла на Java-класс (POJO). Это дает **типобезопасность** (Type Safety) и автодополнение в IDE.

Допустим, нам нужно настроить интеграцию с платежным шлюзом.

**В `application.yml`:**

```yaml
payment:
  gateway:
    url: https://api.stripe.com
    api-key: secret_12345
    timeout-ms: 2000
    enabled: true
```

**Создаем класс настроек:**

```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;
import lombok.Data; // Lombok генерирует геттеры и сеттеры

@Data // Обязательны геттеры и сеттеры!
@Component // Делаем бином, чтобы инжектить в другие места
@ConfigurationProperties(prefix = "payment.gateway") // Связываем с веткой YAML
public class PaymentProperties {
    private String url;
    private String apiKey;
    private int timeoutMs;
    private boolean enabled;
}
```

*Примечание: Чтобы IDE подсказывала вам ключи в YAML файле на основе этого класса, нужно добавить зависимость `spring-boot-configuration-processor` в `pom.xml`.*

**Использование в Сервисе:**

```java
@Service
@RequiredArgsConstructor // Lombok конструктор
public class PaymentService {

    // Внедряем не @Value, а целый объект настроек!
    private final PaymentProperties properties;

    public void pay() {
        if (!properties.isEnabled()) {
            return;
        }
        System.out.println("Connecting to: " + properties.getUrl());
        System.out.println("Timeout: " + properties.getTimeoutMs());
    }
}
```

### Главный плюс `@ConfigurationProperties`

Spring автоматически преобразует типы. Если в YAML написано "2000" (строка), а в классе `int`, он преобразует сам. Он также умеет маппить списки, Map'ы и вложенные объекты.

-----

### 5\. Приоритет конфигурации (Externalized Configuration Hierarchy)

Что будет, если настройка есть и в файле, и в переменных окружения? Spring Boot имеет строгий порядок приоритетов (сверху вниз — важные побеждают):

1.  **Аргументы командной строки** (Command Line Args).
2.  **Переменные окружения OS** (Environment Variables) — *Главный способ в Kubernetes/Docker\!*
3.  **Config Server** (в микросервисах).
4.  **Профильные конфиги** (`application-prod.yml`).
5.  **Общий конфиг** (`application.yml`).

**Пример из жизни:**
В коде (в `application.yml`) пароль базы данных — пустая заглушка.
А настоящий пароль прилетает из **Переменной окружения** `SPRING_DATASOURCE_PASSWORD` при запуске Docker-контейнера. Это безопасно, так как пароль не хранится в Git.

-----

### Итоги:

1.  Используйте **YAML** вместо properties.
2.  Используйте **`@ConfigurationProperties`** для группировки настроек (это чище и надежнее).
3.  **Профили** разделяют настройки для локальной разработки и боевого сервера.
4.  Секреты (пароли) никогда не храните в файлах в репозитории, передавайте их через **Environment Variables**.