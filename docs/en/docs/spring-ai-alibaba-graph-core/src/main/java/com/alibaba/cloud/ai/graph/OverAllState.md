# Basic Information

|      |      |
|------|------|
| Name | OverAllState |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/OverAllState.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'com.alibaba.cloud.ai.graph.store.Store', 'org.springframework.ai.util.json.JsonParser', 'org.springframework.util.CollectionUtils', 'java.io.Serializable', 'java.util', 'java.util.function.BinaryOperator', 'java.util.function.Function', 'java.util.stream.Collector', 'java.util.stream.Stream', 'com.alibaba.cloud.ai.graph.utils.CollectionsUtils.entryOf', 'java.util.Collections.unmodifiableMap', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| OverAllState | class |  |



## Class OverAllState

|      |      |
|------|------|
| Access Modifier | public final |
| Type | class |
| Name | OverAllState |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| store | Store |  |
| keyStrategies | Map<String, KeyStrategy> |  |
| DEFAULT_INPUT_KEY = "input" | String |  |
| data | Map<String, Object> |  |
| MARK_FOR_REMOVAL = new Object() | Object |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| snapShot | Optional<OverAllState> |  |
| updateStateWithKeyStrategies | void |  |
| updateStateBySchema | void |  |
| value | Optional<T> |  |
| value | Optional<T> |  |
| value | T |  |
| getStore | Store |  |
| toString | String |  |
| clear | void |  |
| mergeFunction | Object |  |
| registerKeyAndStrategy | OverAllState |  |
| toMapRemovingNulls | Collector<T, ?, Map<K, U>> |  |
| toMapAllowingNulls | Collector<T, ?, Map<K, U>> |  |
| updateState | Map<String, Object> |  |
| reset | void |  |
| input | OverAllState |  |
| cover | void |  |
| updatePartialStateFromSchema | Map<String, Object> |  |
| keyVerify | boolean |  |
| hasCommonKey | boolean |  |
| getKeyStrategies | Map<?, ?> |  |
| containStrategy | boolean |  |
| updateState | Map<String, Object> |  |
| data | Map<String, Object> |  |
| keyStrategies | Map<String, KeyStrategy> |  |
| updateState | Map<String, Object> |  |
| registerKeyAndStrategy | OverAllState |  |




