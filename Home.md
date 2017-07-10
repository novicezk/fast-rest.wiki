# **开发文档**

# 一、静态文件资源
静态资源需要放在项目resources下public目录下，例：

![](https://zhukai-git.github.io/static_file.png)

服务启动后访问如：`http://ip:port/public/login.html`

# 二、项目配置

application.properties文件用来配置ServerConfig和DataSource，放在resources目录下,

application.properties示例
```
server.port=9001
server.charset=utf-8
server.fileTmp=/home/homolo/tmp
server.sessionTimeout=1800000
server.fixedRate=300000
server.showSQL=true
server.useNio=true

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
|server.fileTmp|文件上传下载的默认目录 |/tmp |
|server.sessionTimeout|session过期时间|1800000(毫秒)|
|server.fixedRate|session过时检测间隔|300000(毫秒)|
|server.showSQL|是否显示执行的sql语句|false|
|server.useNio |是否使用nio方式启动服务|true(建议true)|

DataSource配置(目前仅支持MySQL)

|配置名         |作用           |默认值|
|:-------------|:-------------|:-----|
|datasource.driverClass   |数据库驱动 |null |
|datasource.url|数据库连接url |null |
|datasource.username|用户名 |null |
|datasource.password|密码|null|
|datasource.timeout|数据库连接超时时间|500(毫秒)|
|datasource.minConn|连接池最小连接数|2|
|datasource.maxConn|连接池最大连接数|100|

# 三、注解使用

1. 


