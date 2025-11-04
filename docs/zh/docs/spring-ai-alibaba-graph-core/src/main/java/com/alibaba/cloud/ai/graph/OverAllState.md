# 基础信息

|      |      |
|------|------|
| 名称 | OverAllState |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/OverAllState.java |
| 包名 | com.alibaba.cloud.ai.graph |
| 依赖项 | ['com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'com.alibaba.cloud.ai.graph.store.Store', 'org.springframework.ai.util.json.JsonParser', 'org.springframework.util.CollectionUtils', 'java.io.Serializable', 'java.util', 'java.util.function.BinaryOperator', 'java.util.function.Function', 'java.util.stream.Collector', 'java.util.stream.Stream', 'com.alibaba.cloud.ai.graph.utils.CollectionsUtils.entryOf', 'java.util.Collections.unmodifiableMap', 'java.util.Optional.ofNullable'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| OverAllState | class |  |



## 类 OverAllState

|      |      |
|------|------|
| 访问范围 | public final |
| 类型 | class |
| 名称 | OverAllState |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| store | Store |  |
| keyStrategies | Map<String, KeyStrategy> |  |
| DEFAULT_INPUT_KEY = "input" | String |  |
| data | Map<String, Object> |  |
| MARK_FOR_REMOVAL = new Object() | Object |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




