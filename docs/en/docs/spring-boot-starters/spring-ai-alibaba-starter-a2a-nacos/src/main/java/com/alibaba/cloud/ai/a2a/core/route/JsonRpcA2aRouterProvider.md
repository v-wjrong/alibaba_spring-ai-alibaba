# Basic Information

|      |      |
|------|------|
| Name | JsonRpcA2aRouterProvider |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/route/JsonRpcA2aRouterProvider.java |
| Package Name | com.alibaba.cloud.ai.a2a.core.route |
| Dependencies | ['com.alibaba.cloud.ai.a2a.core.server.JsonRpcA2aRequestHandler', 'org.springframework.http.HttpStatus', 'org.springframework.web.servlet.function.HandlerFunction', 'org.springframework.web.servlet.function.RouterFunction', 'org.springframework.web.servlet.function.RouterFunctions', 'org.springframework.web.servlet.function.ServerRequest', 'org.springframework.web.servlet.function.ServerResponse', 'java.io.IOException', 'java.time.Duration', 'java.util.function.Consumer', 'io.a2a.spec.JSONRPCResponse', 'io.a2a.spec.TaskStatusUpdateEvent', 'io.a2a.util.Utils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JsonRpcA2aRouterProvider | class |  |



## Class JsonRpcA2aRouterProvider

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | JsonRpcA2aRouterProvider |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| messageUrl | String |  |
| log = LoggerFactory.getLogger(JsonRpcA2aRouterProvider.class) | Logger |  |
| DEFAULT_MESSAGE_URL = "/a2a" | String |  |
| wellKnownUrl | String |  |
| DEFAULT_WELL_KNOWN_URL = "/.well-known/agent.json" | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getRouter | RouterFunction<ServerResponse> |  |




