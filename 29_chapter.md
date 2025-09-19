## Глава 29: Testcontainers (Честные тесты с Docker)

### 1\. Как это работает

1.  Вы запускаете тест (`@Test`).
2.  Testcontainers командует вашему локальному Docker: "Подними мне чистый PostgreSQL 15".
3.  Docker запускает контейнер.
4.  Библиотека настраивает Spring Boot: "Твоя база теперь живет по адресу `localhost:32768`".
5.  Тесты проходят на реальной базе.
6.  Контейнер уничтожается вместе с данными.

*Требование: На машине разработчика должен быть установлен Docker Desktop (или Rancher/OrbStack).*

-----

### 2\. Настройка (Spring Boot 3.1+)

В Spring Boot 3.1 появилась киллер-фича **`@ServiceConnection`**, которая сделала настройку Testcontainers элементарной. Раньше нужно было вручную прописывать порты, теперь всё делается автоматически.

**Зависимости (`pom.xml`):**

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-testcontainers</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.testcontainers</groupId>
        <artifactId>postgresql</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

-----

### 3\. Написание теста

Напишем интеграционный тест для Репозитория, но теперь с **настоящим Postgres**.

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
// Отключаем попытку Spring заменить базу на H2 (мы дадим ему свою)
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers // Включаем интеграцию с Testcontainers
class ProductRepositoryTest {

    // 1. Объявляем контейнер
    // Это будет настоящий Postgres версии 15
    @Container
    @ServiceConnection // <--- МАГИЯ SPRING BOOT 3.1
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine");
    
    // Что делает @ServiceConnection?
    // Она понимает, что это Postgres, и АВТОМАТИЧЕСКИ подменяет свойства:
    // spring.datasource.url, username, password на данные из контейнера.

    @Autowired
    private ProductRepository productRepository;

    @Test
    void shouldSaveAndFindProduct() {
        // given
        Product product = new Product("iPhone 15", 1000.0);
        
        // when
        productRepository.save(product);
        
        // then
        // Этот запрос выполняется в РЕАЛЬНОМ Postgres
        Product found = productRepository.findByName("iPhone 15").orElseThrow();
        assertThat(found.getPrice()).isEqualTo(1000.0);
    }
}
```

-----

### 4\. Тестирование других сервисов (Redis, Kafka)

Testcontainers поддерживает почти всё. Схема та же самая.

**Пример для Redis (Кэш):**

```java
@SpringBootTest
@Testcontainers
class CacheIntegrationTest {

    @Container
    @ServiceConnection(name = "redis") // Указываем, что это Redis
    static GenericContainer<?> redis = new GenericContainer<>("redis:7.0")
            .withExposedPorts(6379);

    @Autowired
    private CacheService cacheService;

    @Test
    void testCaching() {
        cacheService.put("key", "value");
        // ... данные реально лежат в Redis-контейнере
    }
}
```

-----

### 5\. Оптимизация (Singleton Containers)

**Проблема:** В примере выше контейнер будет создаваться и удаляться для *каждого* тестового класса. Поднятие Postgres занимает 2-5 секунд. Если у вас 50 классов тестов, прогон будет идти вечность.

**Решение:** Pattern "Singleton Container". Мы запускаем базу один раз перед всеми тестами и переиспользуем её.

Создаем абстрактный класс:

```java
public abstract class AbstractIntegrationTest {

    static final PostgreSQLContainer<?> postgres;

    static {
        postgres = new PostgreSQLContainer<>("postgres:15-alpine");
        postgres.start(); // Запускаем руками один раз
    }

    // В ручном режиме @ServiceConnection на статическом поле может не сработать в старых версиях,
    // поэтому иногда используют DynamicPropertyRegistry (старый способ),
    // но в Boot 3.1+ можно просто использовать Configuration-класс для тестов.
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

Теперь все тесты наследуем от `AbstractIntegrationTest`.

-----

### Итоги части:

1.  **Testcontainers** — стандарт индустрии. Забудьте про H2, если у вас сложный SQL.
2.  Требует **Docker**.
3.  **`@ServiceConnection`** в Spring Boot 3.1+ убирает всю боль настройки.
4.  Это медленнее, чем Unit-тесты, но дает 100% гарантию работоспособности с реальной инфраструктурой.