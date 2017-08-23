# **使用文档**

# 一、文件资源
1. 项目web静态资源(html、css、js等)，放在项目resources/public目录下，例：

![](https://zhukai-git.github.io/static_file.png)

服务启动后访问：`http://ip:port/login.html`

2. 服务器静态资源，可开启资源服务
```java
import com.zhukai.framework.fast.rest.FastRestApplication;
import com.zhukai.framework.fast.rest.annotation.core.EnableStaticServer;

@EnableStaticServer("/data")
public class Application {
	public static void main(String[] args) {
		FastRestApplication.run(Application.class);
	}
}

```
使用EnableStaticServer注解启动类，把本机/data目录下文件供页面访问，服务启动后：`http://ip:port/static/test.jpg`

# 二、项目配置

application.properties文件用来配置ServerConfig和DataSource，放在resources目录下,

application.properties示例
```properties
server.port=9001
server.charset=utf-8
server.fileTmp=/home/homolo/tmp/
server.sessionTimeout=1800000
server.indexPage=index.html
server.useSSL=true
server.keyStoreFile=keystore.p12
server.keyStorePassword=zhukai
server.needClientAuth=false

datasource.driverClass=com.mysql.jdbc.Driver
datasource.url=jdbc:mysql://localhost/test?useSSL=false
datasource.username=root
datasource.password=123456
datasource.timeout=2000
datasource.minConn=2
datasource.maxConn=150
```
ServerConfig配置

|配置名         |作用           |默认值|
|:-------------|:-------------|:-----|
|server.port   |启动端口号 |8080 |
|server.charset|传输字符编码 |utf-8 |
|server.fileTmp|文件上传下载的默认目录 |/tmp/ |
|server.sessionTimeout|session过期时间|1800000(毫秒)|
|server.indexPage|访问`http://ip:port`的页面 |index.html |
|server.useSSL |是否使用SSL|false|
|server.keyStoreFile |SSL证书文件名|null|
|server.keyStorePassword |SSL证书密码|null|
|server.needClientAuth |SSL是否双向认证|false|

+ *indexPage页面需放在resources/public的一级目录下*
+ *SSL证书需放在resources目录下，且只支持DER编码（[Apache/OpenSSL证书转JKS文件](https://www.myssl.cn/tools/merge-jks-cert.html)）*

DataSource配置(目前仅支持MySQL，不需数据库不用写该配置)

|配置名         |作用           |默认值    |
|:-------------|:-------------|:--------|
|datasource.driverClass   |数据库驱动 |null |
|datasource.url|数据库连接url |null |
|datasource.username|用户名 |null |
|datasource.password|密码|null|
|datasource.timeout|数据库连接超时时间|500(毫秒)|
|datasource.minConn|数据库连接池最小连接数|2|
|datasource.maxConn|数据库连接池最大连接数|100|

# 三、核心注解使用

1. @Component：在类上标记，表示此类被bean工厂管理。该注解仅有个value属性，为注册进beanFactory的别名，若不声明value，则使用类全名（包名+类名）作为别名。通过Autowired注解注入，或：
```java
@Component
public class TestComponent1{...}

@Component("test2")
public class TestComponent2{...}
...
TestComponent1 test1 = ComponentBeanFactory.getInstance().getBean(TestComponent1.class);
TestComponent2 test2 = ComponentBeanFactory.getInstance().getBean("test2", TestComponent2.class);
```
2. @Autowired：在类属性上标记，把各类beanFactory中对应的bean实例注入该属性，具有value属性，对应注册别名，若别名为类全名，则Autowired的value可省略，如：
```java
@Autowired
private TestComponent1 component1;
```
3. @RestController：嵌套Component注解，在类上标记，声明该类为rest类，其类和方法可使用RequestMapping注解，以提供rest服务。
4. @RequestMapping：在rest类或其方法上标记，value属性声明请求路径。标记在类上，value为请求路由。方法上RequestMapping可设置method属性，设置请求方式，默认支持GET和POST。
```java
@RestController
@RequestMapping("/test")
public class TestController {
    /**
     * 请求路径为/test/getAuthorInfo
     * 请求方式为GET
     */
    @RequestMapping("/getAuthorInfo", method = RequestType.GET)
    public Message getAuthorInfo() {...}
}
```
5. @Service：嵌套Component注解，在类上标记，声明该类为服务层。
6. @Transactional：在方法上标记，声明事务，当该方法执行异常时，数据库操作会回滚。
7. @Singleton：嵌套Component注解，在类上标记，声明该类为单例，每次从beanFactory获取的该对象都是同一个。
8. @Configure：在类上标记，声明该类为配置类，ServerConfig和DataSource为默认配置类，可通过`ConfigureBeanFactory.getInstance().getBean(ServerConfig.class)`或Autowired注解获得。该注解有三个属性：
+ value：类似Component注解的value
+ properties：与配置类对应的配置文件名，默认application.properties
+ prefix：配置类的属性在配置文件中的前缀，如ServerConfig的前缀为server

注：
1. Properties类可通过`PropertiesBeanFactory.getProperties("application.properties")`或Autowired注解获得
2. 若使用application.properties之外的配置文件，需要在项目入口类添加EnableConfigure注解，Properties类亦可通过以上方法获得。
```java
package com.zhukai.test.fast.rest.demo;

import com.zhukai.framework.fast.rest.FastRestApplication;
import com.zhukai.framework.fast.rest.annotation.core.EnableConfigure;

// 默认的application.properties可不用写进去
@EnableConfigure("test.properties")
public class Application {
    public static void main(String[] args) {
        FastRestApplication.run(Application.class);
    }
}
```
# 四、常用功能

## 1. `java -jar`命令启动项目
添加assembly插件，在pom文件的plugins加入assembly
```xml
   <build>
        <plugins>
            <plugin>
                <artifactId>maven-assembly-plugin</artifactId>
                <configuration>
                    <archive>
                        <manifest>
                            <!--项目启动入口-->
                            <mainClass>com.zhukai.test.fast.rest.demo.Application</mainClass>
                        </manifest>
                    </archive>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                </configuration>
            </plugin>
        </plugins>
    </build>
```
在项目的主目录下执行`mvn assembly:assembly`，然后target下会有一个××-jar-with-dependencies.jar，`java -jar`可启动该jar包

## 2. 框架已包含slf4j-log4j，可在resources目录下配置log4j.properties来替换默认的配置

logger使用：
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
...
Logger logger = LoggerFactory.getLogger(Test.class);
```

## 3. RequestMapping方法参数
注意：参数请使用封装类型，不要使用int、long等，方法参数可多个。
+ HttpRequest：本次请求的request对象
+ HttpResponse：本次请求的response对象
+ Session：会话session
+ MultipartFile：单文件上传时，参数要加RequestParam注解，如`@RequestParam("file") MultipartFile multipartFile`，RequestParam的value属性为表单file组件的name
+ MultipartFile[]：多文件上传，不用添加RequestParam注解
+ @RequestParam注解参数：url参数注入，如：`http://localhost:8080/hello?name=zhukai`，使用`@RequestParam("name") String name`
+ @RequestHeader注解参数：request请求头参数注入
+ @RequestAttribute注解参数：表单参数注入
+ @RequestBody注解参数：在接收json数据时把json转成bean或JSONObject(使用org.json和jackson)，如
`@RequestBody UserBean userBean`或`@RequestBody JSONObject jsonObject`
+ @PathVariable注解参数：url的匹配参数注入，如：
```java
@RequestMapping("/delete/{id}")
public void delete(@PathVariable("id") Integer id){
}
```
url例`http://localhost:8080/delete/1001`

## 4. request和response对象获取
```java
HttpServletRequest request = HttpContext.getInstance().getRequest();
HttpResponse response = HttpContext.getInstance().getResponse();
```
## 5. aop拦截器：可用作请求过滤、方法侦听等，同个方法可设置多个拦截器
```java
import com.zhukai.framework.fast.rest.annotation.core.Around;
import com.zhukai.framework.fast.rest.annotation.core.Aspect;
import com.zhukai.framework.fast.rest.annotation.web.RequestMapping;
import com.zhukai.framework.fast.rest.proxy.InterceptorPoint;
import com.zhukai.test.fast.rest.demo.common.MessageBuilder;
import com.zhukai.test.fast.rest.demo.common.MessageCode;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Aspect
public class WebInterceptor {
	private static final Logger logger = LoggerFactory.getLogger(WebInterceptor.class);

	@Around(packages = "com.zhukai.test.fast.rest.demo.web", methodAnnotations = RequestMapping.class)
	public Object Interceptor(InterceptorPoint point) {
		long beginTime = System.currentTimeMillis();
		String methodName = point.getSignature().getMethod().getName();
		logger.info("请求方法：" + methodName);
		Object result;
		try {
			result = point.proceed();
		} catch (Throwable throwable) {
			logger.info("exception: ", throwable);
			return MessageBuilder.build(MessageCode.SYSTEM_ERROR);
		}
		long costMs = System.currentTimeMillis() - beginTime;
		logger.info(methodName + " 请求结束，耗时：" + costMs + "ms" + "。result：" + result);
		return result;
	}
}
```
使用@Aspect标记类，@Around标记方法(可有多个方法)，Around注解以下属性：
+ packages：String[]，所要拦截方法所在类的包名
+ classes：Class[]，所要拦截方法所在类
+ classAnnotations：Class<? extends Annotation>[]，要拦截方法所在类的注解
+ methodAnnotations：Class<? extends Annotation>[]，要拦截方法的注解
+ methodNames：String[]，要拦截的方法名
+ seq：拦截顺序，默认为0。当同个方法有多个拦截器时，需要设置拦截顺序，从小到大执行

注： 除seq之外的属性都是数组类型，属性为默认值(空数组)时，表示不作限制，否则需符合数组中的一个。属性与属性之间是与的关系，例如`@Around(packages = "com.web", methodAnnotations = RequestMapping.class)`表示拦截所有在com.web包下的类中具有RequestMapping注解的方法。

## 6. 文件上传下载
集成了commons-fileupload，使用更方便

FileController.java
```java
package com.zhukai.test.fast.rest.demo.web;

import com.zhukai.framework.fast.rest.annotation.core.Autowired;
import com.zhukai.framework.fast.rest.annotation.web.PathVariable;
import com.zhukai.framework.fast.rest.annotation.web.RequestMapping;
import com.zhukai.framework.fast.rest.annotation.web.RequestParam;
import com.zhukai.framework.fast.rest.annotation.web.RestController;
import com.zhukai.framework.fast.rest.common.FileEntity;
import com.zhukai.framework.fast.rest.common.MultipartFile;
import com.zhukai.framework.fast.rest.common.RequestType;
import com.zhukai.framework.fast.rest.config.ServerConfig;
import com.zhukai.framework.fast.rest.util.Resources;
import org.apache.log4j.Logger;
import java.io.File;
import java.io.FileNotFoundException;

@RestController
@RequestMapping("/file")
public class FileController {
    private static final Logger logger = Logger.getLogger(FileController.class);
    @Autowired
    private ServerConfig serverConfig;
   
    @RequestMapping(value = "/download/{fileName}", method = RequestType.GET)
    public FileEntity download(@PathVariable("fileName") String fileName) throws FileNotFoundException {
        File file = Resources.getResourceByTmp(fileName);
        return new FileEntity(file.getName(), new FileInputStream(file));
    }

    @RequestMapping("/uploadMulti")
    public Boolean uploadMulti(MultipartFile[] multipartFiles) throws Exception {
        String tmp = serverConfig.getFileTmp();
        for (MultipartFile multipartFile : multipartFiles) {
            File file = new File(tmp + multipartFile.getOriginalFilename());
            multipartFile.transferTo(file);
        }
        return true;
    }

    @RequestMapping("/upload")
    public Boolean upload(@RequestParam("file") MultipartFile multipartFile) throws Exception {
        String tmp = serverConfig.getFileTmp();
        File file = new File(tmp + multipartFile.getOriginalFilename());
        multipartFile.transferTo(file);
        return true;
    }
}

```
resources/public/upload.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Upload</title>
</head>
<body>
<form action="http://localhost:8080/file/uploadMulti" enctype="multipart/form-data" method="post">
    <input type="file" name="file"/>
    <input type="file" name="test"/>
    <input type="submit" value="上传"/>
</form>
</body>
</html>
```

## 7. 定时任务
```java
package com.zhukai.test.fast.rest.demo.batch;

import com.zhukai.framework.fast.rest.annotation.core.Component;
import com.zhukai.framework.fast.rest.annotation.core.Scheduled;
import com.zhukai.framework.fast.rest.annotation.core.Singleton;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import java.util.concurrent.TimeUnit;

@Component
@Singleton
public class TestWorker {
    private static final Logger logger = LoggerFactory.getLogger(TestWorker.class);

    //2分钟执行一次
    @Scheduled(fixedRate = 2, timeUnit = TimeUnit.MINUTES)
    public void test() {
        logger.info("test batch ...");
    }
}
```
使用@Component标记类，@Scheduled标记方法(可有多个方法)，Scheduled注解有三个属性：
+ timeUnit：时间单位，默认java.util.concurrent.TimeUnit.MILLISECONDS(毫秒)
+ fixedRate：执行的间隔时间
+ fixedDelay：首次执行的延时，默认为0，立即执行

## 8. 全局异常处理
```java
package com.zhukai.test.fast.rest.demo;

import com.zhukai.framework.fast.rest.annotation.web.ControllerAdvice;
import com.zhukai.framework.fast.rest.annotation.web.ExceptionHandler;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@ControllerAdvice
public class GlobalExceptionHandler {
    private static final Logger logger = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(Exception.class)
    public Boolean exceptionHandler(Exception e) {
        logger.error("error", e);
        return false;
    }
}
```
使用@ControllerAdvice标记类，@ExceptionHandler标记方法(可有多个方法)，ExceptionHandler注解有两个属性：
+ value：Throwable类型的数组，表示要捕获的异常类型
+ catchSeq：捕获顺序，同个类中有多个@ExceptionHandler方法时使用，从小到大进行捕获

## 9. 项目启动初始化
```java
import com.zhukai.framework.fast.rest.annotation.core.Component;
import com.zhukai.framework.fast.rest.annotation.core.Initialize;

@Component
public class ProjectInit {

	@Initialize
	public void init() {
		System.out.println("do something ...");
	}
}
```
使用@Component标记类，@Initialize标记方法(可有多个方法)，Initialize有seq属性，表示初始化顺序，默认为0，从小到大执行

## 10. 更换项目favicon.ico
把自己的favicon.ico图片放到项目的resources目录下

# 五、类似spring-data-jpa的数据库操作
## 1. 实体自动建表
按一定的规则创建javabean，在项目启动时会在数据库生成与之对应的表，如：
```java
package com.zhukai.test.fast.rest.demo.domain.entity;

import com.zhukai.framework.fast.rest.annotation.jpa.Column;
import com.zhukai.framework.fast.rest.annotation.jpa.Entity;
import com.zhukai.framework.fast.rest.annotation.jpa.GeneratedValue;
import com.zhukai.framework.fast.rest.annotation.jpa.Id;

@Entity(name = "zk_user")
public class UserBean {

    @Id
    @GeneratedValue
    private Integer id;

    @Column(unique = true, nullable = false)
    private String username;

    private String password;

// ...省略get、set方法
}
```
### 规则说明
+ 表创建：实体上必须使用Entity注解，name是数据库中生成的表名，不指定name时，默认使用全小写的类名
+ 列创建：Entity类中所有的属性都会创建其对应的列，默认使用属性名作为列名，当有Id、GeneratedValue、Column注解标记属性时，会获得额外设置
   - Id：设置此属性为主键
   - GeneratedValue：设置列值自增长，用于整数类型的属性
   - Column：name设置列名，length设置列长度，unique设置列值唯一(默认false)，nullable设置列值可为空(默认true)
+ 外键设置：直接使用其他的Entity类作为其属性，列类型会使用其他Entity类的id列的类型
+ 索引设置：使用Entity注解的indexes属性可添加一个或多个索引。indexes类型为Index注解数组，Index注解属性为：
   - name：索引名称，不指定name会使用索引列名加其他字符串
   - unique：是否为唯一索引，默认false
   - isFull：是否为全文索引，默认false
   - columns：为哪个或哪几个列创建(联合)索引，类型是字符串数组，存放类的属性名，在建索引时会转成列名
例如，使用UserBean类
```java
// 项目启动时会生成一个名为zk_user_INDEX_username_password的联合索引
@Entity(name = "zk_user", indexes = {@Index(columns = {"username","password"})})
public class UserBean {...}
```
## 2. 数据库操作

### (1) 预定义操作
声明Repository类：使用@Repository标记一个接口，且继承CrudRepository接口，第一个泛型为要操作的Entity类，第二个泛型为该Entity类的Id注解标记的属性类型。此时，用@Autowired注入其他类，即可使用CrudRepository的接口方法操作数据库。
```java
package com.zhukai.test.fast.rest.demo.domain;

import com.zhukai.framework.fast.rest.annotation.core.Repository;
import com.zhukai.framework.fast.rest.jdbc.data.jpa.CrudRepository;
import com.zhukai.test.fast.rest.demo.domain.entity.UserBean;

@Repository
public interface UserRepository extends CrudRepository<UserBean, Integer> {

}
```
CrudRepository<T, ID>接口方法介绍

|方法|参数|说明|
|:-----|:---------|:--------------|
|save(T)|Entity对象|创建或修改Entity|
|save(List<T>)|Entity集合|创建或修改Entity集合|
|delete(ID)|Entity对象的id|删除此id的Entity|
|delete(T)|Entity对象|删除此Entity|
|count()|无|统计此类Entity的数量|
|exists(ID)|Entity对象的id|检查此id的Entity是否存在|
|exists(T)|Entity对象|检查此Entity是否存在|
|exists(Object[])|{key,value,key,value...}数组|检查是否有满足此条件的Entity|
|findOne(ID)|Entity对象的id|查询此id对应的Entity|
|findAll()|无|查询所有的Entity|
|findAll(List<ID>)|Entity对象的id集合|查询id在此集合中的所有Entity|
|findAll(Object[])|{key,value,key,value...}数组|查询所有满足此条件的Entity|

例如查询username为zhukai、password为123的所有用户：`userRepository.findAll(new Object[]{"username","zhukai","password","123"});`

### (2) 自定义操作
可在Repository类中加人自定义的方法
+ 通过方法名来定义查询条件：findBy+属性名(首字母大写)+Or/And+属性名(首字母大写)...，返回类型为List<T>或T(限制查询一条)，方法参数为按顺序的属性值，如：
```java
 UserBean findByUsernameAndPassword(String username, String password);
 List<UserBean> findByUsername(String username);
 List<UserBean> findByUsernameOrPassword(String username, String password);
 ...
```
+ QueryCondition注解定义查询条件：设置QueryCondition的value属性为where后的查询添加，返回类型为List<T>或T(限制查询一条)，可使用？参数注入，如：
```java
 @QueryCondition("rolebean.id is null or rolebean.level != ?")
 List<UserBean> getAllUsersExcludeAdmin(Integer adminLevel);
```
+ ExecuteUpdate注解自定义执行sql：设置ExecuteUpdate的value属性为需要执行的sql语句，返回类型为boolean，可使用？参数注入，如：
```java
 @ExecuteUpdate("update userbean set money = ?")
 boolean updateAllUserMoney(Double money);
```

