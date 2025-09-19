## Глава 10: Spring Data JPA (Repository, Derived Methods, JPQL)

### 1\. Иерархия Репозиториев

Главный инструмент — это интерфейс-маркер `Repository`.
В реальном проекте вы чаще всего будете наследовать `JpaRepository`.

1.  **`Repository`**: Пустой интерфейс.
2.  **`CrudRepository`**: Базовые операции (`save`, `findById`, `delete`, `count`).
3.  **`PagingAndSortingRepository`**: Добавляет пагинацию (`Pageable`) и сортировку (`Sort`).
4.  **`JpaRepository`**: Наследует всё вышеперечисленное + добавляет методы специфичные для JPA (например, `flush()`, `saveAndFlush`, работа с batch).

**Пример:**

```java
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository // Не обязательно, но хороший тон
public interface UserRepository extends JpaRepository<User, Long> {
    // User - сущность
    // Long - тип Primary Key
    // Все методы CRUD уже есть внутри, писать их не надо!
}
```

-----

### 2\. Derived Query Methods (Магия имен)

Spring Data умеет парсить имя метода и превращать его в SQL запрос. Это называется **Query Creation from Method Names**.

Синтаксис: `find`...`By`...`[Criteria]`

```java
public interface ProductRepository extends JpaRepository<Product, Long> {

    // SQL: SELECT * FROM products WHERE name = ?
    List<Product> findByName(String name);

    // AND / OR
    // SQL: SELECT * FROM products WHERE price > ? AND active = true
    List<Product> findByPriceGreaterThanAndActiveTrue(Double price);

    // BETWEEN / LIKE / STARTINGWITH
    // SQL: SELECT * FROM products WHERE created_at BETWEEN ? AND ?
    List<Product> findByCreatedAtBetween(LocalDate start, LocalDate end);

    // ORDER BY (Сортировка)
    // SQL: SELECT * FROM products WHERE category = ? ORDER BY price DESC
    List<Product> findByCategoryOrderByPriceDesc(String category);
    
    // EXISTS / COUNT (Эффективные запросы)
    // SQL: SELECT COUNT(*) FROM products WHERE active = true
    long countByActiveTrue();
    
    // SQL: SELECT CASE WHEN COUNT(id) > 0 THEN 1 ELSE 0 END ...
    boolean existsByName(String name);
}
```

*Совет:* Если имя метода становится слишком длинным (более 3-х условий), перестаньте использовать Derived Methods. Это делает код нечитаемым. Переходите к `@Query`.

-----

### 3\. @Query и JPQL

Если запрос сложный или имя метода получается ужасным, используем аннотацию `@Query`.
По умолчанию здесь пишется **JPQL (Java Persistence Query Language)**.

**Важно:** JPQL работает с **Сущностями (Классами)** и **Полями**, а не с таблицами и колонками БД\!

```java
public interface UserRepository extends JpaRepository<User, Long> {

    // JPQL Запрос
    // :active - именованный параметр
    // User - это имя Java класса, а не таблицы!
    @Query("SELECT u FROM User u WHERE u.active = :activeParam AND u.email LIKE %:domain")
    List<User> findActiveUsersByDomain(
            @Param("activeParam") boolean active, 
            @Param("domain") String domain
    );

    // Native SQL (Чистый SQL)
    // Используем, когда JPQL не хватает (специфичные функции БД, Window functions)
    // nativeQuery = true переключает режим на обычный SQL
    @Query(value = "SELECT * FROM users_table WHERE json_data ->> 'role' = 'admin'", nativeQuery = true)
    List<User> findAdminsByJsonRole();
}
```

#### Modifying Queries (Изменение данных)

Если вы хотите сделать `UPDATE` или `DELETE` через запрос, нужна аннотация `@Modifying`. Без нее Spring будет ждать результат `ResultSet`, а база вернет количество измененных строк, и упадет ошибка.

```java
@Modifying
@Query("UPDATE User u SET u.active = false WHERE u.lastLogin < :date")
void deactivateOldUsers(@Param("date") LocalDate date);
```

*Важно:* Такие массовые апдейты идут в обход L1 кэша. Контекст Hibernate может не знать, что данные в БД изменились. Иногда нужно добавить `clearAutomatically = true`.

-----

### 4\. Projections (Проекции) — Оптимизация

Одна из главных проблем производительности: вам нужно только **Имя** пользователя, а Hibernate тянет из базы **Всю сущность** со всеми связями (`@OneToMany` заказы, `@ManyToOne` адреса и т.д.).

Решение: **Проекции**. Вы говорите Spring Data: "Достань только эти поля и положи в этот интерфейс/DTO".

**Интерфейс-проекция (Interface-based):**

```java
// Нам нужны только имя и email
public interface UserSummary {
    String getName();
    String getEmail();
    // Можно даже вычислять поля (через SPEL)
    @Value("#{target.name + ' ' + target.lastname}")
    String getFullName();
}
```

**Репозиторий:**

```java
public interface UserRepository extends JpaRepository<User, Long> {
    // Spring видит, что возвращается не User, а UserSummary.
    // Он сгенерирует SQL: SELECT name, email FROM ... (только нужные поля!)
    List<UserSummary> findByActiveTrue();
}
```

**Record-based projection (Java 14+):**
Самый современный способ.

```java
public record UserDto(String name, String email) {}

// В репозитории:
List<UserDto> findByActiveTrue(); // Сработает автоматически по совпадению имен полей
```

-----

### Итоги:

1.  **`JpaRepository`** — стандартный выбор для большинства задач.
2.  **Derived Methods** (`findByName`) удобны для простых запросов.
3.  **JPQL (`@Query`)** используется для сложной логики. Помните: работаем с *Классами*, а не таблицами.
4.  **Projections** — мощнейший инструмент оптимизации чтения. Всегда используйте их, если вам не нужна полная сущность для редактирования, а нужно просто отобразить список.