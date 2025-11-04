# Basic Information

|      |      |
|------|------|
| Name | GraphObservationLifecycleListener |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/GraphObservationLifecycleListener.java |
| Package Name | com.alibaba.cloud.ai.graph.observation |
| Dependencies | ['com.alibaba.cloud.ai.graph.GraphLifecycleListener', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.observation.graph.DefaultGraphObservationConvention', 'com.alibaba.cloud.ai.graph.observation.graph.GraphObservationContext', 'com.alibaba.cloud.ai.graph.observation.node.DefaultGraphNodeObservationConvention', 'com.alibaba.cloud.ai.graph.observation.node.GraphNodeObservationContext', 'com.alibaba.cloud.ai.graph.observation.node.GraphNodeObservationDocumentation', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationRegistry', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.Map', 'java.util.concurrent.ConcurrentHashMap'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphObservationLifecycleListener | class |  |



## Class GraphObservationLifecycleListener

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphObservationLifecycleListener |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nodeObservations = new ConcurrentHashMap<>() | Map<String, Observation> |  |
| DEFAULT_GRAPH_OBSERVATION_CONVENTION = new DefaultGraphObservationConvention() | DefaultGraphObservationConvention |  |
| graphScope | Observation.Scope |  |
| log = LoggerFactory.getLogger(GraphObservationLifecycleListener.class) | Logger |  |
| DEFAULT_GRAPH_NODE_OBSERVATION_CONVENTION = new DefaultGraphNodeObservationConvention() | DefaultGraphNodeObservationConvention |  |
| graphObservation | Observation |  |
| observationRegistry | ObservationRegistry |  |
| nodeScopes = new ConcurrentHashMap<>() | Map<String, Observation.Scope> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| safeCloseScope | void |  |
| onStart | void |  |
| onError | void |  |
| before | void |  |
| onComplete | void |  |
| after | void |  |
| safeStopObservation | void |  |




