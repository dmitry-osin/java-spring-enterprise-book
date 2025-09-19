## Глава 5: SPEL и Работа с ресурсами (Resources)

### 1\. Spring Expression Language (SPEL)

SPEL — это мощный язык выражений, встроенный в Spring. Он позволяет вычислять значения **динамически** прямо внутри аннотаций (в основном в `@Value`) или в XML/Java конфигах.

Синтаксис SPEL всегда оборачивается в `#{ ... }`.
*Не путать с `${ ... }`, который просто читает property-файл.*

#### Что умеет SPEL?

1.  Обращаться к другим бинам и их полям.
2.  Вызывать методы.
3.  Выполнять математические и логические операции.
4.  Использовать регулярные выражения.

#### Примеры использования

Допустим, у нас есть системный бин `systemSettings`, который хранит текущие лимиты.

```java
@Component("sys")
public class SystemSettings {
    public int timeout = 5000;
    public boolean isMaintenanceMode() { return false; }
    public List<String> admins = List.of("admin", "root");
}
```

Теперь используем SPEL в другом сервисе:

```java
@Service
public class OrderService {

    // 1. Арифметика: Вычисляем значение на лету
    @Value("#{ 2 * 1024 }") // Результат: 2048
    private int bufferSize;

    // 2. Обращение к другому бину ('sys') и чтение его поля
    @Value("#{ sys.timeout + 1000 }") // Результат: 6000
    private int operationTimeout;

    // 3. Вызов метода и тернарный оператор (IF/ELSE)
    // Если maintenanceMode == true, ставим приоритет 0, иначе 10
    @Value("#{ sys.isMaintenanceMode() ? 0 : 10 }")
    private int currentPriority;

    // 4. Обращение к свойствам системы (Java System Properties)
    @Value("#{ systemProperties['user.language'] }")
    private String osLanguage;
    
    // 5. Работа с коллекциями: берем первый элемент списка админов
    @Value("#{ sys.admins[0] }")
    private String mainAdmin;

    public void printConfig() {
        System.out.println("Buffer: " + bufferSize);
        System.out.println("Timeout: " + operationTimeout);
        System.out.println("Admin: " + mainAdmin);
    }
}
```

**Где это реально нужно в Энтерпрайзе?**
Чаще всего SPEL используют в **Spring Security** (например, `@PreAuthorize("hasRole('ADMIN') && #order.owner == authentication.name")`) и в **Spring Integration/Batch** для условной маршрутизации.

-----

### 2\. Работа с Ресурсами (Resources)

В "голой" Java работа с файлами — это боль. Пути к файлам в Windows и Linux отличаются, а когда приложение упаковано в `.jar`, класс `java.io.File` вообще перестает работать (так как файл находится внутри архива).

Spring решает это через абстракцию `org.springframework.core.io.Resource`.

#### Основные префиксы (Протоколы)

Spring понимает, откуда грузить файл, по префиксу:

1.  **`classpath:`** (Самый важный) — Ищет файл внутри собранного приложения (в папке `src/main/resources`). Гарантирует работу и в IDE, и в JAR, и в Docker.
2.  **`file:`** — Ищет файл в реальной файловой системе ОС (например, `file:/etc/config/app.cfg`).
3.  **`http:` / `https:`** — Загружает файл по сети.

#### Как загрузить файл?

Самый удобный способ — внедрить `Resource` через `@Value`.

**Файл:** `src/main/resources/data/welcome.txt`

```text
Hello, Enterprise World!
This is a text file inside JAR.
```

**Код:**

```java
import org.springframework.core.io.Resource;
import org.springframework.util.FileCopyUtils; // Удобная утилита Spring
import java.io.IOException;
import java.nio.charset.StandardCharsets;

@Service
public class ResourceDemoService {

    // Spring сам найдет файл, создаст объект Resource и внедрит его
    @Value("classpath:data/welcome.txt")
    private Resource welcomeFile;

    // Можно внедрить файл с диска сервера
    // @Value("file:/var/logs/app.log")
    // private Resource externalLog;

    public void readContent() {
        try {
            // Проверка существования
            if (!welcomeFile.exists()) {
                System.out.println("Файл не найден!");
                return;
            }

            // ВАЖНО: Внутри JAR нельзя использовать getFile(), используем getInputStream()
            byte[] binaryData = FileCopyUtils.copyToByteArray(welcomeFile.getInputStream());
            String content = new String(binaryData, StandardCharsets.UTF_8);

            System.out.println("--- Содержимое файла ---");
            System.out.println(content);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

#### ResourceLoader

Если путь к файлу вы узнаете только **во время выполнения** (динамически), используйте интерфейс `ResourceLoader`.

```java
@Service
public class DynamicLoader {
    
    private final ResourceLoader resourceLoader;

    public DynamicLoader(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }

    public void load(String path) {
        // path может быть "classpath:..." или "http:..."
        Resource resource = resourceLoader.getResource(path);
        // ... работаем как выше
    }
}
```

-----

### Итоги Модуля 1 (Core)

Поздравляю\! Мы закрыли фундамент Spring Framework.
Вы теперь знаете:

1.  Как Spring создает объекты (**IoC**) и управляет их жизнью (**Lifecycle**).
2.  Как внедрять зависимости (**DI**) через конструктор.
3.  Как настраивать приложение через **Yaml**, **Profiles** и **@ConfigurationProperties**.
4.  Как использовать "магию" **SPEL** и работать с файлами через **Resources**.

-----