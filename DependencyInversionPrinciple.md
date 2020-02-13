# 依赖倒置原则（DIP）

## 概述

高层模块不应该依赖低层模块，应依赖抽象（抽象类、接口）而非具体。从而解决高层模块与低层模块的耦合，通过面向接口编程，进行解耦。

## 示例

当用户在支付订单时，原来只支持微信支付，新的需求希望可以让用户选择多种支付方式，比如可以通过支付宝支付或银联支付，对此，我们可以对支付方式进行抽象：

* 微信支付
* 支付宝支付
* 银联支付

```php
class User
{
    public function pay(IPayMode $payMode) : bool
    {
        return $payMode->pay();
    }
}

interface IPayMode
{
    public function pay() : bool;
}

class WeChatPayMode implements IPayMode
{
    public function pay() : bool
    {
        # code...
    }
}

class AliPayMode implements IPayMode
{
    public function pay() : bool
    {
        # code...
    }
}

class UnionPayMode implements IPayMode
{
    public function pay() : bool
    {
        # code...
    }
}
```

此时，`User`是高层模块，`WeChatPayMode`是低层模块，他们之间通过`IPayMode`进行解耦。