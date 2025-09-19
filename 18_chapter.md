## Глава 18: UI слой (Thymeleaf, WebJars, Static Resources)

### 1\. Thymeleaf: "Натуральные шаблоны"

Главная фишка Thymeleaf — он работает с "натуральным" HTML. Это значит, что файл шаблона можно открыть в браузере как обычный HTML-файл, и он будет выглядеть нормально (без битых тегов, как в JSP).

#### Шаг А. Подключение

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

#### Шаг Б. Контроллер (`@Controller`)

В отличие от REST API, здесь мы используем **`@Controller`** (без ResponseBody) и передаем данные через объект **`Model`**.

```java
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller // Не RestController! Мы отдаем HTML, а не JSON.
public class WebController {

    @GetMapping("/users-ui")
    public String showUsersPage(Model model) {
        // Model - это карта (Map), куда мы кладем данные для HTML
        model.addAttribute("appName", "Super Corp Admin");
        model.addAttribute("users", List.of(
            new UserDto("Ivan", "admin"),
            new UserDto("Petr", "user")
        ));
        
        // Возвращаем ИМЯ шаблона (без .html). 
        // Spring будет искать файл в src/main/resources/templates/users.html
        return "users"; 
    }
}
```

#### Шаг В. Шаблон (`src/main/resources/templates/users.html`)

Синтаксис Thymeleaf опирается на атрибуты `th:*`.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title th:text="${appName}">Заголовок по умолчанию</title>
</head>
<body>

    <h1 th:text="'Список пользователей: ' + ${appName}">Статический текст</h1>

    <table>
        <thead>
            <tr>
                <th>Имя</th>
                <th>Роль</th>
            </tr>
        </thead>
        <tbody>
            <tr th:each="user : ${users}">
                <td th:text="${user.name}">Имя заглушка</td>
                
                <td th:text="${user.role}" 
                    th:style="${user.role == 'admin'} ? 'color: red' : 'color: black'">
                    Роль
                </td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

-----

### 2\. Static Resources (CSS, JS, Images)

Где хранить картинки и стили?
Spring Boot по умолчанию автоматически раздает статику из следующих папок в `classpath`:

1.  `/static` (Самая популярная)
2.  `/public`
3.  `/resources`
4.  `/META-INF/resources`

**Пример:**
Файл лежит тут: `src/main/resources/static/css/style.css`.
В браузере он доступен по адресу: `http://localhost:8080/css/style.css`.

**Подключение в Thymeleaf:**
Используем `th:href` и специальный синтаксис `@{...}` для ссылок.

```html
<link rel="stylesheet" th:href="@{/css/style.css}" />
<img th:src="@{/images/logo.png}" />
```

-----

### 3\. WebJars (Библиотеки фронтенда через Maven)

В Java-мире мы привыкли к Maven/Gradle. Во фронтенде царит NPM.
Что делать, если мы хотим подключить **Bootstrap** или **jQuery**, но не хотим ставить Node.js и настраивать Webpack?

Используем **WebJars**. Это клиентские библиотеки, упакованные в `.jar` файлы.

#### Шаг А. Зависимость

Добавляем Bootstrap как обычную Java-библиотеку.

```xml
<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>bootstrap</artifactId>
    <version>5.3.0</version>
</dependency>

<dependency>
    <groupId>org.webjars</groupId>
    <artifactId>webjars-locator-core</artifactId>
</dependency>
```

#### Шаг Б. Использование в HTML

Все WebJars доступны по пути `/webjars/...`.
Благодаря `webjars-locator-core`, нам не нужно хардкодить версию (5.3.0) в HTML. Если мы обновим версию в pom.xml, путь останется рабочим.

```html
<head>
    <link rel="stylesheet" th:href="@{/webjars/bootstrap/css/bootstrap.min.css}" />
</head>
<body>
    <div class="container">
        <button class="btn btn-primary">Кнопка Bootstrap</button>
    </div>
    
    <script th:src="@{/webjars/bootstrap/js/bootstrap.bundle.min.js}"></script>
</body>
```

-----

### Итоги:

1.  **Thymeleaf** — идеален для генерации HTML на сервере. Он безопасен и интегрируется со Spring Security (можно скрывать кнопки по ролям).
2.  **`@Controller`** возвращает имена View, а данные кладет в **Model**.
3.  **Static resources** кладем в папку `src/main/resources/static`.
4.  **WebJars** позволяют управлять версиями JS/CSS библиотек через `pom.xml`, не таща NPM в проект.