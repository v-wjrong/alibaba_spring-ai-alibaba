# 基础信息

|      |      |
|------|------|
| 名称 | CompileConfig |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/CompileConfig.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig', 'com.alibaba.cloud.ai.graph.checkpoint.savers.MemorySaver', 'com.alibaba.cloud.ai.graph.store.Store', 'io.micrometer.observation.ObservationRegistry', 'java.util.Collection', 'java.util.Deque', 'java.util.Optional', 'java.util.Queue', 'java.util.Set', 'java.util.concurrent.LinkedBlockingDeque', 'java.util.stream.Collectors', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| CompileConfig | class |  |



## 类 CompileConfig

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | CompileConfig |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| store | Store |  |
| interruptsBefore = Set.of() | Set<String> |  |
| saverConfig = new SaverConfig().register(new MemorySaver()) | SaverConfig |  |
| recursionLimit = 25 | int |  |
| observationRegistry = ObservationRegistry.NOOP | ObservationRegistry |  |
| lifecycleListeners = new LinkedBlockingDeque<>(25) | Deque<GraphLifecycleListener> |  |
| interruptsAfter = Set.of() | Set<String> |  |
| releaseThread = false | boolean |  |
| interruptBeforeEdge = false | boolean |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getStore | Store |  |
| builder | Builder |  |
| checkpointSaver | Optional<BaseCheckpointSaver> |  |
| interruptBeforeEdge | boolean |  |
| releaseThread | boolean |  |
| builder | Builder |  |
| recursionLimit | int |  |
| lifecycleListeners | Queue<GraphLifecycleListener> |  |
| setStore | void |  |
| observationRegistry | ObservationRegistry |  |
| interruptsAfter | Set<String> |  |
| interruptsBefore | Set<String> |  |




