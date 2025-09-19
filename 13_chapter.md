## Глава 13: Audit (Аудит данных) и Envers

### 1\. Spring Data JPA Auditing (Базовый уровень)

Это встроенный механизм Spring Data. Он позволяет автоматически заполнять 4 поля:

  * Дата создания.
  * Дата изменения.
  * Автор создания.
  * Автор изменения.

#### Шаг 1. Настройка (`@EnableJpaAuditing`)

Нужно включить аудит в конфигурации.

```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorProvider") // Ссылка на бин, который определяет пользователя
public class AuditConfig {
    
    // Этот бин сообщает Spring Data, КТО сейчас залогинен
    @Bean
    public AuditorAware<String> auditorProvider() {
        return new AuditorAwareImpl();
    }
}
```

#### Шаг 2. AuditorAware (Откуда брать пользователя?)

Spring не знает, кто сейчас пользуется системой. Мы должны ему подсказать (обычно достав пользователя из Spring Security).

```java
public class AuditorAwareImpl implements AuditorAware<String> {
    @Override
    public Optional<String> getCurrentAuditor() {
        // В реальном проекте берем из SecurityContextHolder:
        // return Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication().getName());
        
        return Optional.of("SystemAdmin"); // Заглушка
    }
}
```

#### Шаг 3. Сущность (`BaseEntity`)

Чтобы не писать поля аудита в каждой сущности, создают базовый абстрактный класс.

```java
import jakarta.persistence.*;
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
import java.time.LocalDateTime;

@MappedSuperclass // Поля этого класса попадут в таблицу наследника
@EntityListeners(AuditingEntityListener.class) // <--- Слушатель, который заполняет поля
public abstract class BaseEntity {

    @CreatedDate // Заполнится один раз при INSERT
    @Column(updatable = false) // Запрещаем менять дату создания
    private LocalDateTime createdAt;

    @LastModifiedDate // Обновляется при каждом UPDATE
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedBy
    private String modifiedBy;
    
    // Геттеры...
}

// Теперь наши сущности просто наследуются:
@Entity
public class User extends BaseEntity { ... }
```

Теперь, когда вы делаете `repository.save(user)`, поля дат и авторов заполнятся сами.

-----

### 2\. Hibernate Envers (Полная история изменений)

Базовый аудит говорит *когда* изменили, но не говорит *что именно*. Если зарплату изменили с 100 на 200, а потом на 150, в базе останется только 150. История потеряна.

**Hibernate Envers** решает это. Он создает теневые таблицы (shadow tables) для каждой вашей сущности и пишет туда историю **каждой версии**.

#### Шаг 1. Подключение

Добавляем зависимость `org.hibernate.orm:hibernate-envers`.

#### Шаг 2. Аннотация `@Audited`

Просто ставим аннотацию над классом или конкретным полем.

```java
import org.hibernate.envers.Audited;

@Entity
@Audited // <--- Включаем версионирование для ВСЕЙ сущности
public class Product {
    @Id
    private Long id;
    
    private String name;
    
    // Мы можем исключить поле из аудита, если оно меняется часто и неважно для истории
    @org.hibernate.envers.NotAudited 
    private int viewsCount; 
}
```

#### Как это работает в БД?

При старте Hibernate автоматически создаст таблицу `product_aud` (суффикс `_aud` по умолчанию).
В ней будут колонки:

  * `id` (ID продукта)
  * `rev` (Номер ревизии/версии — внешний ключ к таблице `revinfo`)
  * `revtype` (Тип операции: 0=ADD, 1=MOD, 2=DEL)
  * `name` (Значение поля на тот момент)

Когда вы делаете `transaction.commit()`, Envers копирует состояние сущности в эту таблицу.

#### Шаг 3. Чтение истории

Чтобы прочитать "как выглядел продукт неделю назад", используется `AuditReader`.

```java
@Service
@Transactional(readOnly = true)
public class HistoryService {

    @PersistenceContext
    private EntityManager em;

    public void printHistory(Long productId) {
        AuditReader reader = AuditReaderFactory.get(em);

        // Получить список всех версий продукта
        List<Number> revisions = reader.getRevisions(Product.class, productId);

        for (Number rev : revisions) {
            Product p = reader.find(Product.class, productId, rev);
            Date date = reader.getRevisionDate(rev);
            System.out.println("Версия: " + rev + ", Дата: " + date + ", Имя: " + p.getName());
        }
    }
}
```

-----

### Важное предупреждение (Performance)

1.  **Envers увеличивает время записи.** Каждый INSERT/UPDATE теперь вызывает еще один INSERT в таблицу аудита.
2.  **Размер БД.** Таблицы аудита растут очень быстро. Для таблиц с миллионами записей и частыми обновлениями Envers может "съесть" все место на диске. Используйте его только для критически важных данных (справочники, финансовые транзакции, профили пользователей).

-----

### Итоги:

1.  **Spring Data Auditing** (`@CreatedDate` и др.) — "джентльменский набор", должен быть почти в каждом проекте. Это дешево и полезно.
2.  **EntityListener** — механизм, который перехватывает сохранение и заполняет поля.
3.  **Envers (`@Audited`)** — тяжелая артиллерия для хранения полной истории изменений.