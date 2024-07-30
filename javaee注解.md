# 快速创建构造方法

全参构造：

```java
@AllArgsConstructor
```

无参构造：

```java
@NoArgsConstructor
```

# 快速生成所有字段的set,get方法，包括全参构造和无参构造

```java
@Data
```

# 链式构造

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

- ```java
  @GetMapping        @PostMapping      @PutMapping       @DeleteMapping 
  ```

  `: 这些是 `@RequestMapping` 的特定快捷方式，分别用于映射 GET, POST, PUT, DELETE 请求。