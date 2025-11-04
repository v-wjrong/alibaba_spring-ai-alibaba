# Basic Information

|      |      |
|------|------|
| Name | GraphFlux |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/streaming/GraphFlux.java |
| Package Name | com.alibaba.cloud.ai.graph.streaming |
| Dependencies | ['reactor.core.publisher.Flux', 'java.util.function.Function'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphFlux | class |  |



## Class GraphFlux

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphFlux |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| mapResult | Function<T,?> |  |
| nodeId | String |  |
| flux | Flux<T> |  |
| chunkResult | Function<Object,String> |  |
| key | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getKey | String |  |
| hasChunkResult | boolean |  |
| getNodeId | String |  |
| getFlux | Flux<T> |  |
| getMapResult | Function |  |
| of | GraphFlux<T> |  |
| of | GraphFlux<T> |  |
| getChunkResult | Function<Object,String> |  |
| hasMapResult | boolean |  |
| toString | String |  |




