# 仓库根文件与示例片段

> 由 `scripts/sync-context7.mjs` 从 context7 的 `llms.txt` 生成，请勿手工编辑。
> 只保留 `infra-docs` 未覆盖的内容（README、CONTRIBUTING、infra-samples 等）；
> 文档正文的权威来源仍是 `infra-docs`，本文件用于补齐“项目怎么跑起来”这类信息。

条目 10 个（跳过：已在 infra-docs 覆盖 77、输出/占位 0、无代码 0）。

## `CONTRIBUTING.md`

### 克隆仓库并构建（Gradle Wrapper）

使用 Gradle Wrapper 构建项目，JDK 25 工具链，发布制品兼容 Java 17+。常规增量开发无需运行 clean。

```bash
# 1. 克隆你的Fork仓库
git clone https://github.com/YOUR_USERNAME/today-infrastructure.git
cd today-infrastructure

# 2. 使用项目包装器（推荐）
./gradlew build

# 3. 导入IDE
# 项目已包含Gradle配置，可直接用IntelliJ IDEA或Eclipse导入。
```

## `README.md`

### Reproduce JVM performance test with wrk

Commands to clone the today-blog example, start the application in JVM mode, and run low-concurrency and high-concurrency load tests. Requires database setup, wrk installation, and a working API endpoint.

```bash
# 克隆示例项目
git clone https://github.com/TAKETODAY/today-blog
cd today-blog

# 启动应用（JVM 模式）
./gradlew :blog-api:infraRun

# 低并发延迟测试
wrk -t2 -c10 -d30s --latency 'http://127.0.0.1:8080/api/articles?size=1'

# 高并发吞吐测试
wrk -t20 -c5000 -d1m --latency 'http://127.0.0.1:8080/api/articles?size=1'
```

### 创建最小 HTTP 接口应用

在 src/main/java/example/DemoApplication.java 中添加此代码，使用 infra-starter-webmvc 和 infra-starter-netty-server，运行环境为 JDK 17+。@InfraApplication 启用组件扫描和自动配置，@RestController 声明控制器，@GET("/hello") 映射 GET 请求，Application.run 启动应用。

```java
package example;

import infra.app.Application;
import infra.app.InfraApplication;
import infra.web.annotation.GET;
import infra.web.annotation.RestController;

@RestController
@InfraApplication
public class DemoApplication {

  public static void main(String[] args) {
    Application.run(DemoApplication.class, args);
  }

  @GET("/hello")
  public String hello() {
    return "Hello, TODAY!";
  }
}
```

### Install TODAY Infrastructure Skill

Clones the today-infra-skill repository and runs the install script. After installation, the skill is located at ~/.config/opencode/skills/infra-app-dev for use with OpenCode.

```bash
git clone https://github.com/today-tech/today-infra-skill
cd today-infra-skill
./install.sh
```

### 启动应用服务

在应用工程根目录执行，需要已配置 Gradle Wrapper 和 infra.application 插件。Windows 下使用 gradlew.bat 替代 ./gradlew。也可以在 IDE 中直接运行 DemoApplication.main() 并设置程序参数。

```bash
./gradlew infraRun --args='--server.port=8080'
```

### 克隆并运行 infra-samples 示例

首次体验直接运行示例，无需手动创建工程。需要 Git 和 JDK，首次运行时 Gradle 会下载依赖。Windows 下使用 gradlew.bat 替代 ./gradlew。

```bash
git clone https://github.com/today-tech/today-infrastructure.git
cd today-infrastructure/infra-samples
./gradlew infraRun --args='--server.port=8080'
```

### settings.gradle 配置 Gradle 插件

一般项目可在 settings.gradle 中通过 buildscript 配置插件，使用 cn.infra-tech:infra-gradle-plugin 和 $infraVersion。此配置在 IDEA 中没有代码提示，与 buildSrc 方式二选一。

```groovy
buildscript {
  repositories {
    mavenLocal()
    maven { url = "https://central.sonatype.com/repository/maven-snapshots/" }
    mavenCentral()
  }

  dependencies {
    classpath "cn.infra-tech:infra-gradle-plugin:$infraVersion"
  }
}
```

### 验证 hello 接口

服务启动后，在另一个终端执行 curl 请求，预期响应为 Hello, TODAY!。也可以直接在浏览器访问。

```bash
curl http://localhost:8080/hello
```

## `infra-samples/hello-cli/README.md`

### 运行命令行应用（infraRun）

在 infra-samples 目录执行，Windows 使用 gradlew.bat。除启动日志外输出 Hello, World!。

```bash
./gradlew :hello-cli:infraRun
```

### 打包并运行 JAR（infraJar）

版本继承自 infra-samples/gradle.properties；修改版本后请使用实际生成的 JAR 文件名。

```bash
./gradlew :hello-cli:infraJar
java -jar hello-cli/build/libs/hello-cli-1.0.jar --cli.greeting=你好 Alice
```
