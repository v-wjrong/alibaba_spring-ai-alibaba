# Basic Information

|      |      |
|------|------|
| Name | CompileConfig |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/CompileConfig.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig', 'com.alibaba.cloud.ai.graph.checkpoint.savers.MemorySaver', 'com.alibaba.cloud.ai.graph.store.Store', 'io.micrometer.observation.ObservationRegistry', 'java.util.Collection', 'java.util.Deque', 'java.util.Optional', 'java.util.Queue', 'java.util.Set', 'java.util.concurrent.LinkedBlockingDeque', 'java.util.stream.Collectors', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| CompileConfig | class |  |



## Class CompileConfig

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | CompileConfig |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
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

### Method List

| Name  | Type  | Description |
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




