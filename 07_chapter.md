## Глава 7: Написание собственного Spring Boot Starter

Это "высшая лига" конфигурации. В энтерпрайзе с микросервисной архитектурой часто возникает проблема: есть общий код (например, аудит, логирование запросов, работа с корпоративным SMS-шлюзом), который нужно копипастить в 50 микросервисов.

Копипаст — зло. Решение — **Custom Starter**.
Вы подключаете одну зависимость в `pom.xml`, пишете две строчки в `application.yml`, и вся магия настраивается сама.

### Архитектура Стартера

Правильный стартер обычно состоит из двух модулей (но для простоты часто объединяют в один):

1.  **Library Code:** Сама бизнес-логика (сервисы, DTO).
2.  **AutoConfiguration:** Конфигурационные классы, которые создают бины из библиотеки, если соблюдены условия.

-----

### Практический пример: `company-sms-starter`

Напишем стартер, который позволяет отправлять SMS.

#### Шаг 1. Зависимости (`pom.xml` стартера)

Нам нужны не `spring-boot-starter-web` (мы не сервер), а именно инструменты для автоконфигурации.

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-autoconfigure</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-configuration-processor</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

#### Шаг 2. Настройки (Properties)

```java
package com.company.sms;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "company.sms")
public class SmsProperties {
    private String url;
    private String apiKey;
    private boolean enabled = true; // Включено по умолчанию

    // Геттеры и сеттеры (Lombok @Data)
}
```

#### Шаг 3. Бизнес-логика (Service)

Обратите внимание: мы **НЕ ставим** здесь `@Service` или `@Component`. Если мы поставим аннотацию, бин создастся всегда при сканировании, а мы хотим управлять этим процессом через конфиг.

```java
package com.company.sms;

public class SmsService {
    private final String url;
    private final String apiKey;

    public SmsService(String url, String apiKey) {
        this.url = url;
        this.apiKey = apiKey;
    }

    public void send(String phone, String text) {
        System.out.println("Отправка SMS на " + phone + " через " + url);
        // Логика HTTP запроса...
    }
}
```

#### Шаг 4. Автоконфигурация (Сердце стартера)

Здесь мы собираем всё вместе, используя знания из прошлых уроков.

```java
package com.company.sms;

import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

// 1. Говорим Spring, что это автоконфигурация (замена старого @Configuration)
@AutoConfiguration 
// 2. Включаем поддержку наших Properties-классов
@EnableConfigurationProperties(SmsProperties.class)
// 3. Загружаем этот конфиг, только если класс SmsService вообще доступен в classpath
@ConditionalOnClass(SmsService.class)
// 4. Главный рубильник: включаем только если в yaml нет "enabled: false"
@ConditionalOnProperty(prefix = "company.sms", name = "enabled", havingValue = "true", matchIfMissing = true)
public class SmsAutoConfiguration {

    @Bean
    // 5. Создаем бин, ТОЛЬКО если пользователь не определил свой собственный SmsService
    @ConditionalOnMissingBean
    public SmsService smsService(SmsProperties properties) {
        return new SmsService(properties.getUrl(), properties.getApiKey());
    }
}
```

#### Шаг 5. Регистрация (META-INF) — Самое важное\!

Spring Boot не сканирует все jar-файлы подряд в поисках конфигураций (это долго). Он ищет специальные файлы-метки.

**До Spring Boot 2.7 (Old Way):**
Файл: `src/main/resources/META-INF/spring.factories`

```properties
org.springframework.boot.autoconfigure.EnableAutoConfiguration=\
  com.company.sms.SmsAutoConfiguration
```

**Spring Boot 2.7 и 3.x (Modern Way):**
Файл: `src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
Внутри просто список классов автоконфигураций:

```text
com.company.sms.SmsAutoConfiguration
```

-----

### Как это использует разработчик (Consumer)?

Разработчик в своем микросервисе делает всего два действия:

1.  **Добавляет зависимость:**

    ```xml
    <dependency>
        <groupId>com.company</groupId>
        <artifactId>company-sms-starter</artifactId>
        <version>1.0.0</version>
    </dependency>
    ```

2.  **Пишет конфиг (`application.yml`):**

    ```yaml
    company:
      sms:
        url: https://sms-gate.com
        api-key: secret
    ```

**И всё\!** Он может сразу писать в коде:

```java
@Autowired
private SmsService smsService;
```

Бин появится сам. Если он захочет отключить SMS, он просто напишет `enabled: false`.

-----

### Итоги:

1.  **Стартер** инкапсулирует настройку бинов, избавляя прикладной код от бойлерплейта.
2.  Ключевой файл для Spring Boot 3 — **`.imports`** в папке `META-INF/spring`.
3.  Используйте **`@ConditionalOnMissingBean`**, чтобы дать пользователю возможность переопределить ваши бины.