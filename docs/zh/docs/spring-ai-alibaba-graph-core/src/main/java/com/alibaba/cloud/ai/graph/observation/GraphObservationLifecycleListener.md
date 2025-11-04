# 基础信息

|      |      |
|------|------|
| 名称 | GraphObservationLifecycleListener |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/GraphObservationLifecycleListener.java |
| 包名 | com.alibaba.cloud.ai.graph.observation |
| 依赖项 | ['com.alibaba.cloud.ai.graph.GraphLifecycleListener', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.observation.graph.DefaultGraphObservationConvention', 'com.alibaba.cloud.ai.graph.observation.graph.GraphObservationContext', 'com.alibaba.cloud.ai.graph.observation.node.DefaultGraphNodeObservationConvention', 'com.alibaba.cloud.ai.graph.observation.node.GraphNodeObservationContext', 'com.alibaba.cloud.ai.graph.observation.node.GraphNodeObservationDocumentation', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationRegistry', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphObservationLifecycleListener | class |  |



## 类 GraphObservationLifecycleListener

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphObservationLifecycleListener |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nodeObservations = new ConcurrentHashMap<>() | Map<String, Observation> |  |
| DEFAULT_GRAPH_OBSERVATION_CONVENTION = new DefaultGraphObservationConvention() | DefaultGraphObservationConvention |  |
| graphScope | Observation.Scope |  |
| log = LoggerFactory.getLogger(GraphObservationLifecycleListener.class) | Logger |  |
| DEFAULT_GRAPH_NODE_OBSERVATION_CONVENTION = new DefaultGraphNodeObservationConvention() | DefaultGraphNodeObservationConvention |  |
| graphObservation | Observation |  |
| observationRegistry | ObservationRegistry |  |
| nodeScopes = new ConcurrentHashMap<>() | Map<String, Observation.Scope> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| safeCloseScope | void |  |
| onStart | void |  |
| onError | void |  |
| before | void |  |
| onComplete | void |  |
| after | void |  |
| safeStopObservation | void |  |




