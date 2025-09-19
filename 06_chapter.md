## Глава 6: Conditional Annotations (Магия "Если")

### 1\. @ConditionalOnProperty (Самая популярная)

Эта аннотация проверяет настройки в `application.yml` (или `.properties`). Используется для **Feature Flags** — включения/выключения функционала через конфиг.

**Сценарий:** У нас есть рассылка Email. Мы хотим иметь возможность полностью отключить её на тестовом стенде, чтобы не спамить реальным людям.

**Конфиг (`application.yml`):**

```yaml
notifications:
  email:
    enabled: true  # Если false, бин даже не создастся
```

**Код:**

```java
@Service
// Бин создастся, только если notifications.email.enabled == true
// matchIfMissing = false означает: если настройки вообще нет в файле, считаем, что она false (бин не создаем)
@ConditionalOnProperty(
    prefix = "notifications.email", 
    name = "enabled", 
    havingValue = "true", 
    matchIfMissing = false
)
public class EmailSender {
    
    @PostConstruct
    public void init() {
        System.out.println(">>> EmailSender активирован!");
    }

    public void send(String msg) {
        System.out.println("Sending email: " + msg);
    }
}
```

Если вы поменяете в конфиге `enabled: false`, то при старте приложения строчка `>>> EmailSender активирован!` не появится. Бин не будет существовать в контексте. Попытка сделать `@Autowired EmailSender` приведет к ошибке `NoSuchBeanDefinitionException` (если не использовать `required=false`).

-----

### 2\. @ConditionalOnBean и @ConditionalOnMissingBean

Эти аннотации проверяют наличие **других бинов** в контексте. Это основа принципа **Convention over Configuration** (Соглашение важнее конфигурации).

  * **`@ConditionalOnBean(X.class)`**: Создай меня, только если бин X *уже существует*.
  * **`@ConditionalOnMissingBean(X.class)`**: Создай меня, только если бин X *еще НЕ существует*.

**Сценарий (Классика Spring Boot):**
Вы пишете библиотеку. Вы хотите предоставить пользователю "Дефолтный Сервис", но если пользователь захочет переопределить логику и создаст *свой* бин, ваш дефолтный должен "отойти в сторону" и не мешать.

```java
// Интерфейс
public interface ReportService {
    void makeReport();
}

// 1. Наша дефолтная реализация (запасной вариант)
@Component
@ConditionalOnMissingBean(ReportService.class) // <--- КЛЮЧЕВОЙ МОМЕНТ
public class DefaultReportService implements ReportService {
    @Override
    public void makeReport() {
        System.out.println("Стандартный отчет (Default)");
    }
}

// 2. Пользовательская реализация (Custom)
// Если раскомментировать этот бин, то DefaultReportService НЕ создастся!
/*
@Component
public class CustomReportService implements ReportService {
    @Override
    public void makeReport() {
        System.out.println("Уникальный отчет для клиента (Custom)");
    }
}
*/
```

**Как это работает:**

1.  Spring сканирует классы.
2.  Видит `DefaultReportService`, но видит условие "Только если нет других".
3.  Если `CustomReportService` есть в контексте -\> Default пропускается.
4.  Если `CustomReportService` нет -\> Default создается.

-----

### 3\. @ConditionalOnClass (Для библиотек)

Проверяет, есть ли определенный **Java-класс в classpath** (подключена ли библиотека в Maven/Gradle).

**Пример:**

```java
@Configuration
@ConditionalOnClass(name = "org.apache.kafka.clients.producer.KafkaProducer")
public class KafkaConfiguration {
    // Этот конфиг загрузится, только если программист добавил 
    // зависимость 'spring-kafka' в pom.xml
}
```

Именно так Spring Boot понимает: "О, я вижу классы Kafka в зависимостях, значит, надо настроить KafkaTemplate".

-----

### Практика: Mock vs Real Service (Энтерпрайз паттерн)

Частая задача: на `prod` мы ходим в реальную внешнюю систему (которая стоит денег или медленная), а на `dev` или в тестах мы хотим использовать быструю заглушку (Mock).

**Интерфейс:**

```java
public interface PaymentGateway {
    void pay(int amount);
}
```

**Реальный сервис (Prod):**

```java
@Service
@Profile("prod") // Аналог @Conditional, проверяющий активный профиль
public class StripePaymentGateway implements PaymentGateway {
    public void pay(int amount) {
        System.out.println("$$$ Списание " + amount + " через Stripe API");
    }
}
```

**Заглушка (Dev/Test):**

```java
@Service
// Создаем, если НЕ "prod"
@ConditionalOnProperty(name = "spring.profiles.active", havingValue = "prod", matchIfMissing = true, negate = true)
// Или проще через @Profile("!prod")
public class MockPaymentGateway implements PaymentGateway {
    public void pay(int amount) {
        System.out.println("[MOCK] Платеж " + amount + " прошел успешно (фейк)");
    }
}
```

*Примечание: `@Profile` — это на самом деле просто синтаксический сахар над `@Conditional(ProfileCondition.class)`.*

-----

### Итоги:

1.  **`@Conditional`** позволяет динамически управлять составом бинов.
2.  **`@ConditionalOnProperty`** — идеально для feature flags.
3.  **`@ConditionalOnMissingBean`** — позволяет создавать "дефолтные" бины, которые пользователь может переопределить.
4.  Если условие не выполнено, бин **не создается вообще**. Попытка его заинжектить вызовет ошибку, если не предусмотреть `required=false` или `Optional<Bean>`.