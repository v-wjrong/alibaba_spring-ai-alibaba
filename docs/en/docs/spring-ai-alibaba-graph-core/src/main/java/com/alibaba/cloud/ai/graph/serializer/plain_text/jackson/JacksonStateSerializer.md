# Basic Information

|      |      |
|------|------|
| Name | JacksonStateSerializer |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/plain_text/jackson/JacksonStateSerializer.java |
| Package Name | com.alibaba.cloud.ai.graph.serializer.plain_text.jackson |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.plain_text.PlainTextStateSerializer', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'com.fasterxml.jackson.annotation.JsonAutoDetect', 'com.fasterxml.jackson.annotation.PropertyAccessor', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.module.SimpleModule', 'com.fasterxml.jackson.datatype.jdk8.Jdk8Module'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| JacksonStateSerializer | class |  |



## Class JacksonStateSerializer

|      |      |
|------|------|
| Access Modifier | public abstract |
| Type | class |
| Name | JacksonStateSerializer |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| typeMapper = new TypeMapper() | TypeMapper |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| contentType | String |  |
| typeMapper | TypeMapper |  |
| objectMapper | ObjectMapper |  |
| writeData | void |  |
| readData | Map<String, Object> |  |




