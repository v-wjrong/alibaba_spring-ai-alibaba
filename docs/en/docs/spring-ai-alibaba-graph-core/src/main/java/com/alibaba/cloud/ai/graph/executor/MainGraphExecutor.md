# Basic Information

|      |      |
|------|------|
| Name | MainGraphExecutor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/executor/MainGraphExecutor.java |
| Package Name | com.alibaba.cloud.ai.graph.executor |
| Dependencies | ['com.alibaba.cloud.ai.graph.GraphRunnerContext', 'com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.action.Command', 'com.alibaba.cloud.ai.graph.action.InterruptionMetadata', 'com.alibaba.cloud.ai.graph.checkpoint.Checkpoint', 'com.alibaba.cloud.ai.graph.utils.TypeRef', 'reactor.core.publisher.Flux', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference', 'com.alibaba.cloud.ai.graph.GraphRunnerContext.INTERRUPT_AFTER', 'com.alibaba.cloud.ai.graph.StateGraph.END', 'com.alibaba.cloud.ai.graph.StateGraph.ERROR', 'com.alibaba.cloud.ai.graph.StateGraph.START'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MainGraphExecutor | class |  |



## Class MainGraphExecutor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MainGraphExecutor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nodeExecutor | NodeExecutor |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| execute | Flux<GraphResponse<NodeOutput>> |  |
| handleStartNode | Flux<GraphResponse<NodeOutput>> |  |
| handleEndNode | Flux<GraphResponse<NodeOutput>> |  |




