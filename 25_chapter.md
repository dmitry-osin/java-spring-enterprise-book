## Глава 25: Безопасность соединения (SSL, HTTPS и SSL Bundles)

### 1\. Keystore vs Truststore

Прежде чем писать конфиг, нужно понять разницу между двумя хранилищами ключей. Это путают 50% разработчиков.

  * **KeyStore (Хранилище ключей):** Это "Паспорт" вашего сервиса. Там лежит **Приватный ключ** (Private Key) и ваш Сертификат. Он нужен, чтобы доказать клиенту: "Я — сервер `bank-api.com`, вот мой документ".
  * **TrustStore (Хранилище доверия):** Это "Список разрешенных контактов". Там лежат **Публичные сертификаты** (Public Keys) внешних сервисов, которым вы доверяете. Если вы хотите вызвать сторонний API по HTTPS, его сертификат (или корневой CA) должен быть в вашем TrustStore.

В современном мире стандартом формата файла является **PKCS12** (расширение `.p12`), который пришел на смену старому JKS.

-----

### 2\. Генерация сертификата (для локального теста)

Чтобы включить HTTPS локально, нам нужен самоподписанный сертификат. Сгенерируем его командой `keytool` (входит в JDK).

Выполните в консоли:

```bash
keytool -genkeypair -alias my-app-key -keyalg RSA -keysize 2048 -storetype PKCS12 -keystore keystore.p12 -validity 3650
```

*(Вас попросят ввести пароль, например `secret`, и данные о владельце. На локалке можно вводить что угодно).*

Полученный файл `keystore.p12` кладем в папку `src/main/resources`.

-----

### 3\. SSL Bundles (Новый подход Spring Boot 3.1+)

Раньше мы настраивали SSL через `server.ssl.key-store=...`. Это работало, но только для входящих запросов. А если нам нужно настроить RestTemplate для исходящих? Или подключиться к Kafka по SSL? Приходилось дублировать настройки.

**SSL Bundles** — это абстракция. Мы описываем сертификаты в одном месте, даем им имена, и используем везде.

**Конфигурация (`application.yml`):**

```yaml
spring:
  ssl:
    bundle:
      jks:
        # Объявляем бандл с именем "web-server-bundle"
        web-server-bundle:
          key:
            alias: my-app-key
          keystore:
            location: classpath:keystore.p12
            password: secret
            type: PKCS12
        
        # Объявляем второй бандл для клиента (если мы стучимся во внешнюю систему)
        external-api-bundle:
          truststore:
            location: classpath:truststore.p12 # Файл с публичными ключами партнеров
            password: changeit

server:
  port: 8443 # Стандартный порт для HTTPS
  ssl:
    # Просто ссылаемся на имя бандла!
    bundle: web-server-bundle
    enabled: true
```

Теперь, если вы запустите приложение, Tomcat поднимется на порту 8443 с HTTPS.
Попытка зайти по HTTP выдаст ошибку.

-----

### 4\. Горячая перезагрузка (Hot Reloading)

Главная фишка SSL Bundles: **возможность обновить сертификат без перезагрузки приложения**.
В энтерпрайзе сертификаты "протухают" (истекает срок действия). Раньше приходилось перезапускать сервис ночью, чтобы подхватить новый файл.

Теперь Spring следит за файлом.

```yaml
spring:
  ssl:
    bundle:
      jks:
        web-server-bundle:
          reload-on-update: true # <--- Магия здесь
```

Если DevOps подменит файл `keystore.p12` на диске работающего сервера, Spring это увидит и обновит SSL-контекст на лету.

-----

### 5\. Использование SSL Bundles в коде (RestTemplate)

Допустим, вам нужно вызвать внешний сервис, у которого самоподписанный сертификат (или корпоративный CA). Обычный `RestTemplate` выбросит ошибку `SSLHandshakeException`.

Нам нужно "скормить" ему наш `external-api-bundle` из настроек.

```java
import org.springframework.boot.ssl.SslBundles;
import org.springframework.boot.web.client.RestTemplateBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestTemplate;

@Configuration
public class ClientConfig {

    // SslBundles — это хранилище всех настроенных бандлов из yaml
    @Bean
    public RestTemplate secureRestTemplate(RestTemplateBuilder builder, SslBundles sslBundles) {
        
        return builder
                // Одной строкой применяем SSL настройки по имени бандла!
                .setSslBundle(sslBundles.getBundle("external-api-bundle"))
                .build();
    }
}
```

Теперь этот `RestTemplate` доверяет всем сертификатам, которые лежат в `truststore.p12`, указанном в конфиге.

-----

### Итоги:

1.  **SSL Bundles** — единый, централизованный способ настройки сертификатов в Spring Boot 3.1+.
2.  Позволяет обновлять сертификаты **без рестарта** (`reload-on-update`).
3.  Легко применять настройки SSL к **Tomcat** (`server.ssl.bundle`) и к **RestTemplate** (`builder.setSslBundle`).
4.  В продакшне сертификаты обычно не хранят в `resources` (внутри JAR), а монтируют как внешние файлы (`file:/etc/certs/key.p12`), чтобы их можно было менять.