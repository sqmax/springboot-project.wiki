老师做课程介绍时，说了我们本次项目是RESTful风格的，老师也没有说RESTful是什么意思，第一次听说这个概念,我很疑惑。:worried:    
现在项目已经完成，通过对项目的理解和搜索一些资料，做一下简单的阐述。     
* REST的全称是Representational State Transfer，翻译下来就是“表现层状态转移”。  
* REST的名称"表现层状态转化"中，省略了主语Resource。"表现层"其实指的是"资源"（Resources）的"表现层"。“资源”是REST架构或者说整个网络处理的核心。  
* Server提供的RESTful API中，URL中只使用名词来指定资源，原则上不使用动词。  
* 对资源的添加，修改，删除等操作，用HTTP协议里的动词来实现。如下：     
> GET    用来获取资源   
POST  用来新建资源（也可以用于更新资源）   
PUT    用来更新资源  
DELETE  用来删除资源  
* Server和Client之间传递某资源的一个表现形式，比如用JSON，XML传输文本。
* 用 HTTP Status Code传递Server的状态信息。比如最常用的 200 表示成功，500 表示Server内部错误等。 

### 结合本项目做具体阐述

以上归纳虽然清晰，但总归是概念。下面将结合本项目的具体情况做具体介绍。    
未完待续........  :horse_racing:    

--------------------  
详情参考：   
* 知乎热门话题：  
[RESTful](https://www.zhihu.com/topic/19579308/top-answers)   
* 阮一峰的两篇文章：   
[理解RESTful架构](http://www.ruanyifeng.com/blog/2011/09/restful.html)   
[RESTful API 设计指南](http://www.ruanyifeng.com/blog/2014/05/restful_api)      
* Spring构建RESTful Web Service的GETTING STARTED教程:     
[Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
   
