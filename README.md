项目相关介绍请移驾：https://blog.csdn.net/qq_66345100/article/details/131986713?spm=1001.2014.3001.5502

## 本地配置

1. 创建 MySQL 数据库 `hmdp`，导入 `src/main/resources/db/hmdp-schema.sql`。
2. 将 `src/main/resources/application.example.yaml` 复制为同目录下的 `application.yaml`，填写本地 MySQL 和 Redis 配置。
3. 在项目目录运行 `mvn spring-boot:run`。如需测试业务流程，请在本地加入测试数据。
