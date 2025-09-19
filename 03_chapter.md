## Глава 3: Конфигурация и Внедрение зависимостей (DI)

Мы разобрались, что такое бин и как он живет. Теперь главный вопрос: **как связать бины друг с другом?** Как сказать Spring'у: "В этот Сервис положи вот этот Репозиторий"?

В энтерпрайзе используется гибридный подход:

1.  **Annotation-based (`@Component`)** — для ваших собственных классов (90% кода).
2.  **Java-based (`@Bean`)** — для настройки сторонних библиотек (когда вы не можете поставить аннотацию над чужим классом).

### 1\. Стереотипные аннотации (Stereotypes)

Самая базовая аннотация — **`@Component`**. Она говорит Spring: "Создай из этого класса бин".
Но в реальном проекте мы используем её "детей" (специализированные аннотации), чтобы код был понятнее (семантика) и чтобы подключать дополнительную логику.

  * **`@Service`**: Помечаем слой бизнес-логики.
  * **`@Repository`**: Помечаем слой работы с БД (DAO).
      * *Фишка Spring:* Бросает специальные исключения (`DataAccessException`), оборачивая низкоуровневые SQL-ошибки.
  * **`@Controller` / `@RestController`**: Помечаем Web-слой (обработка HTTP).
  * **`@Configuration`**: Класс, содержащий методы с `@Bean`.

Для Spring все они — те же самые `@Component`, но для разработчика и некоторых пост-процессоров разница есть.

-----

### 2\. Типы внедрения зависимостей (Dependency Injection)

Допустим, у нас есть `UserService`, которому нужен `UserRepository`. Есть три способа внедрить зависимость.

#### А. Field Injection (Внедрение через поле) — ❌ Антипаттерн

Самый старый и краткий способ. Сейчас считается дурным тоном.

```java
@Service
public class UserService {
    @Autowired // Магия рефлексии
    private UserRepository repository; 
}
```

  * **Минусы:** Нельзя сделать поле `final` (иммутабельность), сложно тестировать (нужно поднимать контекст или использовать рефлексию в тестах), скрывает циклические зависимости.

#### Б. Setter Injection (Внедрение через сеттер) — ⚠️ Редко

Используется только для **опциональных** зависимостей.

```java
@Service
public class UserService {
    private UserRepository repository;

    @Autowired
    public void setRepository(UserRepository repository) {
        this.repository = repository;
    }
}
```

#### В. Constructor Injection (Внедрение через конструктор) — ✅ Best Practice

Стандарт современной разработки.

```java
@Service
public class UserService {
    // 1. Поле можно сделать final! Объект неизменяем.
    private final UserRepository repository;

    // 2. Если конструктор один, @Autowired писать НЕ ОБЯЗАТЕЛЬНО (начиная со Spring 4.3)
    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

  * **Плюсы:** Сразу видно все зависимости класса, поле `final`, легко писать Unit-тесты (`new UserService(new MockRepo())`).
  * *Tip:* Часто используют Lombok `@RequiredArgsConstructor`, чтобы не писать конструктор руками.

-----

### 3\. Разрешение конфликтов (@Primary и @Qualifier)

Что делать, если у вас есть **интерфейс** и **две реализации**? Spring запаникует (`NoUniqueBeanDefinitionException`), потому что не знает, какую внедрять.

#### Пример: Система уведомлений

**Интерфейс:**

```java
public interface Notifier {
    void send(String message);
}
```

**Реализация 1 (Email):**

```java
@Service("emailNotifier") // Можно явно задать имя бина
@Primary // <--- Этот бин будет выбираться ПО УМОЛЧАНИЮ
public class EmailNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("Email отправлен: " + message);
    }
}
```

**Реализация 2 (SMS):**

```java
@Service("smsNotifier")
public class SmsNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("SMS отправлено: " + message);
    }
}
```

**Клиент (Где используем):**

```java
@Service
public class NotificationService {

    private final Notifier defaultNotifier;
    private final Notifier smsNotifier;

    // Внедряем обе реализации
    public NotificationService(
            Notifier defaultNotifier, // Придет Email, так как он @Primary
            
            @Qualifier("smsNotifier") // Явно требуем SMS
            Notifier smsNotifier
    ) {
        this.defaultNotifier = defaultNotifier;
        this.smsNotifier = smsNotifier;
    }

    public void doWork() {
        defaultNotifier.send("Привет!"); // Уйдет на Email
        smsNotifier.send("Срочно!");     // Уйдет на SMS
    }
}
```

-----

### 4\. Component Scan (Сканирование пакетов)

Как Spring находит все эти `@Service` и `@Component`?
Он сканирует classpath.

Если вы используете **Spring Boot**, аннотация `@SpringBootApplication` автоматически включает сканирование в текущем пакете и **во всех вложенных подпакетах**.

Если вы ошибетесь с пакетами, бины не найдутся:

```text
com.example.app
├── MainApp.java (@SpringBootApplication)
├── services
│   └── UserService.java (Найдется ✅)
└── ..
```

Если вы вынесете класс ВНЕ пакета `com.example.app` (например, в `com.other`), Spring Boot его **не увидит** по умолчанию.

-----

### Итоги:

1.  Используйте **Constructor Injection** для обязательных зависимостей.
2.  Используйте **`@Service`, `@Repository`, `@Controller`** вместо простого `@Component` для ясности.
3.  Используйте **`@Primary`**, чтобы задать главный бин, и **`@Qualifier`**, чтобы выбрать конкретный, если реализаций несколько.
4.  Следите за структурой пакетов, чтобы `ComponentScan` видел ваши классы.