# 会话与 WebSocket

> 由 `scripts/build-refs.mjs` 从 `infra-docs` 生成，请勿手工编辑；改归类请改 `data/topics.json`。

HTTP Session 管理、WebSocket 服务端与降级。

覆盖文档：4 页（含示例 2 页）。原文位于仓库 `infra-docs/`，下方每个页面标注了路径。

## 页面索引

- **Web 会话** —— `web/session/index`
- WebSockets —— `web/websocket`
- 回退 —— `web/websocket/fallback`
- **WebSocket API** —— `web/websocket/server`

## Web 会话

> 原文：[`web/session/index`](https://github.com/today-tech/today-infrastructure/blob/master/infra-docs/modules/ROOT/pages/web/session/index.adoc)

### 概述

infra.session 是 infra-webmvc 模块的服务端会话支持。会话可以在多次 HTTP 请求之间保存属性，例如向导表单的进度或访客偏好。默认情况下，属性保存在服务端内存中，客户端通过 SESSION Cookie 携带会话 ID。

#### 启用会话

在应用的 MVC 配置类上加上 @EnableSession：

```java
import infra.context.annotation.Configuration;
import infra.session.config.EnableSession;

@Configuration
@EnableSession
class WebSessionConfig {
}
```

#### 在控制器中使用会话

声明 Session 参数会获取当前会话，必要时创建一个。只需读取已有会话时，可以声明 @Nullable Session，或调用 ServerHttpExchange.getSession(false)；没有有效会话时会得到 null。 下面的控制器在 POST /preferences/compact 中保存偏好，在 GET /preferences/layout 中读取偏好。读取不会为新访客创建会话。

```java
import org.jspecify.annotations.Nullable;

import infra.session.Session;
import infra.web.annotation.GET;
import infra.web.annotation.POST;
import infra.web.annotation.RestController;
import infra.web.annotation.SessionAttribute;

@RestController
class PreferencesController {

  @POST("/preferences/compact")
  public String enableCompactLayout(Session session) {
    session.setAttribute("layout", "compact");
    return "compact";
  }

  @GET("/preferences/layout")
  public String layout(@SessionAttribute(name = "layout", required = false) @Nullable String layout) {
    return layout != null ? layout : "comfortable";
  }
}
```

#### 存储与扩展

默认 DefaultSessionManager 使用 SessionIdResolver 在 HTTP 请求和响应之间传递 ID，并使用 SessionRepository 按 ID 查找和保存会话。按需要声明对应类型的 Bean，即可替换默认的解析器、仓库或 SessionIdGenerator。 管理后台可以通过 SessionManager.getSessionIds() 枚举会话标识，通过 getSession(id) 查询尚未过期的会话而不刷新最后访问时间，并通过 invalidateSession(id) 注销指定会话。基于 HTTP 请求的 getSession(exchange, create) 则会刷新已有会话的最后访问时间。默认内存仓库和持久化仓库均支持这些操作。枚举结果中的会话可能已过期或被其他请求注销，因此查询时需要处理空结果。应用应自行校验管理权限，并避免将真实

## WebSockets

> 原文：[`web/websocket`](https://github.com/today-tech/today-infrastructure/blob/master/infra-docs/modules/ROOT/pages/web/websocket.adoc)

### 概述

这部分的文档包含了基于 Netty 的 Websocket

## 回退

> 原文：[`web/websocket/fallback`](https://github.com/today-tech/today-infrastructure/blob/master/infra-docs/modules/ROOT/pages/web/websocket/fallback.adoc)

### 概述

在公共互联网上，限制性代理可能会阻止 WebSocket 交互，要么是因为它们未配置为传递 Upgrade 标头，要么是因为它们关闭看起来处于空闲状态的长连接。 解决此问题的方法是 WebSocket 模拟 -- 即首先尝试使用 WebSocket，然后退回到模拟 WebSocket 交互并公开相同应用级别 API 的基于 HTTP 的技术。 当前框架的 WebSocketHandlerRegistry 不提供 SockJS 注册 API，也没有内置的 SockJS HTTP 传输实现。 如需长轮询或其他 HTTP 回退方案，需要由应用自行实现或集成其他服务；不能仅通过配置 WebSocket 处理器启用。

## WebSocket API

> 原文：[`web/websocket/server`](https://github.com/today-tech/today-infrastructure/blob/master/infra-docs/modules/ROOT/pages/web/websocket/server.adoc)

### 概述

框架提供了一个 WebSocket API，您可以使用它来编写处理 WebSocket 消息的客户端和服务器端应用程序。

#### WebSocketHandler

创建一个 WebSocket 服务器就像实现 WebSocketHandler 一样简单，或者更可能是扩展 TextWebSocketHandler 或 BinaryWebSocketHandler 中的一个。 以下示例使用了 TextWebSocketHandler：

```java
public class MyHandler extends TextWebSocketHandler {

  @Override
  protected void handleTextMessage(WebSocketSession session, TextMessage message) {
    // ...
  }
}
```

#### WebSocket 握手

通过 HandshakeInterceptor 是定制初始 HTTP WebSocket 握手请求的最简单方法，它公开了 "before" 和 "after" 握手的方法。 您可以使用此类拦截器来阻止握手或使任何属性可用于 WebSocketSession。 以下示例实现 infra.web.socket.server.HandshakeInterceptor，将自定义属性传递到 WebSocket 会话：

```java
import java.util.Map;

import org.jspecify.annotations.Nullable;

import infra.web.ServerHttpExchange;
import infra.web.socket.WebSocketHandler;
import infra.web.socket.server.HandshakeInterceptor;

@Configuration
public class WebSocketConfiguration implements WebSocketConfigurer {

  @Override
  public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
    registry.addHandler(new MyHandler(), "/myHandler")
      .addInterceptors(new HandshakeInterceptor() {
        @Override
        public boolean beforeHandshake(ServerHttpExchange exchange, WebSocketHandler handler,
            Map<String, Object> attributes) {
          attributes.put("channel", "notifications");
          return true;
        }

        @Override
        public void afterHandshake(ServerHttpExchange exchange, WebSocketHandler handler,
            @Nullable Throwable exception) {
          // 握手完成或失败后的处理
        }
      });
  }

}
```

#### 允许的来源

通过 WebSocketHandlerRegistry 注册的 WebSocket 处理器默认仅接受同源请求。 也可以允许所有或指定的一组来源。 此检查主要设计用于浏览器客户端。 没有任何阻止其他类型的客户端修改 Origin 标头值（有关详细信息，请参见 RFC 6454: The Web Origin Concept）。 三种可能的行为是： 您可以配置 WebSocket 允许的来源，如下例所示：

---

> 本文件已达到 60 个示例的上限，其余内容请在 `infra-docs/` 原文查阅。
