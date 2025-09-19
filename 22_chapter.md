## Глава 22: Продвинутое планирование (Quartz Scheduler)

### 1\. Основные понятия Quartz

  * **Job (Работа):** Класс, реализующий интерфейс. То, *ЧТО* нужно сделать.
  * **JobDetail:** Описание конкретного экземпляра работы. Хранит имя задачи и **JobDataMap** (параметры: кому отправить письмо, какой отчет генерировать).
  * **Trigger (Триггер):** То, *КОГДА* нужно сделать (расписание). Бывает Simple (через X секунд) и Cron.
  * **Scheduler:** Главный движок, который связывает Job и Trigger и запускает их.

-----

### 2\. Подключение и Создание Job

**Зависимость:**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-quartz</artifactId>
</dependency>
```

**Создаем задачу (Job):**
В Spring Boot мы наследуемся от `QuartzJobBean`. Это позволяет нам использовать **Dependency Injection** (инжектить сервисы) прямо внутри джобы\!

```java
import org.quartz.JobExecutionContext;
import org.quartz.JobExecutionException;
import org.springframework.scheduling.quartz.QuartzJobBean;
import org.springframework.stereotype.Component;
import lombok.RequiredArgsConstructor;

@Component
@RequiredArgsConstructor
public class EmailJob extends QuartzJobBean {

    private final EmailService emailService; // Инжектим наш сервис

    @Override
    protected void executeInternal(JobExecutionContext context) throws JobExecutionException {
        // Достаем параметры, которые мы передали при планировании
        String email = context.getJobDetail().getJobDataMap().getString("email");
        String subject = context.getJobDetail().getJobDataMap().getString("subject");

        System.out.println("Quartz Job started for: " + email);
        
        // Выполняем бизнес-логику
        emailService.send(email, subject, "Привет из будущего!");
    }
}
```

-----

### 3\. Динамическое планирование (Programmatic Scheduling)

В отличие от `@Scheduled`, здесь мы управляем планировщиком программно. Создадим сервис, через который другие части приложения будут ставить задачи.

```java
import org.quartz.*;
import org.springframework.stereotype.Service;
import lombok.RequiredArgsConstructor;
import java.time.ZonedDateTime;
import java.util.Date;
import java.util.UUID;

@Service
@RequiredArgsConstructor
public class SchedulingService {

    private final Scheduler scheduler; // Главный объект Quartz

    public void scheduleEmail(String email, String subject, ZonedDateTime executionTime) {
        try {
            // 1. Создаем JobDetail (Описание задачи)
            // Мы привязываем параметры (email, subject) к этой задаче
            JobDetail jobDetail = JobBuilder.newJob(EmailJob.class)
                    .withIdentity(UUID.randomUUID().toString(), "email-jobs") // Уникальный ID и Группа
                    .usingJobData("email", email)
                    .usingJobData("subject", subject)
                    .storeDurably() // Хранить задачу, даже если нет триггеров
                    .build();

            // 2. Создаем Trigger (Когда запустить)
            Trigger trigger = TriggerBuilder.newTrigger()
                    .withIdentity(UUID.randomUUID().toString(), "email-triggers")
                    .startAt(Date.from(executionTime.toInstant())) // Точное время запуска
                    .withSchedule(SimpleScheduleBuilder.simpleSchedule()
                            .withMisfireHandlingInstructionFireNow()) // Если сервер лежал и время прошло - запустить сразу
                    .build();

            // 3. Планируем
            scheduler.scheduleJob(jobDetail, trigger);
            
            System.out.println("Задача запланирована на: " + executionTime);

        } catch (SchedulerException e) {
            e.printStackTrace();
        }
    }
}
```

Теперь, когда пользователь в контроллере нажмет "Напомнить мне завтра", вы просто вызовете `schedulingService.scheduleEmail(...)`.

-----

### 4\. Хранение задач в БД (JobStore)

По умолчанию Quartz хранит задачи в **RAM (Оперативной памяти)**. Если приложение перезагрузится — все запланированные задачи **пропадут**.

Чтобы включить персистентность (хранение в БД), нужно всего лишь добавить настройки. Quartz создаст в вашей базе кучу таблиц с префиксом `QRTZ_` (QRTZ\_TRIGGERS, QRTZ\_JOB\_DETAILS и т.д.).

**В `application.yml`:**

```yaml
spring:
  quartz:
    job-store-type: jdbc # Хранить в БД
    jdbc:
      initialize-schema: always # Spring сам создаст таблицы QRTZ_ (на проде лучше использовать Liquibase)
    properties:
      org.quartz.jobStore.isClustered: true # Включить режим кластера!
      org.quartz.scheduler.instanceId: AUTO
```

**Кластеризация (Clustering):**
Настройка `isClustered: true` делает магию.
Если у вас запущено 10 экземпляров приложения, они все смотрят в одни и те же таблицы `QRTZ_`.
Quartz использует блокировки в БД, чтобы гарантировать: **одну задачу возьмет только один сервер**. Это идеальное решение для распределенных систем.

-----

### Итоги:

1.  **Quartz** — это стандарт для сложных задач планирования.
2.  Он позволяет передавать данные (`JobDataMap`) в задачу.
3.  **JDBC JobStore** сохраняет задачи между перезагрузками.
4.  **Clustering** позволяет масштабировать планировщик на несколько серверов.