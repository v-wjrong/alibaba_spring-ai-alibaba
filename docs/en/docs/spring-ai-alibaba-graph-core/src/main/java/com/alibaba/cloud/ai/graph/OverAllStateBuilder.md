# Basic Information

|      |      |
|------|------|
| Name | OverAllStateBuilder |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/OverAllStateBuilder.java |
| Package Name | com.alibaba.cloud.ai.graph |
| Dependencies | ['com.alibaba.cloud.ai.graph.state.strategy.ReplaceStrategy', 'com.alibaba.cloud.ai.graph.store.Store', 'com.alibaba.cloud.ai.graph.utils.SerializationUtils', 'org.springframework.util.CollectionUtils', 'java.util.HashMap', 'java.util.Map'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| OverAllStateBuilder | class |  |



## Class OverAllStateBuilder

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | OverAllStateBuilder |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| data = new HashMap<>() | Map<String, Object> |  |
| keyStrategies = new HashMap<>() | Map<String, KeyStrategy> |  |
| resume = false | Boolean |  |
| store | Store |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| withKeyStrategies | OverAllStateBuilder |  |
| builder | OverAllStateBuilder |  |
| withKeyStrategy | OverAllStateBuilder |  |
| withData | OverAllStateBuilder |  |
| putData | OverAllStateBuilder |  |
| setResume | OverAllStateBuilder |  |
| withStore | OverAllStateBuilder |  |
| build | OverAllState |  |




