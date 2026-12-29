# Redis Recommend System

基于 Spring Boot 和 Redis 的本地生活点评后端。项目覆盖店铺查询、探店笔记、关注动态、签到和优惠券秒杀，可用来了解 Redis 在缓存、地理查询和异步下单中的用法。

| 业务 | 实现 |
| --- | --- |
| 店铺和店铺类型 | 按名称、类型或位置查询，使用 Redis 缓存和 GEO |
| 探店笔记与关注 | 笔记点赞、关注关系与关注动态 |
| 账户 | 验证码登录、Redis 会话和签到 |
| 优惠券秒杀 | Lua 检查库存和重复下单，Redis Stream 投递异步订单 |

## 本地运行

准备 JDK 8、Maven、MySQL 和支持 Streams 的 Redis（5.0 或以上）。在仓库根目录执行以下命令，再编辑复制出的 `application.yaml`，填写本地 MySQL 和 Redis 连接信息。

```bash
mysql -u root -p -e 'CREATE DATABASE IF NOT EXISTS hmdp CHARACTER SET utf8mb4'
mysql -u root -p hmdp < src/main/resources/db/hmdp-schema.sql
cp src/main/resources/application.example.yaml src/main/resources/application.yaml
```

配置完成后运行 `mvn spring-boot:run`。

服务默认使用 `8081` 端口。启动后可先请求公开的店铺类型接口。

```bash
curl http://localhost:8081/shop-type/list
```

初始化 SQL 只建表，因此店铺类型列表可能为空。测试查询、关注或秒杀流程前，请在本地准备对应的业务数据。登录后的请求使用 `authorization` 请求头传递登录接口返回的 token。

## 源码入口

- [控制器](src/main/java/com/hmdp/controller)定义店铺、笔记、账户和优惠券 API。
- [业务实现](src/main/java/com/hmdp/service/impl)包含缓存、关注动态和订单处理。
- [Lua 脚本](src/main/resources/lua)包含锁、秒杀校验和 Stream 初始化。
- [项目原有介绍](https://blog.csdn.net/qq_66345100/article/details/131986713)提供更多背景。
