# Spring 服务端开发实验

**通过联系人管理案例学习后端开发**　2023 秋季 · Java · Spring · Docker

[基础练习](#基础练习) · [联系人服务](#联系人服务) · [部署记录](#部署记录)

## 基础练习

| 实验 | 目标 | 源码入口 |
| --- | --- | --- |
| [01](01/) | 从 Spring Boot 应用进入首页 | [HomeController](01/taco-cloud-01/src/main/java/tacos/HomeController.java) |
| [02](02/) | 理解依赖注入和服务层职责 | [ContactServiceTest](02/contact/src/test/java/com/example/contact/ContactServiceTest.java) |
| [03](03/) | 比较注解、切面和 XML 配置 | [Contact](03/contact/) · [Section 3](03/section3/) |

## 联系人服务

第 4 至第 8 次实验使用相近的业务对象。可以先看一次请求如何进入控制器，再对照不同版本的存储与权限配置。

| 实验 | 变化 | 重点文件 |
| --- | --- | --- |
| [04](04/) | 表单录入与校验 | [ContactController](04/contact/src/main/java/com/example/contact/controller/ContactController.java) |
| [05](05/) | H2 数据持久化 | [ContactRepository](05/contact/src/main/java/com/example/contact/data/ContactRepository.java) |
| [06](06/) | MongoDB 存储实现 | [ContactRepositoryImpl](06/contact/src/main/java/com/example/contact/data/ContactRepositoryImpl.java) |
| [07](07/) | 访问控制 | [SecurityConfig](07/contact/src/main/java/com/example/contact/security/SecurityConfig.java) |
| [08](08/) | 面向客户端的 Web API | [WebAPIController](08/contact/src/main/java/com/example/contact/controller/WebAPIController.java) |

各实验是独立 Maven 工程。以第二次实验为例，先核对 [pom.xml](02/contact/pom.xml) 所需的 JDK 版本，再从仓库根目录执行单个测试类。

```bash
mvn -f 02/contact/pom.xml -Dtest=ContactServiceTest test
```

## 部署记录

[09 · 实验截图](09/screenshot/) · [10 · Docker 安装与版本验证](10/) · [11 · Ingress 与应用访问](11/)

这些目录保存当时的实验结果。数据库与容器环境需要独立准备。
