## RetryTimeLimitUtils  
计数限制服务，提供限制XX时间内调用次数不能超过XX的工具  

### 方法实现  
参考：[com.github.gserv.serv.commons.inter.RetryTimeLimitUtils](https://github.com/gserv/serv/blob/master/serv-commons/src/main/java/com/github/gserv/serv/commons/inter/RetryTimeLimitUtils.java)  

### 调用方法  

#### 定义检查规则
```java  
// 单位时间最大不能超过10次  
int limit = 10;         
// 单位时间长度，这里的10表示10分钟  
int timeLength = 10;    
// 单位时间单位，表示分钟，更多单位参考java.util.concurrent.TimeUnit类  
TimeUnit unit = TimeUnit.MINUTES;   

// 每十分钟内，每个客户端（key）调用次数不能超过10次
RetryTimeLimitUtils test = new RetryTimeLimitUtils(limit, timeLength, unit);
```

#### 请求记录
```java
// 记录一个客户端的请求行为，用key表示一个客户端。  
// 根据不同的业务逻辑决定key传入的值。
//     例如：根据浏览器拦截，可以传入sessionId；
//          根据手机号码拦截可以传入mobile；
test.logRequest("<client id>");
```

#### 检查
```java  
// 通过调用前的一个检查方法，检查某个客户端是否符合我们刚刚定义的规则  
boolean isAlloc = test.check("<client id>");
```



