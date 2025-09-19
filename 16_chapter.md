## Глава 16: Обработка ошибок (ControllerAdvice и ErrorHandler)

### 1\. Стандарт ответа об ошибке (Error DTO)

Сначала договоримся, в каком формате мы будем отдавать ошибки. Фронтенду нужен JSON с понятной структурой.

```java
import lombok.AllArgsConstructor;
import lombok.Data;
import java.time.LocalDateTime;

@Data
@AllArgsConstructor
public class ApiError {
    private int statusCode;       // Например, 404
    private String message;       // "Пользователь с id=5 не найден"
    private LocalDateTime timestamp; // Когда случилось
}
```

-----

### 2\. Глобальный обработчик (@RestControllerAdvice)

Мы создаем специальный класс, помеченный `@RestControllerAdvice`. Это компонент, который "слушает" все исключения, вылетающие из **любого** контроллера.

Если в контроллере вылетит ошибка, она полетит вверх по стеку. Если её никто не поймает, она попадет сюда.

```java
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import jakarta.persistence.EntityNotFoundException; // Или ваше кастомное исключение
import java.time.LocalDateTime;

@RestControllerAdvice // Это "Аспект", который оборачивает все контроллеры
public class GlobalExceptionHandler {

    // 1. Ловим конкретную ошибку бизнес-логики (404 Not Found)
    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<ApiError> handleEntityNotFound(EntityNotFoundException ex) {
        
        ApiError error = new ApiError(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now()
        );
        
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }

    // 2. Ловим ошибку некорректных аргументов (400 Bad Request)
    // Например, если пользователь передал id="abc" (строку) вместо числа
    @ExceptionHandler(NumberFormatException.class)
    public ResponseEntity<ApiError> handleNumberFormat(NumberFormatException ex) {
        
        ApiError error = new ApiError(
            HttpStatus.BAD_REQUEST.value(),
            "Некорректный формат числа: " + ex.getMessage(),
            LocalDateTime.now()
        );
        
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }

    // 3. Catch-All: Ловим всё остальное (500 Internal Server Error)
    // Это страховка на случай NullPointerException или падения БД
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleGeneralException(Exception ex) {
        
        // ВАЖНО: Тут обязательно логируем ошибку, чтобы админ видел в консоли
        System.err.println("CRITICAL ERROR: " + ex.getMessage());
        ex.printStackTrace();

        ApiError error = new ApiError(
            HttpStatus.INTERNAL_SERVER_ERROR.value(),
            "Внутренняя ошибка сервера. Обратитесь к администратору.", // Не показываем детали клиенту!
            LocalDateTime.now()
        );
        
        return new ResponseEntity<>(error, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}
```

-----

### 3\. Валидация данных (@Valid) и её обработка

Самая частая ошибка в API — клиент прислал кривой JSON (пустой email, отрицательный возраст).
Spring имеет мощный механизм валидации (**Bean Validation / Hibernate Validator**).

#### Шаг А. DTO с аннотациями

```java
import jakarta.validation.constraints.*;

@Data
public class CreateUserDto {
    
    @NotBlank(message = "Имя не может быть пустым")
    private String name;

    @Email(message = "Некорректный Email")
    @NotBlank
    private String email;

    @Min(value = 18, message = "Возраст должен быть 18+")
    private Integer age;
}
```

#### Шаг Б. Включение валидации в Контроллере

Добавляем `@Valid` перед аргументом.

```java
@PostMapping
public UserDto create(@RequestBody @Valid CreateUserDto dto) {
    // Если валидация не пройдет, метод ДАЖЕ НЕ НАЧНЕТ ВЫПОЛНЯТЬСЯ.
    // Spring сразу бросит исключение MethodArgumentNotValidException.
    return userService.create(dto);
}
```

#### Шаг В. Обработка ошибки валидации в Advice

Нам нужно вытащить список полей, которые не прошли проверку, и отдать их клиенту.

```java
import org.springframework.web.bind.MethodArgumentNotValidException;
import java.util.stream.Collectors;
import java.util.List;

// Добавляем этот метод в наш GlobalExceptionHandler

@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ApiError> handleValidationErrors(MethodArgumentNotValidException ex) {
    
    // Собираем все ошибки в одну строку или список
    // ex.getBindingResult().getFieldErrors() содержит список полей с ошибками
    String errorMessages = ex.getBindingResult().getFieldErrors().stream()
            .map(fieldError -> fieldError.getField() + ": " + fieldError.getDefaultMessage())
            .collect(Collectors.joining(", "));

    ApiError error = new ApiError(
        HttpStatus.BAD_REQUEST.value(),
        "Ошибка валидации: " + errorMessages,
        LocalDateTime.now()
    );

    return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
}
```

**Пример ответа при ошибке:**

```json
{
    "statusCode": 400,
    "message": "Ошибка валидации: email: Некорректный Email, age: Возраст должен быть 18+",
    "timestamp": "2023-10-27T10:00:00"
}
```

-----

### Итоги:

1.  Никогда не используйте `try-catch` в контроллерах для стандартных ошибок.
2.  Используйте **`@RestControllerAdvice`** как единую точку обработки.
3.  Используйте **`@Valid`** в связке с аннотациями (`@NotNull`, `@Size`) для проверки входных данных.
4.  Скрывайте детали системных ошибок (500) от пользователя, но обязательно логируйте их.