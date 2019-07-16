# Etag缓存

## 概述

根据请求头`If-None-Match`匹配返回数据.

* 如果**etag匹配**, 则返回`304`, 接口**不返回任何数据**, 从**缓存中获取数据**
* 如果**etag不匹配**, 则返回直接数据.

## 示例

### 1. 引入性状

```php
use EtagCacheStrategy
```

### 2. 替换`get`请求为`getWithCache`

场景: 

* 需要将获取单体的请求添加缓存特性
* 其他如搜索请求不添加缓存特性

将需要缓存的请求替换为缓存特性请求

**原**

```php
protected function fetchOneAction(int $id, INull $null)
{
    $this->get(
        $this->getResource().'/'.$id
    );

    return $this->isSuccess() ? $this->translateToObject() : $null;
}
```

**替换为**

```php
protected function fetchOneAction(int $id, INull $null)
{
    $this->getWithCache(
        $this->getResource().'/'.$id
    );

    return $this->isSuccess() ? $this->translateToObject() : $null;
}
```

改请求会自动引入`etag`特性.