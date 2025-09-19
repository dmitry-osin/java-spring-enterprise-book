## Глава 1: Spring IoC, Контейнер и Bean Scope

### 1\. ApplicationContext vs BeanFactory

Это два главных интерфейса, представляющих "Контейнер".

  * **BeanFactory**: Это корень иерархии. Самый базовый контейнер. Он поддерживает DI и жизненный цикл бинов. Но он "ленивый" (Lazy) — создает бин только тогда, когда вы его явно попросите (`getBean()`). В современном энтерпрайзе используется крайне редко (только для экономии памяти на IoT устройствах).
  * **ApplicationContext**: Это то, что мы используем всегда. Он наследует `BeanFactory` и добавляет:
      * Интеграцию с AOP.
      * Обработку ресурсов (файлов, текстов).
      * Публикацию ивентов (Event Publishing).
      * **Eager Initialization**: По умолчанию он создает все Singleton-бины сразу при старте приложения. Это позволяет узнать об ошибках конфигурации мгновенно, а не когда пользователь нажмет кнопку.

### 2\. Bean Scope (Область видимости бина)

Когда вы просите Spring дать вам бин (или внедрить его в другой класс), Spring должен решить: создать новый объект или отдать уже существующий? За это отвечает **Scope**.

Рассмотрим два основных Scope (остальные относятся к Web, их коснемся позже).

#### А. Singleton (По умолчанию)

Если вы не указали Scope, бин будет синглтоном.

  * **Как работает:** Spring создает **один и только один** экземпляр бина на весь ApplicationContext. Все, кто просит этот бин, получают ссылку на этот единственный объект.
  * **Где применять:** Сервисы (`@Service`), Репозитории, Утилитарные классы.
  * **Важно:** Так как объект один на всех, он должен быть **Stateless** (не хранить состояние). Если вы запишете что-то в поле класса `service.counter = 5`, это значение увидят все потоки и пользователи.

#### Б. Prototype

  * **Как работает:** Каждый раз, когда вы запрашиваете бин (или он внедряется в другой бин), Spring создает **абсолютно новый** экземпляр (New Instance).
  * **Где применять:** Для объектов, хранящих состояние (Stateful), которые не должны "шериться" между пользователями.
  * **Важно:** Spring **не управляет полным циклом** жизни прототипа. Он его создает, отдает вам и "забывает". Метод уничтожения (`@PreDestroy`) для прототипов **не вызывается**.

-----

### Практика: Config, Scope и DI

Напишем пример на чистом Spring (без Boot, чтобы видеть суть), используя Java-based конфигурацию (`@Configuration`).

#### 1\. Классы (Бизнес-логика)

```java
// Класс, который мы хотим сделать Singleton (обычный сервис)
public class ReportService {
    public ReportService() {
        System.out.println(">>> Создан экземпляр ReportService (Singleton)");
    }
    
    public void generate() {
        System.out.println("Генерация отчета...");
    }
}

// Класс, который мы хотим сделать Prototype (например, строитель отчета с состоянием)
public class ReportBuilder {
    private double randomId;

    public ReportBuilder() {
        // Присвоим случайный ID, чтобы различать объекты
        this.randomId = Math.random();
        System.out.println(">>> Создан экземпляр ReportBuilder (Prototype). ID: " + randomId);
    }
    
    public double getId() {
        return randomId;
    }
}
```

#### 2\. Конфигурация (`@Configuration` + `@Bean`)

Это современный способ описания бинов, заменяющий старый XML.

```java
import org.springframework.context.annotation.*;
import org.springframework.beans.factory.config.ConfigurableBeanFactory;

@Configuration // Говорит Spring, что тут лежат настройки бинов
public class AppConfig {

    // 1. Объявляем Singleton (по умолчанию scope указывать не надо)
    @Bean
    public ReportService reportService() {
        return new ReportService();
    }

    // 2. Объявляем Prototype
    @Bean
    @Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE) // == "prototype"
    public ReportBuilder reportBuilder() {
        return new ReportBuilder();
    }
}
```

#### 3\. Запуск и Проверка (Main)

Посмотрим, как ведет себя `ApplicationContext`.

```java
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        // Поднимаем контекст, скармливая ему наш конфиг
        AnnotationConfigApplicationContext context = 
                new AnnotationConfigApplicationContext(AppConfig.class);

        System.out.println("--- Контекст поднят ---");

        // --- Тест Singleton ---
        // Просим бин первый раз
        ReportService s1 = context.getBean(ReportService.class);
        // Просим бин второй раз
        ReportService s2 = context.getBean(ReportService.class);

        // Сравниваем ссылки
        System.out.println("Singleton ссылки равны? " + (s1 == s2)); 
        // Вывод: true. Это один и тот же объект в памяти.

        System.out.println("\n--- Тест Prototype ---");
        // Просим прототип первый раз
        ReportBuilder b1 = context.getBean(ReportBuilder.class);
        // Просим прототип второй раз
        ReportBuilder b2 = context.getBean(ReportBuilder.class);

        // Сравниваем ссылки
        System.out.println("Prototype ссылки равны? " + (b1 == b2)); 
        // Вывод: false. Это разные объекты.
        
        System.out.println("ID первого: " + b1.getId());
        System.out.println("ID второго: " + b2.getId());

        context.close();
    }
}
```

### Результат выполнения в консоли:

```text
>>> Создан экземпляр ReportService (Singleton)  <-- Создался СРАЗУ при старте контекста!
--- Контекст поднят ---
Singleton ссылки равны? true

--- Тест Prototype ---
>>> Создан экземпляр ReportBuilder (Prototype). ID: 0.123... <-- Создался только по запросу
>>> Создан экземпляр ReportBuilder (Prototype). ID: 0.897... <-- Создался новый по второму запросу
Prototype ссылки равны? false
```

### Итоги:

1.  **ApplicationContext** инициализирует Singleton бины сразу при старте ("жадная" загрузка).
2.  **Singleton** гарантирует, что внутри одного контейнера у вас всегда один и тот же объект.
3.  **Prototype** создает новый объект при каждом обращении (внедрении или вызове `getBean`).

-----