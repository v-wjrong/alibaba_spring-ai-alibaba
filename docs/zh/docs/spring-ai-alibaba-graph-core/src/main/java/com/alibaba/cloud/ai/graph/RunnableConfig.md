# 基础信息

|      |      |
|------|------|
| 名称 | RunnableConfig |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/RunnableConfig.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.internal.node.ParallelNode', 'com.alibaba.cloud.ai.graph.store.Store', 'java.util.Collections', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.concurrent.ConcurrentHashMap', 'java.util.concurrent.Executor', 'java.lang.String.format', 'java.util.Objects.requireNonNull', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| RunnableConfig | class |  |



## 类 RunnableConfig

|      |      |
|------|------|
| 访问范围 | public final |
| 类型 | class |
| 名称 | RunnableConfig |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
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




