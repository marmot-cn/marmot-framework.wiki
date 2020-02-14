# DataCacheQuery

## 概述

数据缓存，针对**单独**的数据进行缓存，主要包含以下：

* `save`保存数据
* `del`删除数据
* `get`获取数据

## 使用说明

底层框架已使用抽象类进行封装，使用时直接**继承父类**即可

## 示例

```php
class MemberSessionDataCacheQuery extends DataCacheQuery
{
    public function __construct()
    {
        parent::__construct(new MemberSessionCache());
    }
}
```
* `new MemberSessionCache()`缓存层