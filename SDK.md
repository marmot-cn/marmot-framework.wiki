# SDK

## 概述

* 为什么我们要写`SDK`
* 设计思路
* 应用场景
* 编写规范

### 为什么我们要写`SDK`

当我们是用`cpd`检测我们同一**服务**内的代码时, 我们会把公共使用的部分提炼出来. 但是当我们开始拆解服务的时候, 我们很多时候会把重复的代码构建多次.  所以我们需要在编写**后端服务**的时候, 也要编写**SDK**, 最大化的避免代码重复.

**更高级别**解决代码复用问题

### 设计思路

* 插件化框架设计

### 应用场景

* 前端服务层的代码重用
* 快速组合业务网关
* 统一升级业务服务

#### 信用平台示例

![credit-sdk](./img/credit-sdk.png)

前端服务层只编写自身内部的:

* view
* 路由

所有业务代码, 调用代码均封装在`SDK`内

### 编写规范

* 入口文件统一使用`Sdk.php`, 通过`sdk`调用后端服务
* 所有文件以`.php`结尾
* 内部模块还是按照**前端服务层规范**
* 所有`Model`的时间默认为`0`, 不初始化时间


**composer.json**样例

```
{
    "name": "qixinyun/huizhong-member-sdk",
    "keywords": ["huizhong", "member", "sdk"],
    "description": "huizhong member sdk",
    "type": "library",
    "license": "MIT",
    "authors": [
        {
            "name": "chloroplast",
            "email": "41893204@qq.com"
        }
    ],
    "require": {
       "qixinyun/huizhong-sdk" : "~0.1"
    },
    "require-dev": {
        "chloroplast/marmot-framework": "~0.3",
        "phpunit/phpunit": "6.4.4",
        "squizlabs/php_codesniffer": "3.1",
        "phploc/phploc": "4.0.1",
        "pdepend/pdepend" : "2.5.2",
        "sebastian/phpcpd": "3.0.1",
        "phpmd/phpmd" : "2.6.0",
        "fzaninotto/faker": "1.7.1"
    },
    "autoload": {
        "psr-4": {
            "Sdk\\Member\\": "src"
        }
    },
    "repositories": {
        "packagist": {
            "type": "composer",
            "url": "https://packagist.laravel-china.org/"
        }
    }
}
```

#### 必须依赖

`"qixinyun/huizhong-sdk" : "~0.1"`: 是公共的`SDK`组件库, 里面包含[汇众|信用体系]项目中通用的服务组件.

#### 开发依赖

* 依赖框架代码
* 依赖开发检测代码

#### 开发脚手架

**待处理**后期我会编写为一个`zip`包, 运行`shell`即可初始化默认开发工具, 这些文件会自动加到`.gitignore`内.

	
