# Mysql_DDL

# create table（创建表）



```
CREATE TABLE student (
    id INT PRIMARY KEY COMMENT 'id, 唯一标识符',  -- 主键，唯一标识符
    username VARCHAR(20) NOT NULL UNIQUE COMMENT '用户名',  -- 用户名，不允许为空，且必须唯一
    name VARCHAR(10) NOT NULL COMMENT '姓名',  -- 姓名，不允许为空
    age INT,  -- 年龄，可以为空
    gender CHAR(1) DEFAULT '男'  -- 性别，默认为 '男'
) COMMENT='学生表';
```



- ### foreign key --让两张表的数据链接，保证数据的一致性和完整性

  

- ### AUTO_INCREMENT, -- 自动增长

  

- ### not null -- 非空字段

  

- ### unique --保证字段都是唯一的

  

- ### primary key --主键数据的唯一标识，唯一且非空

  

- ### default --默认约束

  

# 数据类型



## 1. 数值类型



- tinyint 小整数值
- smallint 大整数值
- mediumint 大整数值
- int 大整数值
- bigint 极大整数值
- float 单精度浮点数
- double 双精度浮点数
- decimal 小数值（精度更高）

## 2. 字符类型



- char 定长字符串
- varchar 变长字符串

## 3. 日期类型



- date 格式：YYYY-MM-DD
- time 格式：HH:MM:SS
- year 格式：YYYY
- datetime 格式：YYYY-MM-DD HH:MM:SS



# Mysql_DML

## 添加数据



- insert into 表名 （字段名1，字段名2） values(值1，值2) 指定字段添加数据

```
-- 插入数据，指定字段名和对应的值
INSERT INTO student (id, username, name, age, gender)
VALUES (1, 'zhangsan', '张三', 20, '男');
```



- insert into 表名 values(值1，值2，.....) 全部字段添加数据

```
-- 插入数据，不指定字段名，按照表定义的顺序提供值
INSERT INTO student
VALUES (2, 'lisi', '李四', 22, '女');
```



- insert into 表名 （字段名1，字段名2） values((值1，值2),值1，值2))批量添加数据（指定字段）

```
-- 批量插入数据，指定字段名和多组对应的值
INSERT INTO student (id, username, name, age)
VALUES 
(3, 'wangwu', '王五', 21),
(4, 'zhaoliu', '赵六', 23);
```



- insert into 表名 values((值1，值2,....),值1，值2,....))批量添加数据（全部字段）

```
-- 批量插入数据，不指定字段名，按照表定义的顺序提供多组值
INSERT INTO student
VALUES 
(5, 'qianba', '钱八', 24, '男'),
(6, 'wuxiu', '吴九', 25, '女');
```



## 修改数据



- update 表名 set字段名 值1，字段名2 = 值2,...[where条件]：

```
-- 更新表中特定条件下的行
UPDATE student
SET age = 22, gender = '男'
WHERE username = 'zhangsan';
```



## 删除数据



- delete from where



# Mysql_DQL

- select 字段列表
- from 表名列表

```
-- 从单个表中选择
SELECT * FROM student;

-- 从多个表中选择（例如，使用 JOIN 操作）
SELECT s.id, s.username, d.department_name 
FROM student s 
JOIN departments d ON s.department_id = d.id;
```



- where 条件列表

```
-- 根据条件选择记录
SELECT * FROM student WHERE age > 20;
```



- group by 分组字段列表

```
-- 根据某个字段分组
SELECT gender, COUNT(*) FROM student GROUP BY gender;
```



- having 分组后条件列表

```
-- 分组后应用条件
SELECT gender, AVG(age) AS average_age
FROM student
GROUP BY gender
HAVING COUNT(*) > 1;
```



- order by 排序字段列表

```
-- 根据某个字段排序
SELECT * FROM student ORDER BY age DESC;
```



- limit 分页参数

```
-- 分页查询，例如查询第 2 页，每页 10 条数据
SELECT * FROM student ORDER BY id LIMIT 10, 10;
```



### 整合



```
-- 选择特定字段，从单个表中，根据条件过滤，分组，应用分组条件，排序，分页
SELECT id, username, AVG(age) AS average_age
FROM student
WHERE age > 18
GROUP BY gender
HAVING COUNT(*) > 5
ORDER BY average_age DESC
LIMIT 0, 10;
```





# Mysql_事务，索引

## 事务



- 开启事务：start transaction;/begin;
- 提交事务:commit;
- 回滚事务:rollback;

```
START TRANSACTION;

-- 尝试插入一个新用户
INSERT INTO users (name, email) VALUES ('Charlie', 'charlie@example.com');

-- 假设在执行更新操作时发现错误
UPDATE users SET email = 'charlie_new@example.com' WHERE name = 'Charlie';

-- 检查是否有错误发生
-- 假设这里我们发现了一个错误，决定回滚
ROLLBACK;

-- 如果没有错误，可以提交事务
-- COMMIT;
```



## 索引



### 创建索引



创建索引的基本语句是 CREATE INDEX。你可以为现有表添加索引。

基本语法：

```
CREATE [UNIQUE|FULLTEXT|SPATIAL] INDEX index_name ON table_name (column_name, ...);
```



示例：

```
-- 创建一个普通索引
CREATE INDEX idx_lastname ON users (last_name);


-- 创建一个唯一索引，确保每条记录的值是唯一的
CREATE UNIQUE INDEX idx_email ON users (email);

-- 创建全文索引，适用于文本搜索
CREATE FULLTEXT INDEX idx_fulltext ON articles (content);

-- 创建空间索引，适用于地理空间数据
CREATE SPATIAL INDEX idx_location ON locations (location_column);
```



### 查看索引



要查看表上的索引，可以使用 SHOW INDEX 语句。

基本语法：

```
SHOW INDEX FROM table_name;
```



示例：

```
-- 查看 users 表的所有索引
SHOW INDEX FROM users;
```



### 删除索引



删除索引的基本语句是 DROP INDEX。

基本语法：

```
DROP INDEX index_name ON table_name;
```



示例：

```
-- 删除 users 表上的 idx_lastname 索引
DROP INDEX idx_lastname ON users;
```



完整示例 假设我们有一个 users 表，我们想要为这个表添加、查看和删除索引。

```
-- 假设 users 表已经存在，我们为其添加索引
CREATE INDEX idx_username ON users (username);

-- 查看 users 表的索引
SHOW INDEX FROM users;

-- 如果我们不再需要 idx_username 索引，可以删除它
DROP INDEX idx_username ON users;
```