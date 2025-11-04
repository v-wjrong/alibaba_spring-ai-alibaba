# Basic Information

|      |      |
|------|------|
| Name | Channel |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/state/Channel.java |
| Package Name | com.alibaba.cloud.ai.graph.state |
| Dependencies | ['java.util.Optional', 'java.util.function.Supplier', 'java.util.Optional.ofNullable'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| BaseChannel | class |  |
| Channel | interface |  |



## Class BaseChannel

|      |      |
|------|------|
| Access Modifier |  |
| Type | class |
| Name | BaseChannel |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| reducer | Reducer<T> |  |
| defaultProvider | Supplier<T> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getDefault | Optional<Supplier<T>> |  |
| getReducer | Optional<Reducer<T>> |  |



## Class Channel

|      |      |
|------|------|
| Access Modifier | public |
| Type | interface |
| Name | Channel |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| update | Object |  |
| getDefault | Optional<Supplier<T>> |  |
| of | Channel<T> |  |
| of | Channel<T> |  |
| of | Channel<T> |  |
| getReducer | Optional<Reducer<T>> |  |




