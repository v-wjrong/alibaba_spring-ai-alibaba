# 基础信息

|      |      |
|------|------|
| 名称 | JsonRpcA2aRouterProvider |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/route/JsonRpcA2aRouterProvider.java |
| 包名 | com.alibaba.cloud.ai.a2a.core.route |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.core.server.JsonRpcA2aRequestHandler', 'org.springframework.http.HttpStatus', 'org.springframework.web.servlet.function.HandlerFunction', 'org.springframework.web.servlet.function.RouterFunction', 'org.springframework.web.servlet.function.RouterFunctions', 'org.springframework.web.servlet.function.ServerRequest', 'org.springframework.web.servlet.function.ServerResponse', 'java.io.IOException', 'java.time.Duration', 'java.util.function.Consumer', 'io.a2a.spec.JSONRPCResponse', 'io.a2a.spec.TaskStatusUpdateEvent', 'io.a2a.util.Utils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JsonRpcA2aRouterProvider | class |  |



## 类 JsonRpcA2aRouterProvider

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | JsonRpcA2aRouterProvider |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| messageUrl | String |  |
| log = LoggerFactory.getLogger(JsonRpcA2aRouterProvider.class) | Logger |  |
| DEFAULT_MESSAGE_URL = "/a2a" | String |  |
| wellKnownUrl | String |  |
| DEFAULT_WELL_KNOWN_URL = "/.well-known/agent.json" | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getRouter | RouterFunction<ServerResponse> |  |




