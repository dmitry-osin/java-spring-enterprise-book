## Глава 19: Асинхронность (@Async) и Планирование (@Scheduled)

### 1\. Асинхронность (@Async)

Аннотация `@Async` говорит Spring'у: "Запусти этот метод в отдельном потоке".

#### Шаг А. Настройка ThreadPool (Критически важно\!)

По умолчанию Spring использует `SimpleAsyncTaskExecutor`, который создает **новый поток на каждый вызов**. Это путь к падению сервера (Out of Memory), если придет 1000 запросов.

В продакшне мы **обязаны** настроить пул потоков (Thread Pool).

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import java.util.concurrent.Executor;

@Configuration
@EnableAsync // <--- Включаем поддержку @Async
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        
        // Основное количество потоков (живут всегда)
        executor.setCorePoolSize(5); 
        
        // Максимальное количество потоков (если очередь переполнена)
        executor.setMaxPoolSize(10); 
        
        // Очередь задач. Если все потоки заняты, задачи ждут здесь.
        executor.setQueueCapacity(100); 
        
        // Префикс имени потоков (удобно для отладки в логах: Async-1, Async-2)
        executor.setThreadNamePrefix("AsyncThread-");
        
        executor.initialize();
        return executor;
    }
}
```

#### Шаг Б. Использование

Методы `@Async` могут возвращать `void` (если результат не нужен) или `CompletableFuture` (если нужно получить результат).

```java
@Service
@RequiredArgsConstructor
public class NotificationService {

    // 1. Fire-and-Forget (Запустил и забыл)
    // Метод вернет управление мгновенно, а код внутри выполнится в другом потоке.
    @Async("taskExecutor") // Указываем имя бина экзекьютора (если их несколько)
    public void sendEmail(String to, String text) {
        try {
            System.out.println("Начало отправки в потоке: " + Thread.currentThread().getName());
            Thread.sleep(2000); // Имитация тяжелой работы
            System.out.println("Письмо отправлено!");
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    // 2. С возвратом результата (CompletableFuture)
    @Async
    public CompletableFuture<String> generateReport() {
        // Логика...
        return CompletableFuture.completedFuture("Report.pdf");
    }
}
```

**Важные нюансы:**

1.  **Proxy:** `@Async` работает через AOP-прокси. Вызов метода внутри того же класса (`this.asyncMethod()`) **не сработает** в отдельном потоке (так же, как с `@Transactional`).
2.  **Exception Handling:** Если `void` метод выбросит исключение, вызывающий поток об этом не узнает. Нужно настраивать `AsyncUncaughtExceptionHandler` в конфиге, чтобы логировать такие ошибки.

-----

### 2\. Планирование задач (@Scheduled)

Иногда нужно запускать задачи по расписанию (например, "Каждую ночь в 03:00 чистить старые логи").

#### Шаг А. Включение

Добавляем `@EnableScheduling` в любой конфиг-класс (можно в тот же `AsyncConfig`).

#### Шаг Б. Варианты расписания

```java
@Service
public class ScheduledTasks {

    // 1. Fixed Delay: Ждет X мс ПОСЛЕ окончания предыдущего выполнения
    // Гарантирует, что задачи не перекроются.
    @Scheduled(fixedDelay = 5000) 
    public void reportCurrentTime() {
        System.out.println("Работаю раз в 5 секунд (после завершения предыдущей): " + new Date());
    }

    // 2. Fixed Rate: Запускает задачу каждые X мс, не дожидаясь окончания предыдущей
    // Осторожно! Если задача идет 10 сек, а рейт 5 сек — потоки начнут копиться и наслоятся.
    @Scheduled(fixedRate = 5000)
    public void runOften() {
        // ...
    }

    // 3. CRON: Самый мощный вариант (Unix формат)
    // Слева направо: секунды, минуты, часы, день месяца, месяц, день недели
    // Пример: Каждый день в 10:15 утра
    @Scheduled(cron = "0 15 10 * * *") 
    public void runCronJob() {
        System.out.println("Cron задача запущена");
    }
    
    // Макросы для Cron
    @Scheduled(cron = "@midnight")
    public void cleanup() { ... }
}
```

#### Шаг В. Проблема одного потока

По умолчанию Spring создает планировщик с **одним-единственным потоком**.
Если у вас есть задача, которая зависла на 1 час, **все остальные задачи (@Scheduled) в приложении перестанут запускаться**, пока она не отвиснет.

**Решение:** Настроить `TaskScheduler`.

```java
@Configuration
public class SchedulerConfig {

    @Bean
    public ThreadPoolTaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(5); // Теперь у нас 5 потоков для расписания
        scheduler.setThreadNamePrefix("Scheduled-");
        return scheduler;
    }
}
```

-----

### Итоги:

1.  **`@Async`** позволяет вынести тяжелые задачи из Request-Response цикла.
2.  **Всегда настраивайте `ThreadPoolTaskExecutor`**. Стандартный экзекьютор опасен для продакшна.
3.  **`@Scheduled`** запускает задачи по таймеру (Cron, FixedDelay).
4.  По умолчанию планировщик **однопоточный**. Если задач много, увеличьте `poolSize`.
5.  **Ограничение `@Scheduled`:** Это работает только если у вас **один экземпляр** приложения. Если вы запустите 5 копий микросервиса в Kubernetes, задача выполнится 5 раз одновременно.
      * *Решение этой проблемы (ShedLock или Quartz) мы обсудим позже.*