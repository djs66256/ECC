# tinystruct 数据库持久化 (Database Persistence)

## 何时使用 (When to Use)

使用内置的类 ORM（ORM-like）数据层进行数据库操作。它提供了一种比 JPA/Hibernate 更轻量的替代方案，使用继承 `AbstractData` 的 POJO（Plain Old Java Object）和 XML 映射文件。

## 工作原理 (How It Works)

### 架构 (Architecture)

每个表由以下内容表示：
1. **Java POJO**：继承 `AbstractData`，提供 getter/setter 方法和 `setData(Row)`。
2. **映射 XML**：位于 resources 目录下的 `ClassName.map.xml`，将 Java 字段与数据库列（DB column）绑定。

#### 关键基类：`AbstractData`
提供 CRUD 方法：
- `append()` / `appendAndGetId()`
- `update()`
- `delete()`
- `findAll()` / `findOneById()` / `findOneByKey(key, value)`
- `findWith(where, params)`
- `find(SQL, params)`

### POJO 生成（CLI）

通过自省（introspect）一个正在运行的数据库表来生成 POJO 和映射文件。

#### 配置 (Configuration)
`application.properties`：
```properties
driver=com.mysql.cj.jdbc.Driver
database.url=jdbc:mysql://localhost:3306/mydb
database.user=root
database.password=secret
```

#### 命令 (Command)
```bash
# 交互模式 (Interactive mode)
bin/dispatcher generate

# 指定表 (Specify table)
bin/dispatcher generate --tables users
```

## 示例 (Examples)

### CRUD 操作 (CRUD Operations)
```java
// CREATE
User user = new User();
user.setUsername("james");
user.append();

// READ
User user = new User();
user.setId(42);
user.findOneById();

// UPDATE
user.setEmail("new@example.com");
user.update();

// DELETE
user.delete();
```

### 带条件的查询 (Querying with Conditions)
```java
User user = new User();
Table results = user.findWith("username LIKE ?", new Object[]{"%jam%"});

// Fluent Condition Builder
Condition condition = new Condition();
condition.setRequestFields("id,username");
Table filtered = user.find(
    condition.select("`users`").and("email LIKE ?").orderBy("id DESC"),
    new Object[]{"%@example.com"}
);
```

### 映射 XML 结构 (Mapping XML Structure)
`User.map.xml`：
```xml
<mapping>
  <class name="User" table="users">
    <id name="Id" column="id" increment="true" generate="false" length="11" type="int"/>
    <property name="username" column="username" length="50" type="varchar"/>
    <property name="email" column="email" length="100" type="varchar"/>
  </class>
</mapping>
```

## 重要规则 (Important Rules)

1. **文件放置 (File Placement)**：映射 XML **必须**与 POJO 在 `src/main/resources/` 下的包路径保持一致。
2. **命名规则 (Naming)**：表名转换为单数形式作为类名（`users` → `User`）。下划线命名的列转为驼峰命名字段（`created_at` → `createdAt`）。
3. **Setter 方法 (Setters)**：在 setter 中使用 `setFieldAsXxx` 方法（例如 `setFieldAsString`）来与内部字段映射（field map）同步状态。
4. **Id 字段 (Id Field)**：Java 中的主键字段始终命名为 `Id`（继承自 `AbstractData`）。
