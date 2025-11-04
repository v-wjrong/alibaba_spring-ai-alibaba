# 基础信息

|      |      |
|------|------|
| 名称 | MainGraphExecutor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/executor/MainGraphExecutor.java |
| 包名 | com.alibaba.cloud.ai.graph.executor |
| 依赖项 | ['com.alibaba.cloud.ai.graph.GraphRunnerContext', 'com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.utils.TypeRef', 'reactor.core.publisher.Flux', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference', 'com.alibaba.cloud.ai.graph.GraphRunnerContext.INTERRUPT_AFTER', 'com.alibaba.cloud.ai.graph.StateGraph.END', 'com.alibaba.cloud.ai.graph.StateGraph.ERROR', 'com.alibaba.cloud.ai.graph.StateGraph.START'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MainGraphExecutor | class |  |



## 类 MainGraphExecutor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MainGraphExecutor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nodeExecutor | NodeExecutor |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| execute | Flux<GraphResponse<NodeOutput>> |  |
| handleStartNode | Flux<GraphResponse<NodeOutput>> |  |
| handleEndNode | Flux<GraphResponse<NodeOutput>> |  |




