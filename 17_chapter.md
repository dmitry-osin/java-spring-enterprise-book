## Глава 17: Документация API (Swagger/OpenAPI и AsyncAPI)

### 1\. Swagger (OpenAPI 3.0)

**OpenAPI** — это стандарт описания REST API (какие есть урлы, какие типы данных).
**Swagger UI** — это веб-интерфейс, который читает эту спецификацию и рисует красивую страницу, где можно нажать кнопку "Try it out" и сделать запрос.

#### Шаг А. Подключение (SpringDoc)

Внимание\! Старая библиотека **Springfox** (которая была популярна 5 лет назад) — **мертва**. В Spring Boot 3 используется **SpringDoc**.

Добавляем в `pom.xml`:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.2.0</version>
</dependency>
```

Этого уже достаточно\! Запустите приложение и перейдите по адресу:
`http://localhost:8080/swagger-ui/index.html`
Вы увидите все свои контроллеры.

#### Шаг Б. Настройка описания (Config)

Чтобы шапка документации выглядела профессионально (название проекта, контакты), добавим конфиг.

```java
import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.Contact;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class OpenApiConfig {

    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
                .info(new Info()
                        .title("Corporate User API")
                        .version("1.0.0")
                        .description("API для управления сотрудниками и отделами")
                        .contact(new Contact()
                                .name("Support Team")
                                .email("help@corp.com")));
    }
}
```

#### Шаг В. Аннотации в Контроллере

По умолчанию Swagger генерирует документацию на основе имен методов. Но "createUser" ни о чем не говорит внешнему клиенту. Нужно добавить описания.

```java
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.media.Schema;

@RestController
@RequestMapping("/api/v1/users")
@Tag(name = "Пользователи", description = "Методы для работы с сотрудниками") // Группировка в UI
public class UserController {

    @PostMapping
    @Operation(
        summary = "Создание нового пользователя",
        description = "Создает запись в БД и отправляет приветственное письмо"
    )
    @ApiResponse(responseCode = "201", description = "Успешно создано")
    @ApiResponse(responseCode = "400", description = "Ошибка валидации (неверный email)")
    public UserDto createUser(@RequestBody CreateUserDto dto) {
        return userService.create(dto);
    }
}
```

Также полезно аннотировать DTO, чтобы клиент знал формат полей:

```java
@Schema(description = "DTO для создания пользователя")
public class CreateUserDto {

    @Schema(description = "Полное имя", example = "Иван Иванов")
    private String name;

    @Schema(description = "Корпоративная почта", example = "ivan@corp.com")
    private String email;
}
```

-----

### 2\. AsyncAPI (Документация событий)

Если Swagger — это стандарт для HTTP (Синхронно), то **AsyncAPI** — это стандарт для **событийных архитектур** (Kafka, RabbitMQ, WebSockets).

Когда микросервисов сотни, и они общаются через Kafka, никто не знает: "В какой топик слать сообщение? Какой JSON там ждут?".

#### Как это работает в Spring?

Для Spring Boot существует библиотека **Springwolf** (аналог SpringDoc, но для AsyncAPI). Она сканирует ваши `@KafkaListener` и генерирует документацию.

**Зависимость:**

```xml
<dependency>
    <groupId>io.github.springwolf</groupId>
    <artifactId>springwolf-kafka</artifactId>
    <version>0.16.0</version>
</dependency>
```

**Аннотации (над листенером Kafka):**

```java
import io.github.springwolf.core.asyncapi.annotations.AsyncListener;
import io.github.springwolf.core.asyncapi.annotations.AsyncOperation;
import io.github.springwolf.core.asyncapi.annotations.KafkaAsyncOperationBinding;

@Component
public class UserEventsListener {

    @KafkaListener(topics = "user-created-events")
    @AsyncListener(
        operation = @AsyncOperation(
            channelName = "user-created-events",
            description = "Слушает события создания новых пользователей для отправки SMS"
        )
    )
    public void handleUserCreated(UserCreatedEvent event) {
        // ...
    }
}
```

После запуска Springwolf создаст HTML-страницу (похожую на Swagger), где будут расписаны все топики, форматы сообщений и примеры Payload.

-----

### Итоги:

1.  **Swagger (SpringDoc)** — обязательный стандарт для REST API.
2.  **Code-First подход:** Вы пишете аннотации в Java, документация генерируется сама. Это гарантирует, что она не устареет.
3.  **AsyncAPI (Springwolf)** — набирающий популярность стандарт для документирования Kafka/RabbitMQ.