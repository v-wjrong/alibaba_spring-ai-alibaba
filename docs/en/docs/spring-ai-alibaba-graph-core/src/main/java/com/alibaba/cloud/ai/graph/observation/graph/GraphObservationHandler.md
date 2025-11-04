# Basic Information

|      |      |
|------|------|
| Name | GraphObservationHandler |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/observation/graph/GraphObservationHandler.java |
| Package Name | com.alibaba.cloud.ai.graph.observation.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.observation.GraphMetricsGenerator', 'io.micrometer.core.instrument.MeterRegistry', 'io.micrometer.observation.Observation', 'io.micrometer.observation.ObservationHandler', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphObservationHandler | class |  |



## Class GraphObservationHandler

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphObservationHandler |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| meterRegistry | MeterRegistry |  |
| logger = LoggerFactory.getLogger(GraphObservationHandler.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| onStop | void |  |
| onError | void |  |
| supportsContext | boolean |  |




