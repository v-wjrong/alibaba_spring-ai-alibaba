# 基础信息

|      |      |
|------|------|
| 名称 | NodeExecutor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/executor/NodeExecutor.java |
| 包名 | com.alibaba.cloud.ai.graph.executor |
| 依赖项 | ['com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.GraphRunnerContext', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.action.InterruptableAction', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.exception.RunnableErrors', 'com.alibaba.cloud.ai.graph.streaming.GraphFlux', 'com.alibaba.cloud.ai.graph.streaming.ParallelGraphFlux', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.util.StringUtils', 'reactor.core.publisher.Flux', 'reactor.core.publisher.Mono', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'java.util.concurrent.CompletableFuture', 'java.util.concurrent.atomic.AtomicReference', 'java.util.stream.Collectors', 'com.alibaba.cloud.ai.graph.GraphRunnerContext.INTERRUPT_AFTER', 'com.alibaba.cloud.ai.graph.StateGraph', 'java.util.Objects.requireNonNull'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NodeExecutor | class |  |



## 类 NodeExecutor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NodeExecutor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mainGraphExecutor | MainGraphExecutor |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




