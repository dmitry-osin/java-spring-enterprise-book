## Глава 9: JPA, Hibernate и Жизненный цикл сущности

### 1\. JPA vs Hibernate

  * **JPA (Jakarta Persistence API):** Это **спецификация** (набор интерфейсов). Это просто документ, который описывает, *как* Java должна работать с БД. Сам по себе JPA ничего не делает.
  * **Hibernate:** Это **реализация** JPA. Это библиотека, которая реально крутит SQL-запросы.
  * **Spring Data JPA:** Это надстройка над JPA, которая генерирует скучный код за вас.

Мы сейчас смотрим на уровень **JPA/Hibernate**.

-----

### 2\. EntityManager и Persistence Context

Главный инструмент JPA — это **EntityManager**.
Когда вы открываете транзакцию, создается **Persistence Context** (Контекст персистентности).

Это **Кэш 1-го уровня (L1 Cache)**.
Hibernate не отправляет запросы в БД мгновенно. Он складывает объекты в этот контекст (в память).

  * Если вы загрузили объект по ID, он попал в контекст.
  * Если вы попросите этот же ID снова в той же транзакции, Hibernate вернет объект **из памяти**, не делая запрос в БД.

-----

### 3\. Жизненный цикл сущности (Entity Lifecycle)

Это самый важный концепт для понимания "магии" сохранения. Объект (Entity) может находиться в одном из 4 состояний.

1.  **Transient (New):** Просто Java-объект (`new User()`). БД о нем ничего не знает.
2.  **Managed (Persistent):** Объект "под наблюдением" контекста.
      * У него есть ID (Primary Key).
      * **Dirty Checking:** Любое изменение полей объекта (`setExample(...)`) будет **автоматически** сохранено в БД при закрытии транзакции. Вызывать `save()` не нужно\!
3.  **Detached:** Объект есть в БД, но контекст закрылся (или его выгнали оттуда). Изменения в этом объекте НЕ попадут в БД.
4.  **Removed:** Объект помечен на удаление. При коммите транзакции произойдет `DELETE`.

-----

### Практика: Работа с EntityManager

В реальном коде вы редко будете инжектить `EntityManager` напрямую (обычно это делает Spring Data), но для понимания сути мы сделаем это руками.

#### Сущность (Entity)

```java
import jakarta.persistence.*;

@Entity
@Table(name = "products")
public class Product {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private double price;

    // Конструкторы, Геттеры, Сеттеры...
}
```

#### Работа с состояниями

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ProductManager {

    @PersistenceContext // Внедряем EntityManager
    private EntityManager em;

    @Transactional // Обязательно! Работа с контекстом требует транзакции.
    public void demoLifecycle() {
        
        // 1. TRANSIENT
        // Просто объект в памяти Java. ID = null.
        Product cup = new Product();
        cup.setName("Кружка");
        cup.setPrice(100.0);

        System.out.println("--- 1. Вызываем persist ---");
        // 2. Переход в MANAGED
        // Hibernate генерирует ID, кладет объект в L1 Cache.
        // SQL INSERT может произойти сейчас, а может отложиться до конца транзакции.
        em.persist(cup); 
        
        System.out.println("ID после persist: " + cup.getId());

        // --- МАГИЯ DIRTY CHECKING ---
        // Мы НЕ вызываем em.save() или update(). Мы просто меняем поле.
        // Так как объект MANAGED, Hibernate видит изменение.
        cup.setPrice(200.0); 
        System.out.println("--- Цена изменена в памяти ---");

        // 3. Переход в REMOVED
        // em.remove(cup); // Если раскомментировать, будет DELETE
    } 
    // <--- Конец метода. Транзакция коммитится (Commit).
    // Hibernate проверяет L1 Cache ("Dirty Checking").
    // Видит, что цена изменилась с 100 на 200.
    // Выполняет: 
    // 1. INSERT (если еще не было)
    // 2. UPDATE products SET price = 200 WHERE id = ...
}
```

### 4\. Проблема Detached объектов

Что происходит, когда транзакция заканчивается?

```java
@Service
public class OrderService {
    
    @Autowired
    private ProductManager productManager; // Допустим, там есть метод getProduct()

    public void logic() {
        // Транзакция А началась и закончилась внутри getProduct
        Product cup = productManager.getProduct(1L); 
        
        // Сейчас объект cup — DETACHED.
        // Связи с БД нет.
        
        cup.setPrice(5000.0); // Изменили поле в Java...
        
        // ... И НИЧЕГО НЕ ПРОИЗОЙДЕТ.
        // В БД останется старая цена, потому что Hibernate больше не следит за этим объектом.
    }
}
```

Чтобы сохранить изменения Detached объекта, его нужно "вернуть" в контекст через `em.merge(cup)`.

-----

### Итоги:

1.  **EntityManager** управляет жизненным циклом.
2.  **L1 Cache** хранит сущности в рамках одной транзакции.
3.  **Managed** сущности сохраняются автоматически при изменении полей (**Dirty Checking**). Это главная фича JPA.
4.  Никогда не забывайте **`@Transactional`** при работе с JPA, иначе вы не получите Persistence Context.