# Basic Information

|      |      |
|------|------|
| Name | ObjectStreamStateSerializer |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/ObjectStreamStateSerializer.java |
| Package Name | com.alibaba.cloud.ai.graph.serializer.std |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.StateSerializer', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.ArrayList', 'java.util.Collection', 'java.util.HashMap', 'java.util.List', 'java.util.Map'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ObjectStreamStateSerializer | class |  |



## Class ObjectStreamStateSerializer

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ObjectStreamStateSerializer |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| mapSerializer = new MapSerializer() | MapSerializer |  |
| mapper = new SerializerMapper() | SerializerMapper |  |
| log = org.slf4j.LoggerFactory.getLogger(ObjectStreamStateSerializer.class) | org.slf4j.Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| mapper | SerializerMapper |  |
| writeData | void |  |
| readData | Map<String, Object> |  |




