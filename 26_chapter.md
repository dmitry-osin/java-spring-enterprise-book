## Глава 26: Архитектура Spring Security (AuthN, AuthZ и FilterChain)

### 1\. Authentication vs Authorization

Эти два термина часто путают, но разница критична:

1.  **Authentication (Аутентификация — AuthN):** Ответ на вопрос **"Кто ты?"**.
      * *Пример:* Ввод логина и пароля. Система проверяет, что вы — это вы.
2.  **Authorization (Авторизация — AuthZ):** Ответ на вопрос **"Что тебе можно?"**.
      * *Пример:* Вы залогинились (AuthN пройден), но при попытке удалить базу данных получаете `403 Forbidden` (AuthZ не пройден, нет прав администратора).

-----

### 2\. Как это работает: Filter Chain

Spring Security работает на уровне **Servlet Filters**. Это цепочка перехватчиков, которые стоят *перед* вашим `DispatcherServlet`.

Когда приходит HTTP-запрос:

1.  Он попадает в цепочку фильтров (`SecurityFilterChain`).
2.  **UsernamePasswordAuthenticationFilter** пытается найти логин/пароль в запросе.
3.  Если успешно — создает объект "Аутентификация" и кладет его в контекст.
4.  **AuthorizationFilter** проверяет, есть ли у этого пользователя права на доступ к конкретному URL (`/admin/**`).
5.  Если всё ок — запрос летит в Контроллер. Если нет — летит исключение (`AccessDeniedException`).

-----

### 3\. Security Context Holder

Где Spring хранит информацию о том, кто сейчас залогинен? В `SecurityContextHolder`.

Это **ThreadLocal** хранилище (как MDC в логах). Оно привязано к текущему потоку.

**Как получить текущего пользователя в любом месте кода:**

```java
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.Authentication;

public void someMethod() {
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    
    if (auth != null && auth.isAuthenticated()) {
        String username = auth.getName(); // Логин
        System.out.println("Текущий юзер: " + username);
        
        // Роли/Права (Authorities)
        auth.getAuthorities().forEach(a -> System.out.println("Роль: " + a.getAuthority()));
    }
}
```

-----

### 4\. Практика: Настройка в Spring Boot 3 (Lambda DSL)

В Spring Boot 3 (Spring Security 6) старый класс `WebSecurityConfigurerAdapter` **удален**. Теперь мы просто объявляем бин `SecurityFilterChain`.

#### Шаг А. Зависимость

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

#### Шаг Б. Конфигурация (`SecurityConfig.java`)

Настроим простую схему:

  * `/public/**` — доступно всем.
  * `/admin/**` — только для админов.
  * Остальное — только для залогиненных.

<!-- end list -->

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

import static org.springframework.security.config.Customizer.withDefaults;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    // 1. Настройка фильтров (Правила доступа)
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // Отключаем CSRF (для REST API обычно отключают, так как мы не используем cookies сессии браузера)
            .csrf(csrf -> csrf.disable())
            
            // Настройка URL
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**", "/auth/**").permitAll() // Доступ всем
                .requestMatchers("/admin/**").hasRole("ADMIN")         // Только админ
                .anyRequest().authenticated()                          // Все остальное - через логин
            )
            
            // Включаем HTTP Basic (для Postman удобно)
            .httpBasic(withDefaults())
            
            // Включаем Form Login (стандартная страничка входа)
            .formLogin(withDefaults());

        return http.build();
    }

    // 2. Источник пользователей (UserDetailsService)
    // В реальном проекте здесь будет поход в базу данных (JPA)
    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails user = User.builder()
            .username("user")
            .password(passwordEncoder().encode("1234")) // Пароль должен быть зашифрован!
            .roles("USER")
            .build();

        UserDetails admin = User.builder()
            .username("admin")
            .password(passwordEncoder().encode("admin"))
            .roles("ADMIN")
            .build();

        // Храним в памяти для теста
        return new InMemoryUserDetailsManager(user, admin);
    }

    // 3. Шифратор паролей
    // Никогда не храните пароли в чистом виде!
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(); // Стандарт
    }
}
```

-----

### 5\. UserDetailsService и UserDetails

Spring Security ничего не знает про ваш Entity-класс `User`. У него есть свой интерфейс — **`UserDetails`**.

Если вы хотите грузить пользователей из БД, вам нужно:

1.  Создать класс-адаптер, который реализует `UserDetails` и оборачивает вашу Entity.
2.  Реализовать интерфейс `UserDetailsService` с одним методом `loadUserByUsername(String login)`.

Мы это реализуем на следующем шаге.

-----

### Итоги:

1.  **SecurityFilterChain** — это цепочка фильтров, проверяющая каждый запрос.
2.  **`SecurityContextHolder`** хранит текущего пользователя.
3.  В Spring Boot 3 конфигурация делается через **Lambda DSL** (`.authorizeHttpRequests(auth -> ...)`).
4.  Пароли всегда должны быть зашифрованы (`BCrypt`).