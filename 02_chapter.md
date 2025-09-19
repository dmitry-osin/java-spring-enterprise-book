## Глава 2: Жизненный цикл бина (Bean Lifecycle)

В обычном Java (вне фреймворков) жизнь объекта проста: `new` (создание) -\> использование -\> сборщик мусора (GC).

В **Spring** всё сложнее. Контейнер берет на себя управление бином, и между "вызовом конструктора" и "готовностью к работе" происходит магия. Понимание этого процесса критично, чтобы не получить `NullPointerException` при запуске.

### Почему недостаточно конструктора?

Самая частая ошибка новичка:

```java
@Component
public class UserService {
    @Autowired
    private UserRepository repository;

    public UserService() {
        // ОШИБКА! repository здесь еще равен null.
        // Spring сначала вызывает конструктор, а только ПОТОМ внедряет зависимости.
        repository.findAll(); 
    }
}
```

Чтобы выполнить логику, требующую зависимостей (например, загрузить кэш из БД при старте), нам нужны специальные методы жизненного цикла.

-----

### Этапы жизни Singleton-бина

1.  **Instantiation (Создание экземпляра):** Spring вызывает конструктор класса.
2.  **Populate Properties (Внедрение зависимостей):** Spring находит все `@Autowired` и заполняет поля.
3.  **Initialization (Инициализация):**
      * Вызываются методы, помеченные **`@PostConstruct`**.
      * (Здесь бин полностью готов к работе).
4.  **Usage (Использование):** Приложение работает, бин обрабатывает запросы.
5.  **Destruction (Уничтожение):**
      * При закрытии контекста (`context.close()`) вызываются методы **`@PreDestroy`**.

-----

### Практика: @PostConstruct и @PreDestroy

Для работы этих аннотаций в современных версиях Java/Spring нужна зависимость `jakarta.annotation-api` (обычно есть в `spring-boot-starter`).

Напишем симулятор "Сетевого соединения", которое нужно открыть при старте и корректно закрыть при остановке.

#### 1\. Класс с логикой жизненного цикла

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.stereotype.Component;

@Component
public class NetworkConnection {

    private String connectionStatus;

    // 1. КОНСТРУКТОР
    public NetworkConnection() {
        System.out.println("1. [Constructor] Вызван конструктор. Объект создан в памяти.");
        // Здесь нельзя обращаться к @Autowired полям!
        this.connectionStatus = "DISCONNECTED";
    }

    // 2. ИНИЦИАЛИЗАЦИЯ
    // Этот метод Spring вызовет САМ сразу после того, как внедрит все зависимости.
    @PostConstruct
    public void init() {
        System.out.println("2. [@PostConstruct] Начинаем установку соединения...");
        // Симуляция бурной деятельности (подключение к БД, чтение файла настроек)
        this.connectionStatus = "CONNECTED";
        System.out.println("   >>> Соединение установлено! Готов к работе.");
    }

    // БИЗНЕС-ЛОГИКА
    public void sendMessage(String msg) {
        System.out.println("   [Logic] Отправка сообщения: " + msg + " (Статус: " + connectionStatus + ")");
    }

    // 3. УНИЧТОЖЕНИЕ
    // Вызывается перед тем, как бин будет удален из контейнера (обычно при остановке приложения).
    @PreDestroy
    public void cleanup() {
        System.out.println("3. [@PreDestroy] Закрываем соединение...");
        this.connectionStatus = "DISCONNECTED";
        System.out.println("   >>> Ресурсы освобождены.");
    }
}
```

#### 2\. Конфигурация и Запуск

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "com.example") // Сканируем пакет с NetworkConnection
public class AppConfig {
    // Бин создастся автоматически благодаря @Component и @ComponentScan
}

public class Main {
    public static void main(String[] args) {
        // Поднимаем контекст
        AnnotationConfigApplicationContext context = 
                new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println("--- Приложение запущено ---");

        // Получаем бин и работаем
        NetworkConnection net = context.getBean(NetworkConnection.class);
        net.sendMessage("Привет, мир!");

        System.out.println("--- Остановка приложения ---");
        
        // Важно! Закрываем контекст, чтобы сработал @PreDestroy
        context.close(); 
    }
}
```

### Результат в консоли:

```text
1. [Constructor] Вызван конструктор. Объект создан в памяти.
2. [@PostConstruct] Начинаем установку соединения...
   >>> Соединение установлено! Готов к работе.
--- Приложение запущено ---
   [Logic] Отправка сообщения: Привет, мир! (Статус: CONNECTED)
--- Остановка приложения ---
3. [@PreDestroy] Закрываем соединение...
   >>> Ресурсы освобождены.
```

-----

### Важный нюанс: Prototype Scope

Как мы говорили ранее, бины со скоупом **Prototype** создаются каждый раз заново.
У них есть важная особенность в жизненном цикле:

1.  Создание (Constructor) — **Есть**.
2.  Внедрение зависимостей (DI) — **Есть**.
3.  `@PostConstruct` — **ЕСТЬ**.
4.  `@PreDestroy` — **НЕТ\!**

**Почему?** Spring отдает вам прототип и "умывает руки". Он не хранит ссылку на этот объект, иначе память бы быстро закончилась (Memory Leak). Поэтому он не знает, когда вы перестали использовать объект, и не может вызвать метод уничтожения.

**Правило:** Если вы используете Prototype-бины, которые занимают ресурсы (файлы, сокеты), вы обязаны освобождать эти ресурсы вручную.

-----

### Итоги:

1.  Никогда не используйте сложную логику инициализации в **Конструкторе**, если она зависит от `@Autowired` полей или конфигурации.
2.  Используйте **`@PostConstruct`** для логики "после старта" (заполнение кэшей, прогрев соединений).
3.  Используйте **`@PreDestroy`** для "мягкого выключения" (закрытие потоков, сброс буферов).
4.  Для **Prototype** бинов `@PreDestroy` не работает.