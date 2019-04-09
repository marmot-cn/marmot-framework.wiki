# MARMOT 后端接口框架说明文档

## 目录

* [关于框架](https://github.com/chloroplast1983/marmot-framework/wiki/Abstract)
* [规范](https://github.com/chloroplast1983/marmot-framework/wiki/Rule)
* [版本](https://github.com/chloroplast1983/marmot-framework/wiki/Version)

## <a name="abstract">框架简介</a>

该框架主要是基于**DDD**,**CQRS**,**六边形模型**的思路去架构.基于DDD领域驱动的微服务架构,我们可以更好的和用户方来分析项目需求(可以配合使用四色原型),大家可以使用通用的领域语言来讨论领域对象.使用composer做第三方package管理.

采取事件驱动模式开发:

`Command -> CommandBus -> CommandHandler -> Event`.

### 为什么要单独写一套公司内部用的框架

更多是想把基于数据库编程(一个表单为一个对象,ORM模式)的思路,解耦为领域对象和存储层.数据库的表只是作为一个存储层来考虑.领域对象是我们通用讨论的对象. 你是不是也在开发中经常遇见如下问题:

* 几乎没有使用过`interface`,`abstract`和`trait`.
* 没有深入理解过**什么是面向抽象**.
* 在日常开发中几乎很难真正使用上**设计模式**.
* 无法构建脱离于数据库的单元测试.
* 构建的`model`其实就是一张数据库表的映射, 没有任何业务逻辑, 只有一些对表的操作方法.
* 针对`MySQL`的三星索引模式**约束**`SQL`语句的使用.
* 针对接口实现`HTTP`模式的一些特性, 如
	* gzip
	* etag(前端自定义是否使用缓存)
	* ...
* 在后端接口调用上重新封装实现并行接口请求.

以上这些都是我想解决的问题. 

### 一些难点

* 没有固定开发模式, 在应用开发模式下只是大致遵循`CQRS`模式, 内部领域模型, 领域服务以及抽象层的制定都是遵循对**面向对象**的理解.
* 需要理解`SOLID`原则**重要**.

### 什么是DDD

简单来说DDD专注的是业务实现, 不费事技术实现. 这里可能简单三言两语说不清楚. 推荐一些读物方便大家理解:

![领域驱动设计](./img/DDD_1.jpg)
![实现领域驱动设计](./img/DDD_2.jpg)

### 什么是CQRS

这里不花过多篇幅解释, 有兴趣可以自行百度下**CQRS**

其实这里我想关注的视角是`Command`模式, 我把所有对业务的动作都会提炼成一个命令来体现.

查询方面我们暂时实现的是使用`ES`, 来提供查询. 至于数据同步可以使用消息队列来实现, 我们目前使用的是`RabbitMQ`

![cqrs](./img/cqrs.jpg)

### 什么是六边形模型

这里不花过多篇幅解释, 有兴趣可以自行百度下**ddd 六边形模型**

![HexagonalArchitecture](./img/HexagonalArchitecture.png)