# 快速创建构造方法

## @AllArgsConstructor

全参构造：

```java
@AllArgsConstructor
```

## @NoArgsConstructor

无参构造：

```java
@NoArgsConstructor
```

# 快速生成所有字段的set,get方法，包括全参构造和无参构造

## @Data

```java
@Data
```

# 链式构造

## @Builder

```
@Builder
```

构建器模式允许你通过一个逐步的过程来创建一个对象，而不是在一个构造函数中一次性传递所有参数。这使得创建对象的过程更加清晰和灵活。

### 使用案例：

假设我们有一个 `Car` 类，它有多个属性，如 `model`, `year`, `color` 和 `engine`。如果我们使用传统的构造函数，当属性很多时，构造函数的参数列表会很长，这不仅难以阅读，也难以维护。

```
javapublic class Car {
    private final String model;
    private final int year;
    private final String color;
    private final Engine engine;

    // 传统构造函数
    public Car(String model, int year, String color, Engine engine) {
        this.model = model;
        this.year = year;
        this.color = color;
        this.engine = engine;
    }

    // Getters 省略
}
```

使用 `@Builder` 后，我们可以这样定义 `Car` 类：

```
javaimport lombok.Builder;

public class Car {
    private final String model;
    private final int year;
    private final String color;
    private final Engine engine;

    @Builder
    // Lombok 会在这里生成一个内部的 Builder 类
    public Car(String model, int year, String color, Engine engine) {
        this.model = model;
        this.year = year;
        this.color = color;
        this.engine = engine;
    }

    // Getters 省略
}
```

使用 `@Builder` 后，你可以这样创建 `Car` 对象：

```java
javaCar myCar = Car.builder()
    .model("Tesla Model S")
    .year(2021)
    .color("Red")
    .engine(new ElectricEngine())
    .build();
```

### 特点：

- **链式调用**：构建器方法可以链式调用，使得代码更加流畅。
- **灵活性**：可以在任何时候调用 `build()` 方法来结束构建过程。
- **不可变性**：由于构建器模式通常与不可变对象结合使用，这有助于保证对象状态的一致性。
- **减少错误**：由于可以逐步设置属性，减少了一次性构造复杂对象时的错误。

### 注意事项：

- 确保所有通过构建器设置的字段都是 `final` 的，以保持对象的不可变性。
- 如果类中存在非 `final` 字段，Lombok 将不会生成构建器，因为构建器模式通常与不可变对象结合使用。
- 使用构建器模式时，通常不生成无参构造函数，因为对象的所有属性都通过构建器设置。

# 处理 HTTP 请求的注解，用于将 HTTP 请求映射到控制器的处理方法上

## @RequestMapping

```
@GetMapping
```

```
@PostMapping  
```

```
@PutMapping //常用于update
```

```
@DeleteMapping 
```

@RequestMapping` 的特定快捷方式，分别用于映射 GET, POST, PUT, DELETE 请求。

## @PathVariable

```
@PathVariable
```

@PathVariable 是 Spring 框架中的一个注解，它用于将 Web 请求中的 URI 模板变量绑定到控制器方法的参数上。当你使用 Spring MVC 创建 RESTful Web 服务时，这个注解非常有用。

这里有一个简单的例子来说明如何使用 @PathVariable：

```
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{userId}")
    public User getUserById(@PathVariable Long userId) {
        // 根据 userId 获取用户信息
        return userService.getUserById(userId);
    }
}
```



在这个例子中，UserController 类中的 getUserById 方法使用了 @PathVariable 注解来接收 URL 中的 {userId} 部分。当客户端请求 /users/123 时，123 将被自动解析并作为 Long 类型的参数传递给 getUserById 方法。

# Spring框架中将将 HTTP 请求的参数绑定到控制器方法的参数上

## 

## @RequestParam   :基本类型的参数（int ,String等）



```
@RequestParam("")
```



```
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MyController {

    @GetMapping("/search")
    public String searchUsers(
            @RequestParam("name") String name,
            @RequestParam("age") int age) {
        return "Searching for users named " + name + " and age " + age;
    }
}
```

## @RequestBody:封装json类型的参数到封装类

```
@RequestBody
```

```
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MyController {

    @PostMapping("/users")
    public String createUser(@RequestBody User user) {
        // 使用 user 对象处理业务逻辑
        userService.save(user);
        return "User created";
    }
}
```

# Controller层

## @RestController

```
@RestController
```

在Spring框架中，`@RestController`是一个用于创建RESTful Web服务的注解。它是一个组合注解，包含了`@Controller`和`@ResponseBody`。`@Controller`表示该类是一个控制器，而`@ResponseBody`表示该控制器中的方法返回的对象直接作为响应体返回，而不是返回一个视图。

# Mapper层（持久层）

## @Mapper

```java
@Mapper
```

1. **用途**：

   - `@Mapper` 注解通常用于 MyBatis 或 MyBatis-Plus 框架中，标记一个接口为数据访问层（DAO）的映射器。
   - 它指示 MyBatis 框架，这个接口的方法需要与数据库操作相关联。

2. **使用场景**：

   - 定义数据访问操作，如查询、插入、更新、删除等。
   - 通常与 MyBatis 的 XML 映射文件或注解一起使用，指定 SQL 语句。

3. **示例**：

   ```java
   @Mapper
   public interface UserMapper {
       User selectById(@Param("id") int id);
   }
   ```

4. **与 MyBatis 集成**：

   - 在 MyBatis 配置中，需要指定 Mapper 接口的扫描路径，以便 MyBatis 能够自动扫描并注册这些接口。

## @Options(useGeneratedKeys = true,keyProperty = "id")

```
@Options(useGeneratedKeys = true,keyProperty = "id")
```

useGeneratedKeys: 当设置为true时，MyBatis会尝试使用数据库自增的主键返回值。如果数据库支持自增主键，并且你插入的数据表有自增主键，那么在执行插入操作后，MyBatis会获取这个自增的键值。

keyProperty: 指定了在插入操作后，获取到的自增键值应该赋值给哪个属性。在这个例子中，keyProperty = "id"意味着获取到的自增键值会赋值给对象的id属性。

```
import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Options;

public interface UserMapper {

    @Insert("INSERT INTO users(name, email) VALUES(#{name}, #{email})")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    int insertUser(User user);

}
```

## @Results

```
@Results
```



这里是`@Results`注解的一些关键属性：

- `id`: 结果映射的名称，通常与`@Select`中的`resultMap`属性相对应。
- `column`: 数据库列的名称。
- `property`: Java对象的属性名称。
- `javaType`: Java对象属性的类型。
- `jdbcType`: JDBC类型，用于指定数据库列的类型。
- `typeHandler`: 自定义类型处理器，用于处理特殊类型的转换。



```
import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Select;

public interface UserMapper {

​    @Select("SELECT id, name, email FROM users WHERE id = #{id}")
​    @Results({
​        @Result(property = "id", column = "id", javaType = int.class),
​        @Result(property = "name", column = "name", javaType = String.class),
​        @Result(property = "email", column = "email", javaType = String.class)
​    })
​    User getUserById(int id);

}
```



一般使用

    @Results({
        @Result(property = "id", column = "id"),
        @Result(property = "name", column = "name")
}



# Service层

## @Service

```
@Service
```

1. **组件标识**：
   - `@Service` 用于告诉 Spring 框架，被注解的类是一个服务组件，应该由 Spring 容器管理。
2. **自动装配**：
   - 与 `@Autowired` 注解结合使用时，Spring 容器可以自动装配服务层组件之间的依赖关系。

```
@Service

public class StuServiceImpl implements StuService {
    @Autowired
    private  stuMapper st;
    @Override
    public List<stu> list(){
        return st.selectAllstu();
    }
 }
    
```

```
@RestController
public class StuController {
    @Autowired
    private StuService stuService;
    }
```

# Bean的装配和依赖的注入

## @Autowired

```
@Autowired
```

在Spring框架中，`@Autowired`是一个用于依赖注入的注解，它允许自动装配bean到Spring管理的组件中。当你在一个Spring管理的bean中使用`@Autowired`注解时，Spring容器会尝试根据类型自动装配一个匹配的bean到指定的字段、构造函数或setter方法上。

字段注入**：将`@Autowired`注解直接放在字段上，Spring容器会自动注入一个匹配类型的bean。

```
public class MyService {
    @Autowired
    private MyDependency myDependency;
}
```

## @Component

`@Component`是Spring框架中的一个注解，它用来告诉Spring：这个类是一个组件，Spring应该将其纳入管理。这就好比告诉Spring：“嘿，注意这个类，它很重要，我需要在程序中用到它。”

当你在一个类上使用`@Component`注解后，Spring会做以下几件事：

1. **创建这个类的实例**：Spring会为这个类创建一个对象，就像工厂一样。
2. **管理这个实例的生命周期**：Spring会负责这个对象的创建、使用和销毁。
3. **自动装配依赖**：如果这个类需要其他对象（依赖），Spring会尝试自动找到并注入这些依赖。

简单来说，`@Component`就是告诉Spring：“这个类是一个组件，我需要它，并且可能还需要它里面的一些其他组件。”这样，Spring就可以帮你管理这些组件，让你的代码更加简洁和易于维护。

以下是衍生注解

### @Controller

使用在控制器类上

### @Service

使用在业务类

### @Repository

标注在数据访问类上（由于与mybatis整合，用得少）

## @Service

## @Mapper