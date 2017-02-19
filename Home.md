### 默认配置
```
端口号为2222，可在config/application.properties 中server.port进行配置
```

### 在eclipse上执行
```
以Java Application方式运行com.cml.springboot.BootApplication
```

### 使用maven程序执行
```
mvn spring-boot:run
```
### 打包
```
mvn package
```
### 执行jar
```
java -jar target/myproject-0.0.1-SNAPSHOT.jar
```
### 指定参数执行jar
```
java -jar app.jar --name="Spring"
```
### 禁止传入参数
```
SpringApplication.setAddCommandLineProperties(false).
```


