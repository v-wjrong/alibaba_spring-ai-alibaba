# Basic Information

|      |      |
|------|------|
| Name | NodeExecutor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/executor/NodeExecutor.java |
| Package Name | com.alibaba.cloud.ai.graph.executor |
| Dependencies | ['com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.GraphRunnerContext', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.action.InterruptableAction', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.exception.RunnableErrors', 'com.alibaba.cloud.ai.graph.streaming.GraphFlux', 'com.alibaba.cloud.ai.graph.streaming.ParallelGraphFlux', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.util.StringUtils', 'reactor.core.publisher.Flux', 'reactor.core.publisher.Mono', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.atomic.AtomicReference', 'java.util.stream.Collectors', 'com.alibaba.cloud.ai.graph.GraphRunnerContext.INTERRUPT_AFTER', 'com.alibaba.cloud.ai.graph.StateGraph', 'java.util.Objects.requireNonNull'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NodeExecutor | class |  |



## Class NodeExecutor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NodeExecutor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| mainGraphExecutor | MainGraphExecutor |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getEmbedParallelGraphFlux | Optional<ParallelGraphFlux> |  |
| handleEmbeddedFlux | Flux<GraphResponse<NodeOutput>> |  |
| executeNode | Flux<GraphResponse<NodeOutput>> |  |
| execute | Flux<GraphResponse<NodeOutput>> |  |
| getEmbedFlux | Optional<Flux<GraphResponse<NodeOutput>>> |  |
| getEmbedGraphFlux | Optional<GraphFlux<?>> |  |
| handleGraphFlux | Flux<GraphResponse<NodeOutput>> |  |
| handleActionResult | Flux<GraphResponse<NodeOutput>> |  |
| handleParallelGraphFlux | Flux<GraphResponse<NodeOutput>> |  |
| handleNonStreamingResult | Flux<GraphResponse<NodeOutput>> |  |




