# 基础信息

|      |      |
|------|------|
| 名称 | JsonRpcA2aRequestHandler |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/server/JsonRpcA2aRequestHandler.java |
| 包名 | com.alibaba.cloud.ai.a2a.core.server |
| 依赖项 | ['org.springframework.web.servlet.function.ServerRequest', 'java.time.Duration', 'java.util.Map', 'java.util.concurrent.Flow', 'java.util.function.Function', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.databind.JsonNode', 'io.a2a.server.requesthandlers.JSONRPCHandler', 'io.a2a.spec.AgentCard', 'io.a2a.spec.CancelTaskRequest', 'io.a2a.spec.DeleteTaskPushNotificationConfigRequest', 'io.a2a.spec.GetTaskPushNotificationConfigRequest', 'io.a2a.spec.GetTaskRequest', 'io.a2a.spec.JSONParseError', 'io.a2a.spec.JSONRPCError', 'io.a2a.spec.JSONRPCErrorResponse', 'io.a2a.spec.JSONRPCRequest', 'io.a2a.spec.JSONRPCResponse', 'io.a2a.spec.ListTaskPushNotificationConfigRequest', 'io.a2a.spec.MessageSendParams', 'io.a2a.spec.NonStreamingJSONRPCRequest', 'io.a2a.spec.SendMessageRequest', 'io.a2a.spec.SendStreamingMessageRequest', 'io.a2a.spec.SetTaskPushNotificationConfigRequest', 'io.a2a.spec.StreamingJSONRPCRequest', 'io.a2a.spec.TaskResubscriptionRequest', 'io.a2a.spec.UnsupportedOperationError', 'io.a2a.util.Utils', 'org.reactivestreams.FlowAdapters', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JsonRpcA2aRequestHandler | class |  |



## 类 JsonRpcA2aRequestHandler

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | JsonRpcA2aRequestHandler |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(JsonRpcA2aRequestHandler.class) | Logger |  |
| jsonRpcHandler | JSONRPCHandler |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| onHandler | Object |  |
| handleStreamRequest | Flux<?> |  |
| injectStreamMetadata | MessageSendParams |  |
| generateErrorResponse | JSONRPCErrorResponse |  |
| handleNonStreamRequest | JSONRPCResponse<?> |  |
| getAgentCard | AgentCard |  |
| isStreamingRequest | boolean |  |




