# Starter 选择表

> 由 `scripts/build-modules.mjs` 从 `today-infrastructure` 的 starter 模块生成，请勿手工编辑。
> 生成时框架版本：`1.0-Draft.1-SNAPSHOT`

只引需要的 starter。坐标为 `cn.taketoday:<模块名>`，版本由 BOM 或 `infra-dependencies` 管理。

## 应用启动与日志

| Starter | 说明 |
|---|---|
| `infra-starter-application` | Starter for bootstrapping TODAY INFRA applications. |
| `infra-starter-logback` | Starter for Logback logging with a bridge from Java Util Logging to SLF4J. |
| `infra-starter-logging` | Starter for the default application logging stack, based on SLF4J and Logback. |

## Web MVC 与服务器

| Starter | 说明 |
|---|---|
| `infra-starter-netty-server` | Starter for the embedded Netty web server used by Web MVC applications. |
| `infra-starter-webmvc` | Starter for Web MVC applications and REST APIs with Jackson message conversion. |
| `infra-starter-webmvc-test` | Starter for Web MVC test slices, MockMvc, and RestTestClient. |
| `infra-starter-websocket` | Starter for WebSocket endpoints and handlers in Web MVC applications. |

## Web API 与响应式

| Starter | 说明 |
|---|---|
| `infra-starter-reactor-netty` | — |
| `infra-starter-reactor-server` | Starter for the embedded Reactor Netty server used by reactive HTTP applications. |
| `infra-starter-web` | — |
| `infra-starter-webclient` | Starter for reactive HTTP clients with WebClient and Jackson support. |

## HTTP 客户端

| Starter | 说明 |
|---|---|
| `infra-starter-http-service` | Starter for declarative HTTP service clients backed by RestClient. |
| `infra-starter-restclient` | Starter for blocking HTTP clients with RestClient, RestTemplate, and Jackson support. |
| `infra-starter-restclient-test` | Starter for testing RestClient and RestTemplate with a mock HTTP server. |

## 数据访问

| Starter | 说明 |
|---|---|
| `infra-starter-jdbc` | Starter for JDBC data access and transaction management with HikariCP connection pooling. |
| `infra-starter-jdbc-test` | Starter for JDBC test slices and test database configuration. |
| `infra-starter-persistence` | Starter for lightweight JDBC persistence with entity mapping. |
| `infra-starter-sql` | Starter for initializing JDBC databases from SQL scripts. |
| `infra-starter-transaction` | Starter for declarative and programmatic transaction management. |

## 序列化

| Starter | 说明 |
|---|---|
| `infra-starter-gson` | Starter for reading and writing JSON with Gson. |
| `infra-starter-jackson` | Starter for Jackson mapper auto-configuration and customization. |
| `infra-starter-json` | Starter for reading and writing JSON with Jackson. |
| `infra-starter-jsonb` | Starter for reading and writing JSON with Jakarta JSON Binding (JSON-B) and Yasson. |

## 模板与邮件

| Starter | 说明 |
|---|---|
| `infra-starter-freemarker` | Starter for rendering FreeMarker templates, including Web MVC views. |
| `infra-starter-groovy-templates` | Starter for rendering Groovy Markup Templates, including Web MVC views. |
| `infra-starter-mail` | Starter for sending email and MIME messages with Jakarta Mail. |

## 校验与 AOP

| Starter | 说明 |
|---|---|
| `infra-starter-aspectj` | Starter for aspect-oriented programming with AspectJ. |
| `infra-starter-validation` | Starter for Jakarta Bean Validation with Hibernate Validator. |

## 测试

| Starter | 说明 |
|---|---|
| `infra-starter-test` | Starter for application testing with the Infra TestContext framework, JUnit Jupiter, AssertJ, and Mockito. |

## 数据库迁移

| Starter | 说明 |
|---|---|
| `infra-starter-flyway` | Starter for database schema migrations with Flyway. |

## 其他

| Starter | 说明 |
|---|---|
| `infra-starter-log4j2` | Starter for Log4j2 logging with SLF4J and Java Util Logging bridges. |
