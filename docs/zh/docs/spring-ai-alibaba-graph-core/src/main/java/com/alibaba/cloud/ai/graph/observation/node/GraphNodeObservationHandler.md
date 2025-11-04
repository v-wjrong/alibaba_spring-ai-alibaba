# 基础信息

|      |      |
|------|------|
| 名称 | GraphNodeObservationHandler |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/node/GraphNodeObservationHandler.java |
| 包名 | com.alibaba.cloud.ai.graph.observation.node |
| 依赖项 | ['com.alibaba.cloud.ai.graph.observation.GraphMetricsGenerator', 'io.micrometer.core.instrument.MeterRegistry', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationHandler', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphNodeObservationHandler | class |  |



## 类 GraphNodeObservationHandler

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphNodeObservationHandler |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| logger = LoggerFactory.getLogger(GraphNodeObservationHandler.class) | Logger |  |
| meterRegistry | MeterRegistry |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| onError | void |  |
| onStop | void |  |
| supportsContext | boolean |  |




