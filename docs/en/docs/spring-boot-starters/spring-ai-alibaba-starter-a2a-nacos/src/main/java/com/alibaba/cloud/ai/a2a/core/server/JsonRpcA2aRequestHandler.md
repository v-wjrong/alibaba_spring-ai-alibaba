# Basic Information

|      |      |
|------|------|
| Name | JsonRpcA2aRequestHandler |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/server/JsonRpcA2aRequestHandler.java |
| Package Name | com.alibaba.cloud.ai.a2a.core.server |
| Dependencies | ['org.springframework.web.servlet.function.ServerRequest', 'java.time.Duration', 'java.util.Map', 'java.util.concurrent.Flow', 'java.util.function.Function', 'com.fasterxml.jackson.core.JsonProcessingException', 'com.fasterxml.jackson.databind.JsonNode', 'io.a2a.server.requesthandlers.JSONRPCHandler', 'io.a2a.spec.AgentCard', 'io.a2a.spec.CancelTaskRequest', 'io.a2a.spec.DeleteTaskPushNotificationConfigRequest', 'io.a2a.spec.GetTaskPushNotificationConfigRequest', 'io.a2a.spec.GetTaskRequest', 'io.a2a.spec.JSONParseError', 'io.a2a.spec.JSONRPCError', 'io.a2a.spec.JSONRPCErrorResponse', 'io.a2a.spec.JSONRPCRequest', 'io.a2a.spec.JSONRPCResponse', 'io.a2a.spec.ListTaskPushNotificationConfigRequest', 'io.a2a.spec.MessageSendParams', 'io.a2a.spec.NonStreamingJSONRPCRequest', 'io.a2a.spec.SendMessageRequest', 'io.a2a.spec.SendStreamingMessageRequest', 'io.a2a.spec.SetTaskPushNotificationConfigRequest', 'io.a2a.spec.StreamingJSONRPCRequest', 'io.a2a.spec.TaskResubscriptionRequest', 'io.a2a.spec.UnsupportedOperationError', 'io.a2a.util.Utils', 'org.reactivestreams.FlowAdapters', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JsonRpcA2aRequestHandler | class |  |



## Class JsonRpcA2aRequestHandler

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | JsonRpcA2aRequestHandler |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(JsonRpcA2aRequestHandler.class) | Logger |  |
| jsonRpcHandler | JSONRPCHandler |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| onHandler | Object |  |
| handleStreamRequest | Flux<?> |  |
| injectStreamMetadata | MessageSendParams |  |
| generateErrorResponse | JSONRPCErrorResponse |  |
| handleNonStreamRequest | JSONRPCResponse<?> |  |
| getAgentCard | AgentCard |  |
| isStreamingRequest | boolean |  |




