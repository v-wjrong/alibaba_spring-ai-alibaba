# 基础信息

|      |      |
|------|------|
| 名称 | JacksonStateSerializer |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/plain_text/jackson/JacksonStateSerializer.java |
| 包名 | com.alibaba.cloud.ai.graph.serializer.plain_text.jackson |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.plain_text.PlainTextStateSerializer', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'com.fasterxml.jackson.annotation.JsonAutoDetect', 'com.fasterxml.jackson.annotation.PropertyAccessor', 'com.fasterxml.jackson.core.type.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'com.fasterxml.jackson.databind.module.SimpleModule', 'com.fasterxml.jackson.datatype.jdk8.Jdk8Module'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| JacksonStateSerializer | class |  |



## 类 JacksonStateSerializer

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | JacksonStateSerializer |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| objectMapper | ObjectMapper |  |
| typeMapper = new TypeMapper() | TypeMapper |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| contentType | String |  |
| typeMapper | TypeMapper |  |
| objectMapper | ObjectMapper |  |
| writeData | void |  |
| readData | Map<String, Object> |  |




