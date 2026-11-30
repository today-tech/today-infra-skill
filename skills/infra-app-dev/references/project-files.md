# 仓库根文件与示例片段

> 由 `scripts/sync-context7.mjs` 从 context7 的 `llms.txt` 生成，请勿手工编辑。
> 只保留 `infra-docs` 未覆盖的内容（README、CONTRIBUTING、infra-samples 等）；
> 文档正文的权威来源仍是 `infra-docs`，本文件用于补齐“项目怎么跑起来”这类信息。

条目 10 个（跳过：已在 infra-docs 覆盖 75、输出/占位 0、无代码 0）。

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

Commands to clone the today-blog project, start the application in JVM mode, and run low-concurrency and high-concurrency wrk tests. Requires database setup, initialization data, and wrk installed.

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

### Install TODAY Infrastructure Skill

Clones the today-infra-skill repository and runs the install script. After installation, the skill is located at ~/.config/opencode/skills/infra-app-dev for use with OpenCode.

```bash
git clone https://github.com/today-tech/today-infra-skill
cd today-infra-skill
./install.sh
```

### Run application with Gradle

Start the application on port 8080 using the Gradle wrapper. Requires the infra.application plugin. Use gradlew.bat on Windows or run DemoApplication.main() in the IDE with the program argument.

```bash
./gradlew infraRun --args='--server.port=8080'
```

### Minimal HTTP application with @InfraApplication

Create a minimal HTTP interface in src/main/java/example/DemoApplication.java. Uses @InfraApplication, @RestController, @GET, and Application.run. Requires JDK 17+ and the infra-starter-webmvc and infra-starter-netty-server dependencies.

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

### Curl index endpoint

After the service starts, verify the default Netty sample responds with HTTP 200 and 'Hello' at /index.

```bash
curl http://localhost:8080/index
```

### Clone and run infra-samples with Gradle

Quick start command to clone the repository and run the sample application on port 8080. Requires Git and JDK; Gradle downloads dependencies on first run. Use gradlew.bat on Windows.

```bash
git clone https://github.com/today-tech/today-infrastructure.git
cd today-infrastructure/infra-samples
./gradlew infraRun --args='--server.port=8080'
```

### Submodule build.gradle applying infra.application

After configuring the plugin via either method, apply the 'infra.application' plugin in submodules. Includes repositories and starter dependencies for Netty and WebMVC.

```groovy
apply plugin: "java"
apply plugin: 'infra.application'

repositories {
  mavenLocal()
  maven { url "https://central.sonatype.com/repository/maven-snapshots/" }
  maven { url "https://maven.aliyun.com/repository/public" }
  mavenCentral()
}

dependencies {
  implementation 'cn.taketoday:infra-starter-netty-server'
  implementation 'cn.taketoday:infra-starter-webmvc'
}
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
