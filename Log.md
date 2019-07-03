## 日志

```
"monolog/monolog": "1.23.0"
```

[pacakge地址](https://packagist.org/packages/monolog/monolog)

日志我们使用`fluentd`作为日志收集工具.

```
{
    "require": {
        "fluent/logger": "v1.0.0"
    }
}
```

[php_fluentd使用mongolog](https://github.com/chloroplast1983/readingNotes/blob/cea53a33eec28984f3c6a7354adde2dce6f2c852/%E6%9D%82%E8%AE%B0/php/php_fluentd%E4%BD%BF%E7%94%A8mongolog.md)这个是我们使用`fluentd`的测试代码.

示例中使用的是`mongo`存储, 我们在后面已经替换为使用`ES`存储了.


