## Глава 27: JWT (JSON Web Token) и Stateless Архитектура

### 1\. Анатомия JWT

JWT — это длинная строка, состоящая из трех частей, разделенных точкой: `aaaaa.bbbbb.ccccc`.

1.  **Header:** Алгоритм шифрования (обычно HS256).
2.  **Payload (Claims):** Полезные данные (JSON). Тут лежит `sub` (username), `role` (admin), `exp` (дата протухания). **Внимание:** Эта часть просто закодирована в Base64, её может прочитать любой\! Не кладите сюда пароли.
3.  **Signature:** Цифровая подпись. Она генерируется на основе Header + Payload + **Secret Key** (который знает только сервер). Если хакер изменит роль в Payload, подпись не совпадет, и сервер отвергнет токен.

-----

### 2\. Реализация на Spring Boot

Нам понадобится библиотека для генерации токенов (jjwt).

**Зависимость (`pom.xml`):**

```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.11.5</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.11.5</version>
    <scope>runtime</scope>
</dependency>
```

#### Шаг А. Утилита для работы с токеном (`JwtService`)

Этот класс отвечает за "математику": создание подписи и проверку срока действия.

```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.io.Decoders;
import io.jsonwebtoken.security.Keys;
import org.springframework.stereotype.Service;
import org.springframework.security.core.userdetails.UserDetails;
import java.security.Key;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;
import java.util.function.Function;

@Service
public class JwtService {

    // В реальном проекте ключ должен быть в environment variables!
    private static final String SECRET_KEY = "404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970";

    // 1. Генерация токена
    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        // Можно добавить roles в claims
        return createToken(claims, userDetails.getUsername());
    }

    private String createToken(Map<String, Object> claims, String subject) {
        return Jwts.builder()
                .setClaims(claims)
                .setSubject(subject) // username
                .setIssuedAt(new Date(System.currentTimeMillis()))
                .setExpiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60 * 10)) // 10 часов
                .signWith(getSignKey(), SignatureAlgorithm.HS256)
                .compact();
    }

    // 2. Валидация токена
    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
    }

    // 3. Извлечение username
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    // Вспомогательные методы...
    private <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parserBuilder()
                .setSigningKey(getSignKey())
                .build()
                .parseClaimsJws(token)
                .getBody();
    }

    private Key getSignKey() {
        byte[] keyBytes = Decoders.BASE64.decode(SECRET_KEY);
        return Keys.hmacShaKeyFor(keyBytes);
    }
    
    private boolean isTokenExpired(String token) {
        return extractClaim(token, Claims::getExpiration).before(new Date());
    }
}
```

-----

#### Шаг Б. Фильтр (`JwtAuthenticationFilter`)

Это "Таможня". Фильтр перехватывает каждый запрос, ищет хедер `Authorization`, проверяет токен и, если он валиден, **автоматически логинит пользователя** в контексте Spring Security.

```java
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import java.io.IOException;

@Component
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");
        final String jwt;
        final String userEmail;

        // 1. Проверяем наличие хедера "Bearer eyJhb..."
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        jwt = authHeader.substring(7); // Отрезаем "Bearer "
        userEmail = jwtService.extractUsername(jwt);

        // 2. Если юзер есть в токене, но еще не в контексте Security
        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            
            // Грузим детали из БД
            UserDetails userDetails = this.userDetailsService.loadUserByUsername(userEmail);

            // 3. Валидируем токен
            if (jwtService.isTokenValid(jwt, userDetails)) {
                
                // 4. Создаем объект аутентификации
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails,
                        null,
                        userDetails.getAuthorities()
                );
                
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                
                // 5. КЛАДЕМ В КОНТЕКСТ! Теперь Spring знает, что юзер залогинен.
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }
        
        // Передаем запрос дальше по цепочке
        filterChain.doFilter(request, response);
    }
}
```

-----

#### Шаг В. Интеграция в Config

Теперь нужно сказать Spring Security: "Используй мой фильтр, и не используй сессии".

```java
// В классе SecurityConfig

@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/v1/auth/**").permitAll() // Вход и Регистрация открыты
            .anyRequest().authenticated()
        )
        // ОТКЛЮЧАЕМ СЕССИИ (Stateless)
        .sessionManagement(sess -> sess.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        // Указываем провайдер аутентификации (с нашим UserDetailService и Encoder)
        .authenticationProvider(authenticationProvider())
        // ВСТАВЛЯЕМ НАШ ФИЛЬТР ПЕРЕД СТАНДАРТНЫМ
        .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

-----

### Как теперь выглядит Auth Flow?

1.  **Login:** Клиент шлет POST `/auth/login` (login/pass).
2.  **Controller:** Проверяет пароль, генерирует JWT через `jwtService.generateToken()` и отдает строку клиенту.
3.  **Next Requests:** Клиент шлет GET `/users` + Header `Authorization: Bearer <token>`.
4.  **Filter:** `JwtAuthenticationFilter` ловит запрос, проверяет подпись токена.
5.  **Context:** Если всё ок, кладет юзера в `SecurityContextHolder`.
6.  **Access:** Контроллер выполняется.

-----

### Итоги:

1.  **Stateless:** Сервер не хранит сессий. Масштабирование становится тривиальным.
2.  **JWT:** Это паспорт пользователя. Не храните там секреты, но храните роли.
3.  **Filter:** Вся магия проверки происходит в кастомном фильтре `OncePerRequestFilter`.