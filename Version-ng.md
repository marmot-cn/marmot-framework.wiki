* memcached 持久化
	* 访问持久化 https://www.php.net/manual/zh/memcached.construct.php
	* session 持久化 (环境)
* bdd 测试编写方案
* api 接口测试方案
* 单元测试 70%
* 数据库pdo访问重构
* 测试代码编写代码注释
* Cache 编写interface 隔离 doctrione
* Query/* 魔术数字改为常量
* `nikic/fast-route`升级为正式版
* 自动化创建初始化文件夹`/vendor/bin/marmot`
* 冒烟测试`/vendor/bin/marmot`
* `GET /news/add`需要放到获取单条路由前面, 这个路由应该写到获取单条的前面, 否则会优先匹配的获取单条路由, 导致提示路由不存在
* api 文档自动生成