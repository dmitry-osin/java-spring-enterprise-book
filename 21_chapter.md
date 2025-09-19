## Глава 21: HTTP Клиенты (FeignClient vs WebClient)

### 1\. Подключение и Настройка

Feign входит в экосистему **Spring Cloud**, поэтому версии зависимостей здесь важны (нужен BOM - Bill of Materials).

**В `pom.xml`:**

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

**В Main классе:**
Обязательно включите сканирование клиентов\!

```java
@SpringBootApplication
@EnableFeignClients // <--- Без этого работать не будет
public class App { ... }
```

-----

### 2\. Создание Клиента

Представьте, что вы хотите вызвать метод `GET /api/v1/users/{id}` у другого микросервиса (User Service).

Вместо написания HTTP-запроса руками, вы пишете **Интерфейс**:

```java
import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;

// name: Имя сервиса (для Service Discovery, например Eureka)
// url: Прямой адрес (используется, если нет Eureka/Kubernetes service discovery)
@FeignClient(name = "user-service", url = "${external.user-service.url}")
public interface UserClient {

    // Выглядит 1-в-1 как метод в Контроллере!
    // Feign возьмет этот маппинг и сделает реальный HTTP запрос.
    @GetMapping("/api/v1/users/{id}")
    UserDto getUserById(@PathVariable("id") Long id);
    
    @PostMapping("/api/v1/users")
    UserDto createUser(@RequestBody CreateUserDto dto);
}
```

**Использование:**

```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final UserClient userClient; // Spring создал прокси и внедрил его

    public void createOrder(Long userId) {
        // Вызываем как обычный Java-метод. 
        // В этот момент летит HTTP запрос на http://localhost:8081/api/v1/users/5
        UserDto user = userClient.getUserById(userId);
        
        if (user.isBlocked()) {
            throw new RuntimeException("User is blocked");
        }
    }
}
```

-----

### 3\. Обработка ошибок (ErrorDecoder)

Что произойдет, если User Service вернет **404 Not Found**?
По умолчанию Feign бросит исключение `FeignException.NotFound`.
Это плохо, потому что ваша бизнес-логика засоряется техническими деталями HTTP.

Мы можем перехватывать ошибки и превращать их в наши понятные исключения.

```java
import feign.Response;
import feign.codec.ErrorDecoder;
import org.springframework.context.annotation.Bean;

public class FeignConfig {

    @Bean
    public ErrorDecoder errorDecoder() {
        return new CustomErrorDecoder();
    }
}

public class CustomErrorDecoder implements ErrorDecoder {
    @Override
    public Exception decode(String methodKey, Response response) {
        
        switch (response.status()) {
            case 400:
                return new BadRequestException("Некорректный запрос к внешнему сервису");
            case 404:
                // Превращаем HTTP 404 в наше бизнес-исключение
                return new UserNotFoundException("Пользователь не найден во внешней системе");
            default:
                return new Exception("Общая ошибка Feign");
        }
    }
}
```

-----

### 4\. Feign vs WebClient (Что выбрать?)

В Spring Boot 3 и мире реактивного программирования (`Spring WebFlux`) набирает популярность **WebClient**.

  * **Feign:** Блокирующий (Blocking). Поток ждет, пока придет ответ. Простой, удобный, идеально для обычного Spring MVC.
  * **WebClient:** Неблокирующий (Non-blocking). Поток освобождается. Сложный, требует понимания `Mono/Flux`.

**Тренд:** Если у вас обычный проект на Spring MVC — используйте **Feign**. Если вы пишете High-Load на Spring WebFlux — используйте **WebClient**.

Пример WebClient (просто для справки):

```java
WebClient client = WebClient.create("http://user-service");
UserDto user = client.get()
    .uri("/users/{id}", id)
    .retrieve()
    .bodyToMono(UserDto.class)
    .block(); // .block() делает его синхронным, как Feign
```

-----

### Итоги:

1.  **FeignClient** позволяет вызывать внешние API, описывая их как Java-интерфейсы.
2.  Это убирает 90% шаблонного кода по сравнению с `RestTemplate`.
3.  Используйте **ErrorDecoder**, чтобы транслировать HTTP-коды ошибок в ваши Exception-классы.
4.  Настраивайте **Timeouts** (таймауты) в `application.yml`, иначе зависший внешний сервис повесит и ваше приложение.