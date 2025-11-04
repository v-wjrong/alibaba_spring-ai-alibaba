# 基础信息

|      |      |
|------|------|
| 名称 | GraphEdgeObservationHandler |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/edge/GraphEdgeObservationHandler.java |
| 包名 | com.alibaba.cloud.ai.graph.observation.edge |
| 依赖项 | ['com.alibaba.cloud.ai.graph.observation.GraphMetricsGenerator', 'com.alibaba.cloud.ai.graph.observation.graph.GraphObservationHandler', 'io.micrometer.core.instrument.MeterRegistry', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationHandler', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphEdgeObservationHandler | class |  |



## 类 GraphEdgeObservationHandler

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphEdgeObservationHandler |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| logger = LoggerFactory.getLogger(GraphObservationHandler.class) | Logger |  |
| meterRegistry | MeterRegistry |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| onStop | void |  |
| onError | void |  |
| supportsContext | boolean |  |




