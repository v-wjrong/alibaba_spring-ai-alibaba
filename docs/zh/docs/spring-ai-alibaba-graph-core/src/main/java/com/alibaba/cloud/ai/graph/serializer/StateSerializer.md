# 基础信息

|      |      |
|------|------|
| 名称 | StateSerializer |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/StateSerializer.java |
| 包名 | com.alibaba.cloud.ai.graph.serializer |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.state.AgentStateFactory', 'java.io.ByteArrayInputStream', 'java.io.ByteArrayOutputStream', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectInputStream', 'java.io.ObjectOutput', 'java.io.ObjectOutputStream', 'java.util.Map', 'java.util.Objects'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| StateSerializer | class |  |



## 类 StateSerializer

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | StateSerializer |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| stateFactory | AgentStateFactory<OverAllState> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| cloneObject | OverAllState |  |
| stateFactory | AgentStateFactory<OverAllState> |  |
| write | void |  |
| readData | Map<String, Object> |  |
| writeData | void |  |
| read | OverAllState |  |
| stateOf | OverAllState |  |
| dataToBytes | byte[] |  |
| dataFromBytes | Map<String, Object> |  |




