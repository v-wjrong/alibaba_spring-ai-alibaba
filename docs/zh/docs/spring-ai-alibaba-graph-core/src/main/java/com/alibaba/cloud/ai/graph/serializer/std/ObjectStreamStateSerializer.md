# 基础信息

|      |      |
|------|------|
| 名称 | ObjectStreamStateSerializer |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/ObjectStreamStateSerializer.java |
| 包名 | com.alibaba.cloud.ai.graph.serializer.std |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.serializer.Serializer', 'com.alibaba.cloud.ai.graph.serializer.StateSerializer', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput', 'java.util.ArrayList', 'java.util.Collection', 'java.util.HashMap', 'java.util.List', 'java.util.Map'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ObjectStreamStateSerializer | class |  |



## 类 ObjectStreamStateSerializer

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ObjectStreamStateSerializer |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mapSerializer = new MapSerializer() | MapSerializer |  |
| mapper = new SerializerMapper() | SerializerMapper |  |
| log = org.slf4j.LoggerFactory.getLogger(ObjectStreamStateSerializer.class) | org.slf4j.Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| mapper | SerializerMapper |  |
| writeData | void |  |
| readData | Map<String, Object> |  |




