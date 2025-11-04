# Basic Information

|      |      |
|------|------|
| Name | RunnableConfig |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/RunnableConfig.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.internal.node.ParallelNode', 'com.alibaba.cloud.ai.graph.store.Store', 'java.util.Collections', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.Executor', 'java.lang.String.format', 'java.util.Objects.requireNonNull', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| RunnableConfig | class |  |



## Class RunnableConfig

|      |      |
|------|------|
| Access Modifier | public final |
| Type | class |
| Name | RunnableConfig |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nextNode | String |  |
| metadata | Map<String, Object> |  |
| STATE_UPDATE_METADATA_KEY = "STATE_UPDATE" | String |  |
| threadId | String |  |
| checkPointId | String |  |
| HUMAN_FEEDBACK_METADATA_KEY = "HUMAN_FEEDBACK" | String |  |
| interruptedNodes | Map<String, Object> |  |
| store | Store |  |
| streamMode | CompiledGraph.StreamMode |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| store | Store |  |
| toString | String |  |
| isInterrupted | boolean |  |
| threadId | Optional<String> |  |
| checkPointId | Optional<String> |  |
| withStreamMode | RunnableConfig |  |
| withCheckPointId | RunnableConfig |  |
| markNodeAsInterrupted | void |  |
| nextNode | Optional<String> |  |
| withNodeResumed | void |  |
| removeInterrupted | void |  |
| streamMode | CompiledGraph.StreamMode |  |
| interruptData | Optional<Object> |  |
| metadata | Optional<Map<String, Object>> |  |
| metadata | Optional<Object> |  |
| builder | Builder |  |
| builder | Builder |  |




