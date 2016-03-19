## maven仓库  

### 发布地址
* RELEASE版本发布地址：https://raw.githubusercontent.com/gserv/serv/master/dist/release/  
* SNAPSHOT版本发布地址：https://raw.githubusercontent.com/gserv/serv/master/dist/snapshot/  

### 如何使用  

#### Maven项目
##### 1. 注册仓库地址
增加到pom.xml的project节点中（单独项目生效），或增加到{userDir}/.m2/setting.xml中（所有项目生效）
```xml
<repositories>  
	<repository>  
		<id>com.github.gserv</id>   
		<name>com.github.gserv</name>  
		<url>https://raw.githubusercontent.com/gserv/serv/master/dist/release/</url>  
		<releases>  
			<enabled>true</enabled>  
		</releases>  
		<snapshots>  
			<enabled>false</enabled>  
		</snapshots>  
	</repository>  
    <repository>  
		<id>com.github.gserv_snapshot</id>  
		<name>com.github.gserv_snapshot</name>  
		<url>https://raw.githubusercontent.com/gserv/serv/master/dist/snapshot/</url>  
		<releases>  
			<enabled>false</enabled>  
		</releases>  
		<snapshots>  
			<enabled>true</enabled>  
		</snapshots>  
	</repository>  
</repositories>  
```
##### 2. 添加依赖
增加到pom.xml的project/dependencies节点中
```xml
<dependency>
	<groupId>com.github.gserv</groupId>
	<artifactId>serv-wx</artifactId>
	<version>0.0.1-SNAPSHOT</version>
</dependency>
```

#### Gradle项目
增加到build.gradle文件中
```groovy
repositories {
	mavenCentral()
	maven {url "https://raw.githubusercontent.com/gserv/serv/master/dist/release/"}
	maven {url "https://raw.githubusercontent.com/gserv/serv/master/dist/snapshot/"}
}
dependencies {
	compile 'com.github.gserv:serv-wx:0.0.1-SNAPSHOT'
}
```

### 私有Maven仓库
发布地址中已经自动包含了Maven仓库的索引文件  
如果您已经搭建了Nexus私服，只需要将发布地址添加到您的私服中，即可在项目中直接使用依赖  
#### 创建代理仓库
1. 登陆到 Nexus 后台
2. Repositories - Add - Proxy Repository
3. 添加 Relase 代理仓库
  * Repository ID : com.github.gserv_release
  * Repository Name : com.github.gserv_release
  * Repository Policy : Relase
  * Remote Storage Location : https://raw.githubusercontent.com/gserv/serv/master/dist/release/
4. 几分钟后，在 com.github.gserv_release 仓库的 Brower Index 标签页即可看到仓库索引
5. 添加到现有仓库
  1. 找到 Public Repositories 仓库
  2. 选中 Configuration 标签页
  3. 将刚刚添加的 com.github.gserv_release 添加到 Order Group Repositories 中
  4. 在 Public Repositories 仓库的索引中即可看到 com.github.gserv_release 仓库中的内容
  5. 项目中可以直接使用 Public Repositories 仓库地址，无需增加额外的仓库地址
6. 重复2~5步，同样的方法可以添加snapshot仓库



