## BeanValidate  
- 接口定义参考：[serv.utils.beanvali.MessageValidateService](https://github.com/gserv/serv/blob/master/serv-commons/src/main/java/serv/commons/beanvali/MessageValidateService.java)  
- 默认实现参考：[serv.utils.beanvali.DefaultMessageValidateService](https://github.com/gserv/serv/blob/master/serv-commons/src/main/java/serv/commons/beanvali/DefaultMessageValidateService.java)  
- 调用方法  
- 实现对一个实体对象的验证服务，例如对于对象o，进行以下测试   
    - 关系运算
        - AND关系  
**"[prop1=a][prop2=b]"** ==>   
> o.getProp1().equals("a") && o.getProp2().equals("b")  

        - OR关系（注意中间的空格）  
**"[prop1=a] [prop2=b]"** ==>
> o.getProp1().equals("a") || o.getProp2().equals("b")  

    - 单值比较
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
  