# 基础信息

|      |      |
|------|------|
| 名称 | GraphFlux |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/streaming/GraphFlux.java |
| 包名 | com.alibaba.cloud.ai.graph.streaming |
| 依赖项 | ['reactor.core.publisher.Flux', 'java.util.function.Function'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphFlux | class |  |



## 类 GraphFlux

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphFlux |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mapResult | Function<T,?> |  |
| nodeId | String |  |
| flux | Flux<T> |  |
| chunkResult | Function<Object,String> |  |
| key | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




