# Basic Information

|      |      |
|------|------|
| Name | AppenderChannel |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/state/AppenderChannel.java |
| Package Name | com.alibaba.cloud.ai.graph.state |
| Dependencies | ['org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.List', 'java.util.Optional', 'java.util.function.Supplier', 'java.util.Collections.unmodifiableList', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AppenderChannel | class |  |



## Class AppenderChannel

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AppenderChannel |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| log = LoggerFactory.getLogger(AppenderChannel.class) | Logger |  |
| defaultProvider | Supplier<List<T>> |  |
| reducer | Reducer<List<T>> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| evaluateRemoval | RemoveData<T> |  |
| removeFromList | void |  |
| getReducer | Optional<Reducer<List<T>>> |  |
| remove | List<T> |  |
| of | AppenderChannel<T> |  |
| getDefault | Optional<Supplier<List<T>>> |  |
| update | Object |  |




