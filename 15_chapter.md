## Глава 15: Архитектура Spring MVC и Жизненный цикл запроса

### 1\. Жизненный цикл HTTP-запроса (The Request Lifecycle)

Понимание этого пути отличает профессионала, который может отладить ошибку `404` или `415`, от новичка.

Вот что происходит, когда клиент (Postman или Frontend) делает запрос `GET /users/1`:

1.  **Request:** Запрос прилетает в Tomcat (встроенный сервер), тот передает его в **DispatcherServlet**.
2.  **Handler Mapping (Карта маршрутов):** Главный сервлет спрашивает: *"Эй, кто у нас отвечает за адрес `/users/1`?"*. Spring сканирует все бины и находит метод с аннотацией `@GetMapping("/users/{id}")`.
3.  **Handler Adapter:** DispatcherServlet не вызывает метод контроллера напрямую. Он использует адаптер, который умеет "распаковать" HTTP-запрос в Java-аргументы (превратить JSON в объект, вытащить `id` из пути).
4.  **Controller Execution:** Выполняется **ваш код**.
      * Контроллер вызывает Сервис.
      * Сервис вызывает Репозиторий.
      * Данные возвращаются обратно.
5.  **Return Value:** Контроллер возвращает DTO (Java-объект).
6.  **HttpMessageConverter (Сериализация):** Так как мы делаем REST API, Spring не ищет HTML-шаблон. Он видит аннотацию `@ResponseBody` (она внутри `@RestController`) и понимает: *"Нужно превратить этот Java-объект в JSON"*. Для этого используется библиотека **Jackson**.
7.  **Response:** JSON улетает клиенту со статусом `200 OK`.

-----

### 2\. @Controller vs @RestController

  * **`@Controller`**: Классическая аннотация. Используется, когда мы отдаем HTML-страницы (Thymeleaf/JSP). Методы возвращают имя файла шаблона (String).
  * **`@RestController`**: Специализированная версия для API.
      * Это комбинация `@Controller` + `@ResponseBody`.
      * Методы возвращают **данные** (DTO), которые автоматически сериализуются в JSON/XML.

-----

### 3\. Практика: Пишем REST Controller

Создадим полноценный контроллер, разбирая основные способы передачи данных.

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import lombok.RequiredArgsConstructor;
import java.util.List;

@RestController // 1. Говорим Spring, что это бин и он обрабатывает HTTP
@RequestMapping("/api/v1/users") // 2. Базовый префикс для всех методов
@RequiredArgsConstructor
public class UserController {

    private final UserService userService; // Инжектим сервис

    // --- 1. GET: Получение ресурса ---
    
    // URL: GET /api/v1/users/5
    @GetMapping("/{id}") 
    public UserDto getUserById(@PathVariable("id") Long id) {
        // @PathVariable достает значение из пути URL
        return userService.findById(id);
    }

    // --- 2. Query Parameters (Параметры фильтрации) ---
    
    // URL: GET /api/v1/users?city=Moscow&age=25
    @GetMapping
    public List<UserDto> searchUsers(
            @RequestParam(value = "city", required = false) String city,
            @RequestParam(value = "age", defaultValue = "18") Integer age
    ) {
        // @RequestParam достает параметры после знака '?'
        return userService.search(city, age);
    }

    // --- 3. POST: Создание ресурса (Прием JSON) ---
    
    // URL: POST /api/v1/users
    // Body: { "name": "Ivan", "email": "ivan@mail.ru" }
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED) // Явно ставим статус 201 Created (по умолчанию 200)
    public UserDto createUser(@RequestBody CreateUserDto request) {
        // @RequestBody говорит Jackson'у: "Возьми JSON из тела запроса и преврати в Java-объект"
        return userService.create(request);
    }
    
    // --- 4. ResponseEntity: Полный контроль над ответом ---
    
    // Иногда нужно вернуть кастомный заголовок или разный статус в зависимости от условий
    @PutMapping("/{id}")
    public ResponseEntity<UserDto> updateUser(
            @PathVariable Long id, 
            @RequestBody UserDto updates
    ) {
        UserDto updated = userService.update(id, updates);
        
        return ResponseEntity
                .ok() // Статус 200
                .header("X-Custom-Header", "Update-Success") // Добавить заголовок
                .body(updated); // Тело ответа
    }
    
    // --- 5. DELETE: Удаление ---
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT) // 204 No Content (тела нет)
    public void deleteUser(@PathVariable Long id) {
        userService.delete(id);
    }
}
```

-----

### 4\. Разбор нюансов

#### @RequestBody и JSON

Когда вы пишете `@RequestBody UserDto dto`, работает "магия" библиотеки **Jackson**.

  * Jackson ищет сеттеры (`setName`) или конструктор в вашем классе `UserDto`.
  * Если в JSON есть поле, которого нет в классе -\> Ошибка (можно настроить игнор).
  * Если в JSON нет поля -\> будет `null`.

#### ResponseEntity vs Возврат объекта

  * Возвращать **Объект (`UserDto`)** проще и чище. Статус будет 200.
  * **`ResponseEntity<UserDto>`** используют, когда нужно динамически менять HTTP-статус (например, вернуть 404, если null) или добавить HTTP-заголовки/Cookies.

-----

### Итоги:

1.  **DispatcherServlet** — главный диспетчер запросов.
2.  **`@RestController`** — для REST API, возвращает данные (JSON).
3.  **`@PathVariable`** — для переменных в пути (`/users/5`).
4.  **`@RequestParam`** — для фильтров (`?name=Max`).
5.  **`@RequestBody`** — для получения JSON-объекта от клиента.