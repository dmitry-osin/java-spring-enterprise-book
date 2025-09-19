## Глава 14: Object Mapping и MapStruct

### 1\. Почему MapStruct?

Раньше использовали библиотеки вроде **ModelMapper** или **Dozer**. Они работали через **Reflection** (рефлексию) в Runtime. Это медленно и ошибки вылезают только при запуске.

**MapStruct** — это стандарт современного энтерпрайза.

  * Это **Annotation Processor**.
  * Он работает на этапе **Компиляции** (`mvn clean compile`).
  * Он **генерирует код** (создает реальный класс `UserMapperImpl.java`), который делает геттеры-сеттеры.
  * **Производительность:** Работает так же быстро, как если бы вы написали код руками.
  * **Type Safety:** Если вы удалите поле, проект не скомпилируется.

-----

### 2\. Настройка (`pom.xml`)

Самая частая проблема новичков — конфликт с **Lombok**. Оба они генерируют код, и важно настроить порядок.

```xml
<dependencies>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>1.5.5.Final</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.1</version>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>1.5.5.Final</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

-----

### 3\. Создание Маппера

Допустим, у нас есть `User` (Entity) и `UserDto` (для фронта).

**Entity:**

```java
@Entity
@Getter @Setter
public class User {
    private Long id;
    private String firstName;
    private String lastName;
    private String password; // Нельзя отдавать!
    private LocalDateTime createdAt;
    private Address address; // Вложенный объект
}
```

**DTO:**

```java
@Data
public class UserDto {
    private Long id;
    private String fullName; // Вычисляемое поле (First + Last)
    private String registrationDate; // Строка вместо даты
    private String city; // Поле из вложенного объекта Address
}
```

**Интерфейс Маппера:**

```java
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;
import org.mapstruct.ReportingPolicy;

// componentModel = "spring" — делает реализацию Бином (@Component).
// unmappedTargetPolicy = IGNORE — не ругаться, если в DTO меньше полей, чем в Entity.
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.IGNORE)
public interface UserMapper {

    // MapStruct сам сопоставит поля с одинаковыми именами (id -> id)
    
    // 1. Разные имена полей
    @Mapping(target = "registrationDate", source = "createdAt", dateFormat = "dd.MM.yyyy")
    
    // 2. Маппинг вложенных объектов (Address.city -> city)
    @Mapping(target = "city", source = "address.city")
    
    // 3. Игнорируем поля (если нужно явно)
    // @Mapping(target = "password", ignore = true)
    
    // 4. Вычисляемое поле (fullName) - см. default метод ниже
    @Mapping(target = "fullName", expression = "java(entity.getFirstName() + ' ' + entity.getLastName())")
    UserDto toDto(User entity);

    // Обратный маппинг
    User toEntity(UserDto dto);
    
    // Маппинг списков работает АВТОМАТИЧЕСКИ (он в цикле вызовет toDto)
    List<UserDto> toDtoList(List<User> entities);
}
```

*Примечание по `fullName`:* Использовать `expression="java(...)"` не всегда удобно. Лучше использовать `default` методы интерфейсов Java 8 или `@AfterMapping`.

**Вариант с `@AfterMapping` (более чистый):**

```java
    @AfterMapping
    default void calculateFullName(User user, @MappingTarget UserDto dto) {
        dto.setFullName(user.getFirstName() + " " + user.getLastName());
    }
```

-----

### 4\. Использование в Сервисе

Так как мы указали `componentModel = "spring"`, MapStruct сгенерирует класс `UserMapperImpl`, повесит на него `@Component`, и мы можем его просто инжектить.

```java
@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;
    private final UserMapper userMapper; // Инжектим интерфейс!

    public List<UserDto> getAllUsers() {
        List<User> users = userRepository.findAll();
        // Одной строкой конвертируем список
        return userMapper.toDtoList(users);
    }
    
    public UserDto getUser(Long id) {
        User user = userRepository.findById(id).orElseThrow();
        return userMapper.toDto(user);
    }
}
```

-----

### 5\. Обновление существующего бина (`@MappingTarget`)

Частая задача: пришел DTO с изменениями, и нужно обновить *уже существующий* в базе Entity, не затирая ID и другие системные поля.

```java
@Mapper(componentModel = "spring")
public interface UserMapper {
    
    // Обновляет поля в entity значениями из dto
    // nullValuePropertyMappingStrategy = IGNORE — если в DTO поле null, не затирай его в Entity!
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    void updateEntityFromDto(UserDto dto, @MappingTarget User entity);
}
```

**Использование:**

```java
public void updateUser(Long id, UserDto dto) {
    User user = repo.findById(id).get();
    
    // Маппер аккуратно переложит данные из DTO в managed entity
    mapper.updateEntityFromDto(dto, user); 
    
    // repo.save(user) не нужен, если мы в транзакции (Dirty Checking), но для надежности часто пишут.
}
```

-----

### Итоги по MapStruct

1.  **MapStruct** — это стандарт. Не пишите конвертеры руками и не используйте ModelMapper.
2.  Настройте `pom.xml` правильно (порядок Lombok и MapStruct).
3.  Используйте `componentModel = "spring"`.
4.  Используйте `@MappingTarget` для частичного обновления (PATCH).