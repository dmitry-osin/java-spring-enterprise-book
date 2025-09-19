## Глава 28: Тестирование (JUnit 5, Mockito и @SpringBootTest)

### 1\. Unit Testing: JUnit 5 + Mockito

Это 80% ваших тестов. Мы хотим протестировать бизнес-логику `UserService`, не трогая реальную базу данных.
Для этого мы "мокаем" (создаем заглушки) для зависимостей.

**Зависимость** (`spring-boot-starter-test` уже включает всё необходимое):

  * **JUnit 5:** Сам движок тестов (`@Test`).
  * **Mockito:** Библиотека для создания заглушек (`when(...).thenReturn(...)`).
  * **AssertJ:** Удобные проверки (`assertThat(...)`).

#### Пример: Тестируем Сервис

У нас есть `UserService`, который зависит от `UserRepository`.

```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;

    public UserDto getUser(Long id) {
        User user = userRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("User not found"));
        return new UserDto(user.getName());
    }
}
```

**Тест (Без Spring Context\!):**

```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Optional;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class) // 1. Включаем Mockito
class UserServiceTest {

    @Mock // 2. Создаем заглушку для репозитория
    private UserRepository userRepository;

    @InjectMocks // 3. Вставляем заглушку в реальный сервис
    private UserService userService;

    @Test
    void getUser_ShouldReturnUser_WhenExists() {
        // given (Настройка)
        Long id = 1L;
        User user = new User();
        user.setName("Ivan");
        
        // Обучаем мок: "Если спросят findById(1), верни Ивана"
        when(userRepository.findById(id)).thenReturn(Optional.of(user));

        // when (Действие)
        UserDto result = userService.getUser(id);

        // then (Проверка)
        assertThat(result.getName()).isEqualTo("Ivan");
        
        // Проверяем, что метод репозитория действительно вызывался
        verify(userRepository).findById(id);
    }

    @Test
    void getUser_ShouldThrow_WhenNotFound() {
        // given
        Long id = 2L;
        when(userRepository.findById(id)).thenReturn(Optional.empty());

        // when & then
        assertThatThrownBy(() -> userService.getUser(id))
                .isInstanceOf(EntityNotFoundException.class)
                .hasMessage("User not found");
    }
}
```

-----

### 2\. Integration Testing: @SpringBootTest

Иногда нужно проверить, правильно ли собрался контекст, работают ли ваши кастомные бины и конфиги.
Аннотация `@SpringBootTest` запускает **полный** контекст приложения (как будто вы нажали Run в IDE).

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.test.mock.mockito.MockBean;

@SpringBootTest
class ApplicationIntegrationTest {

    @Autowired
    private UserService userService; // Реальный бин из контекста

    @MockBean // Подменяем реальный бин в контексте на Mock
    private EmailService emailService; 

    @Test
    void contextLoads() {
        // Проверяет, что приложение вообще способно запуститься без ошибок
        assertThat(userService).isNotNull();
    }
}
```

*Важно:* `@SpringBootTest` тяжелый. Не используйте его для проверки if/else в методах.

-----

### 3\. Test Slices (Тестовые срезы)

Загружать весь контекст долго. Spring позволяет загружать только нужные слои.

#### А. @WebMvcTest (Только Контроллеры)

Мы хотим проверить HTTP-слой: URL-маппинг, сериализацию JSON, обработку ошибок, статус-коды. Сервисы и Репозитории не грузятся.

```java
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;

@WebMvcTest(UserController.class) // Грузим только этот контроллер + Security
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc; // Инструмент для имитации HTTP запросов

    @MockBean
    private UserService userService; // Мокаем зависимость контроллера

    @Test
    void getUser_ShouldReturn200() throws Exception {
        // given
        when(userService.findById(1L)).thenReturn(new UserDto("Ivan"));

        // when & then
        mockMvc.perform(get("/api/v1/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("Ivan")); // Проверяем JSON
    }
}
```

#### Б. @DataJpaTest (Только Репозитории)

Поднимает Hibernate, H2 (in-memory базу) и сканирует `@Entity` и `@Repository`.
Идеально для проверки сложных JPQL-запросов.

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    private UserRepository repo;

    @Test
    void findActiveUsers_ShouldWork() {
        repo.save(new User("Ivan", true));
        repo.save(new User("Petr", false));

        List<User> active = repo.findByActiveTrue();
        
        assertThat(active).hasSize(1);
        assertThat(active.get(0).getName()).isEqualTo("Ivan");
    }
}
```

-----

### Итоги:

1.  **Пирамида тестирования:** Много Unit-тестов, меньше Integration-тестов.
2.  **Unit:** Используйте `MockitoExtension`, `@Mock` и `@InjectMocks`. Это быстро.
3.  **Slices:** Используйте `@WebMvcTest` для проверки API-контрактов и `@DataJpaTest` для запросов к БД.
4.  **MockMvc:** Позволяет делать запросы к контроллерам без запуска реального сервера Tomcat.