# Basic Information

|      |      |
|------|------|
| Name | GraphRunner |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/GraphRunner.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.executor.MainGraphExecutor', 'reactor.core.publisher.Flux', 'java.util.Optional', 'java.util.concurrent.atomic.AtomicReference'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphRunner | class |  |



## Class GraphRunner

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphRunner |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| config | RunnableConfig |  |
| mainGraphExecutor | MainGraphExecutor |  |
| resultValue = new AtomicReference<>() | AtomicReference<Object> |  |
| compiledGraph | CompiledGraph |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| run | Flux<GraphResponse<NodeOutput>> |  |
| resultValue | Optional<Object> |  |




