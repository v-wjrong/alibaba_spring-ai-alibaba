# Basic Information

|      |      |
|------|------|
| Name | GraphNodeObservationHandler |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/node/GraphNodeObservationHandler.java |
| Package Name | com.alibaba.cloud.ai.graph.observation.node |
| Dependencies | ['com.alibaba.cloud.ai.graph.observation.GraphMetricsGenerator', 'io.micrometer.core.instrument.MeterRegistry', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationHandler', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphNodeObservationHandler | class |  |



## Class GraphNodeObservationHandler

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphNodeObservationHandler |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| logger = LoggerFactory.getLogger(GraphNodeObservationHandler.class) | Logger |  |
| meterRegistry | MeterRegistry |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| onError | void |  |
| onStop | void |  |
| supportsContext | boolean |  |




