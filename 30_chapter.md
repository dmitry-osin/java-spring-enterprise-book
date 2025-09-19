## Глава 30: Высокая производительность и Кэширование (Redis)

### 1\. Подключение и Абстракция

Spring поддерживает разные провайдеры кэша:

1.  **ConcurrentMapCache** (в памяти Java): Быстро, но если приложение перезагрузится — кэш пропадет. И если у вас 5 микросервисов, у каждого будет свой кэш (рассинхрон).
2.  **Redis** (внешнее хранилище): Стандарт для продакшна. Быстро, надежно, доступно всем экземплярам сервиса.
3.  **Caffeine / EhCache**: Продвинутые in-memory кэши.

**Зависимости (`pom.xml`):**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**Включение (`Main.java`):**

```java
@SpringBootApplication
@EnableCaching // <--- Обязательно! Включает AOP-проксирование кэша
public class App { ... }
```

-----

### 2\. Основные аннотации

Допустим, у нас есть "тяжелый" метод поиска категории.

```java
@Service
public class CategoryService {

    @Autowired
    private CategoryRepository repo;

    // 1. @Cacheable: "Читай из кэша, если есть"
    // value = имя кэша (папки в Redis)
    // key = уникальный ключ записи (по умолчанию - аргументы метода)
    @Cacheable(value = "categories", key = "#id")
    public CategoryDto getById(Long id) {
        System.out.println("Иду в базу данных за id=" + id); // Увидим в логах только 1 раз
        Category cat = repo.findById(id).orElseThrow();
        return new CategoryDto(cat);
    }

    // 2. @CacheEvict: "Удали из кэша" (Инвалидация)
    // Если мы обновили категорию, старый кэш стал неактуальным (Stale data).
    // Нужно его сбросить.
    @CacheEvict(value = "categories", key = "#id")
    public void updateCategory(Long id, CategoryDto dto) {
        Category cat = repo.findById(id).get();
        cat.setName(dto.getName());
        repo.save(cat);
    }
    
    // 3. Сброс всего кэша (например, при массовом обновлении)
    @CacheEvict(value = "categories", allEntries = true)
    public void reloadAll() { ... }
}
```

-----

### 3\. Настройка Redis (Конфигурация)

Если не настроить Redis, Spring будет использовать стандартную Java-сериализацию (`Obj -> byte[]`). В Redis вы увидите "кракозябры" вместо JSON. Это плохо читается и ломается при изменении классов.

Настроим **JSON Serializer**.

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext;

import java.time.Duration;

@Configuration
public class CacheConfig {

    @Bean
    public RedisCacheConfiguration cacheConfiguration() {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(60)) // TTL: Кэш живет 1 час
                .disableCachingNullValues()       // Не кэшировать null, если метод вернул пустоту
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer())); // Используем JSON
    }
}
```

**В `application.yml`:**

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
```

-----

### 4\. Проблема: TTL (Time To Live) для разных кэшей

В конфиге выше мы задали глобальный TTL = 60 минут.
Но часто бывает нужно:

  * Токены кэшировать на 10 минут.
  * Справочники стран — на 24 часа.

Для этого используется `RedisCacheManagerBuilderCustomizer`.

```java
@Bean
public RedisCacheManagerBuilderCustomizer redisCacheManagerBuilderCustomizer() {
    return (builder) -> builder
            .withCacheConfiguration("users", // Для кэша "users"
                    RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(10)))
            .withCacheConfiguration("countries", // Для кэша "countries"
                    RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofDays(1)));
}
```

-----

### 5\. Частые ошибки (Anti-patterns)

1.  **Self-Invocation:** Как и с транзакциями, `@Cacheable` работает через Proxy. Вызов метода внутри того же класса проигнорирует кэш.
2.  **Кэширование всего подряд:** Кэшируйте только то, что часто читают и редко меняют. Кэшировать список заказов конкретного юзера, который меняется каждую секунду — плохая идея (будет постоянный Evict).
3.  **Mutable Objects:** Если вы достали объект из кэша (он один на всех в памяти, если это `ConcurrentMapCache`) и изменили его поле — оно изменится для всех потоков\! С Redis это безопаснее (там десериализация создает копию), но все равно будьте осторожны.

-----

### Итоги Модуля 8:

1.  **Spring Cache** отделяет логику кода от хранилища кэша.
2.  **Redis** — лучший выбор для распределенного кэша.
3.  Всегда используйте **`@CacheEvict`** при обновлении данных, иначе пользователи будут видеть устаревшую информацию.
4.  Настройте **JSON сериализацию**, чтобы видеть данные в Redis глазами.