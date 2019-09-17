## 加密

`marmot_encode`和`marmot_decode`是一套内部加密解密函数, 封装在`php`的底层扩展里面. 如果需要在模板内调用，可以通过如下方式.

```php
{'xxxx'|marmot_encode}
```