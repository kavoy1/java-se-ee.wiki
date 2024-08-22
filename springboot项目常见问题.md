# 用SQL的now()函数创建的DATE数据在java中的映射



使用java.sql.Date 对象映射该时间



```
public class stu {
    @Builder.Default
    private int id = 0;
    private String gender;
    
    
    private java.sql.Date rsTime;

}
```



# LIMIT函数和 COUNT函数一起使用在一个表会出现问题



最好分开使用，在子表中使用LIMIT再在外围使用COUNT

```
SELECT COUNT(*) AS total
FROM (
    SELECT *
    FROM db01.stu
    WHERE id = 1
    AND name = '示例名称'
    AND age = 20
    AND gender = 'M'
    AND rsTime = '示例日期' -- 这里应该是日期格式的字符串，例如 '2024-07-26'
    AND class = 14
    LIMIT 0, 10 -- 假设 page=1, pagesize=10
) AS st1;
```



# 关于请求发送的数据需要有个默认初值的问题和绑定参数的问题



使用@RequestParam注解

```
@GetMapping("/search")
public String searchUser(@RequestParam("username") String username, Model model) {
    // 使用 username 查询用户信息
    // 将查询结果添加到 Model 对象中
    model.addAttribute("user", userService.findByUsername(username));
    return "userProfile";
}

/*@RequestParam (defaultValue = "")*/
```



# mapper接口的List类型数据与XML文件中参数名绑定不了（XML报错:找不到名为“....”的数据）



```
//Mapper层：
    List<stu> testSl(@Param("ids") List<Integer> ids);
//XML文件：
    <select id="testSl" resultType="com.fxy.pojo.stu">
        SELECT * FROM db01.stu WHERE id IN
        <foreach collection="ids" item="id" open="(" separator="," close=")">
            #{id}
        </foreach>
    </select>
```



注意：@Param定义的名字要和colleerction一致！

# 网页上传的文件应该用什么类型的对象封装



一般有使用MultipartFile 封装

```
@PostMapping("/upload")
public Result FileUpload(@RequestParam("file") MultipartFile file) throws Exception{
}
```

# 关于写入本地文件夹流程



```
    @PostMapping("/upload")
    public Result FileUpload(@RequestParam("file") MultipartFile file) throws Exception{
        //获取文件完整名字
        String fileName = file.getOriginalFilename();
        //获取文件后缀
        int index = fileName.lastIndexOf(".");
        String suffix = fileName.substring(index);

        //获取UUID
        String UUID = java.util.UUID.randomUUID().toString();

        //完整名字

        String fullName = UUID  + suffix;
        
        //写入指定文件夹
        file.transferTo(new File("E:\\project\\java\\javaEE_learn\\javaweb-first-prj\\src\\main\\resources\\Files\\"+fullName));
        return Result.success();
    }
}
```



# 写入配置文件如何调用

## 1.在yml文件中配置

![image-20240822173432343](https://s2.loli.net/2024/08/22/EcMJzWiuSOZewmD.png)



## 2.创建实体类

![image-20240822173705894](https://s2.loli.net/2024/08/22/CXAMejDJTocYHRE.png)

### 3.自动注入

![image-20240822173720884](https://s2.loli.net/2024/08/22/EypaJGzuXALUnFc.png)