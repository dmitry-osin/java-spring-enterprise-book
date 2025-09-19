## Глава 8: AOP (Aspect Oriented Programming)

### 1\. Как это работает: Паттерн Proxy

Spring AOP не меняет байт-код вашего класса (в отличие от AspectJ). Вместо этого он использует **Проксирование**.

Когда вы ставите аннотацию (например, `@Transactional` или свой аспект) над сервисом, Spring создает вокруг вашего объекта **обертку (Proxy)**.

1.  Вы вызываете метод: `userService.save()`.
2.  Вызов перехватывает **Proxy**.
3.  Proxy выполняет логику аспекта (например, открывает транзакцию).
4.  Proxy вызывает реальный метод вашего класса (`target.save()`).
5.  После возврата Proxy выполняет завершающую логику (коммит транзакции).

*Примечание:* Spring использует **CGLIB** (наследует ваш класс и переопределяет методы) или **JDK Dynamic Proxy** (если класс реализует интерфейс). В Spring Boot по умолчанию используется CGLIB.

-----

### 2\. Терминология (Словарь AOP)

  * **Aspect (Аспект):** Класс, где лежит сквозная логика (например, класс `LoggingAspect`).
  * **Advice (Адвайс/Совет):** Метод внутри аспекта. Бывает:
      * `@Before`: Выполнить **до** метода.
      * `@After`: Выполнить **после** (неважно, была ошибка или нет).
      * `@AfterReturning`: Только после **успешного** выполнения.
      * `@AfterThrowing`: Только если вылетело **исключение**.
      * **`@Around`**: Самый мощный. Оборачивает метод целиком (можно выполнить код До, После, и даже **не вызывать** оригинальный метод или подменить результат).
  * **Pointcut (Пойнткат/Точка среза):** Правило, *где* применять аспект (например: "все методы в пакете `com.example.service`" или "все методы с аннотацией `@LogExecutionTime`").
  * **JoinPoint (Точка соединения):** Конкретный момент вызова метода, где мы сейчас находимся.

-----

### Практика: Замер времени выполнения (Benchmark)

Давайте напишем аспект, который замеряет, сколько миллисекунд выполнялся метод, помеченный нашей аннотацией.

#### Шаг 1. Создаем свою аннотацию

Это маркер. Где поставим — там и сработает.

```java
import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime {
    // Можно добавить параметры, если нужно
}
```

#### Шаг 2. Пишем Аспект

```java
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;

@Aspect     // 1. Говорим, что это Аспект
@Component  // 2. Аспект должен быть бином Spring!
public class LoggingAspect {

    // @Around — оборачиваем метод
    // В скобках Pointcut: "любой метод, помеченный @LogExecutionTime"
    @Around("@annotation(LogExecutionTime)") 
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        
        long start = System.currentTimeMillis();

        // --- ДО вызова метода ---
        System.out.println("--> Start method: " + joinPoint.getSignature().getName());

        try {
            // 3. proceed() вызывает РЕАЛЬНЫЙ метод сервиса
            // Если не вызвать proceed(), реальный метод не выполнится!
            Object result = joinPoint.proceed(); 
            
            return result; // Возвращаем результат вызывающему коду

        } finally {
            // --- ПОСЛЕ вызова метода ---
            long executionTime = System.currentTimeMillis() - start;
            System.out.println("<-- Finished in " + executionTime + "ms");
        }
    }
}
```

#### Шаг 3. Применяем

```java
@Service
public class DataService {

    @LogExecutionTime // <--- Наш аспект сработает здесь
    public void processHeavyData() throws InterruptedException {
        Thread.sleep(1000); // Имитация работы
    }
}
```

-----

### 3\. Главная ловушка AOP: Self-Invocation (Вызов самого себя)

Это самый частый вопрос на собеседованиях и самый частый баг.

Представьте такой код:

```java
@Service
public class MyService {

    public void externalCall() {
        // Мы вызываем внутренний метод этого же класса
        this.internalMethod(); 
    }

    @LogExecutionTime // Или @Transactional
    public void internalMethod() {
        // Логика...
    }
}
```

**Вопрос:** Сработает ли аспект (транзакция/логгирование), если вызвать `externalCall()`?
**Ответ:** **НЕТ.**

**Почему?**
Когда вы вызываете `this.internalMethod()`, вы обращаетесь к **оригинальному объекту** (`this`), минуя **Прокси**. Аспект работает только в Прокси.
Чтобы аспект сработал, вызов должен прийти **снаружи** (через бин).

**Как лечить?**

1.  (Лучший способ) Вынести `internalMethod` в другой сервис/компонент и заинжектить его.
2.  (Костыль) Заинжектить самого себя через `@Autowired private MyService self;` и вызывать `self.internalMethod()`.

-----

### Итоги:

1.  **AOP** спасает от дублирования кода (Logging, Transaction, Security).
2.  **`@Around`** — самый гибкий адвайс.
3.  Аспекты работают через **Proxy**.
4.  **Self-Invocation (вызов через `this`) игнорирует аспекты.**