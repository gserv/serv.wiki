

## 它是什么  

为了降低项目复杂性，并加快项目开发效率，大量通用组件从主项目拆分成为一种可行的解决方案  

由此而产生了serv工具包，包含以下组件  

- [基础工具包](基础工具包)  
- [微信公众账号](微信公众账号)  
- 静态资源服务支持
- 浏览器推送服务支持


## 环境依赖

### 导入serv到您的项目中

- 使用Maven仓库（推荐）  

1. 声明私有仓库，例如在Gradle中设置以下代码
```
repositories {  
    maven { url "https://raw.githubusercontent.com/wonder-sy0618/repo/master/" }  
    mavenCentral()  
}   
```

2. 声明依赖，例如在Gradle添加以下代码  
```
dependencies {  
    compile 'serv:core:1.1'  
}  
```

- 直接下载jar文件  
访问 https://github.com/wonder-sy0618/repo/tree/master/serv/core   
获取最新版jar文件，可以收到那个导入到项目中  


### 项目依赖  
- 基础依赖  
```
com.fasterxml.jackson.core   
org.springframework:spring-webmvc   
org.slf4j:slf4j-api   
org.apache.commons:commons-lang3   
```
    
- 其它依赖  
系统中还包含了一些非必需的依赖，是否需要导入取决于您所使用的功能  
将会在功能介绍中特别提醒  

## 最佳实践  
- 因为serv中包含了多种功能，建议建立一个独立的文件夹存放serv的配置
```  
src / main / resources / serv / <applicationContext-serv-XXX.xml>      
``` 
- 部分serv功能需要Controller支持，需要被dispatcher-servlet导入
    在WEB-INF/dispatcher-servlet.xml中添加以下代码   
```
<import resource="classpath:serv/applicationContext*.xml" />   
```
- 根据使用的功能，在src/main/resources/serv文件夹下创建文件即可启用相应功能