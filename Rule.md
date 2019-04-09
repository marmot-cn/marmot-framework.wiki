# 规范

## 目录

* [代码规范](#code)
* [接口规范](#api)
* [命名规范](#name)
* [注释规范](#comment)
* [版本规范](#version)

## <a name="code">代码规范</a>

代码需要尽量符合`SOLID`原则. 关于一些写代码的书请参考:

![重构](./img/refactoring.jpg)
![实现模式](./img/ImplementationPatterns.jpg)
![代码大全](./img/codeComplete.jpg)

## <a name="api">接口规范</a>

接口规范我们是以[jsonapi](http://jsonapi.org/)为媒体协议, 详细可以点击查看. 至于接口具体设计请参考:

![restful](./img/restful.jpg)

### 接口请求规范

#### 客户端

1. 必须发送`json api`格式数据并且携带头`Content-Type: application/vnd.api+json`, 且不能有任何其他媒体类型参数(media type parameters).
2. 必须在`accpet`header中声明媒体类型`application/vnd.api+json`至少一次.

#### 服务端

1. 服务端必须在返回`jsonapi`数据时携带头`Content-Type: application/vnd.api+json`且没有其他媒体类型参数(media type parameters).
2. 服务端必须响应`415 Unsupported Media Type`状态码如果一个请求包含了头`Content-Type: application/vnd.api+json`且还带有媒体类型参数(media type parameters).
3. 服务端必须响应`406 Not Acceptable`状态码如果一个请求包含`Accept:application/vnd.api+json`且还带有媒体类型参数(media type parameters).

##### media type parameters

A media type is composed of a type, a subtype, and optional parameters.

`top-level type name / subtype name [ ; parameters ]`

`top-level type name / [ tree. ] subtype name [ +suffix ] [ ; parameters ]`

## <a name="name">命名规范</a>

1. 变量命名为`驼峰`.
2. 类的命名规则为第`一`个字母`大写`.
3. Command命名规范: `动词`+`名称`+`Command`
4. Repository命名规范: `名称`+`Repository`
5. Persistence命名规范: `名称`+`Db|Cache`
6. Query命名规范: `名称`+`FragmentCacheQuery|RowCacheQuery|RowQuery|SearchQuery|VectorQuery`

## <a name="comment">注释规范</a>

参考[phpdoc](https://www.phpdoc.org// "phpdoc")

原则上在我们内部是不推荐带么写注释的, 我们希望写的代码可以让其他开发人员易于理解. 可以推荐一些读物:

![编写可读代码的艺术](./img/comment_1.jpg)
![代码整洁之道](./img/comment_2.jpg)

## <a name="version">版本规范</a>

`MAJOR.MINOR.PATCH`

* `MAJOR`: 改变意味着其中包含向后不兼容的修改.
* `MINOR`: 改变意味这有新功能的增加,但应该是向后兼容的.
* `PATCH`: 改变代表对已有功能的缺陷修复