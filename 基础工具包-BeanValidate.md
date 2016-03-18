## BeanValidate  
实体验证服务，支持对一个VO对象进行属性验证  

### 接口定义  
参考：[com.github.gserv.serv.utils.beanvali.MessageValidateService](https://github.com/gserv/serv/blob/master/serv-commons/src/main/java/com/github/gserv/serv/commons/beanvali/MessageValidateService.java)  
### 默认实现  
参考：[com.github.gserv.serv.utils.beanvali.DefaultMessageValidateService](https://github.com/gserv/serv/blob/master/serv-commons/src/main/java/com/github/gserv/serv/commons/beanvali/DefaultMessageValidateService.java)  
### 调用方法  
#### 基本验证  
```java  
// create MessageValidateService object
MessageValidateService valid = new DefaultMessageValidateService();
// generator test object
Map<String, Object> obj = new HashMap<String, Object>();
obj.put("toUserName", "to1");
obj.put("fromUserName", "to2");
Map<String, Object> chi = new HashMap<String, Object>();
chi.put("cc", "aa");
obj.put("chi", chi);
// do test
boolean rs = valid.validate("[chi.cc=aa]", obj);
// output result
System.out.println("result : " + rs);
```  
  
output
> result : true

#### 带有返回对象的验证
```java  
// create MessageValidateService object
MessageValidateService valid = new DefaultMessageValidateService();
// generator test object
Map<String, Object> obj = new HashMap<String, Object>();
obj.put("toUserName", "to1");
obj.put("fromUserName", "to2");
Map<String, Object> chi = new HashMap<String, Object>();
chi.put("cc", "aa");
obj.put("chi", chi);
// Prepare an context object
Map<String, Object> context = new HashMap<String, Object>();
// do test
boolean rs = valid.validate("[chi.cc?=a(.*?)]", obj, context);
// output result
System.out.println("result : " + rs);
System.out.println(context);
```  
  
output
> result : true  
> {1=a}  

### 实现对一个实体对象的验证服务，例如对于对象o，支持进行以下测试   
#### 关系运算
- AND关系  
**"[prop1=a][prop2=b]"** ==>   
> o.getProp1().equals("a") && o.getProp2().equals("b")  

- OR关系（注意中间的空格）  
**"[prop1=a] [prop2=b]"** ==>
> o.getProp1().equals("a") || o.getProp2().equals("b")  

#### 单值比较
- 等于   
**"[prop1=a]"** ==>  
> o.getProp1().equals("a")  

- 不等于   
**"[prop1!=a]"** ==>   
> !o.getProp1().equals("a")  

- 包含   
**"[prop1*=a]"** ==>   
> o.getProp1().indexOf("a") != -1  

- 开始于    
**"[prop1^=a]"** ==>   
> o.getProp1().startsWith("a") != -1  

- 结束于     
**"[prop1$=a]"** ==>    
> o.getProp1().endsWith("a") != -1  

- 正则匹配（_正则匹配支持组获取，请参考:[带有返回对象的验证](#%E5%B8%A6%E6%9C%89%E8%BF%94%E5%9B%9E%E5%AF%B9%E8%B1%A1%E7%9A%84%E9%AA%8C%E8%AF%81)_）     
**"[prop1?=a]"** ==>    
> Pattern.compile("a").matcher(o.getProp1())    


  