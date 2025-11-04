# 基础信息

|      |      |
|------|------|
| 名称 | Checkpoint |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/checkpoint/Checkpoint.java |
| 包名 | com.alibaba.cloud.ai.graph.checkpoint |
| 依赖项 | ['com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.fasterxml.jackson.annotation.JsonCreator', 'com.fasterxml.jackson.annotation.JsonProperty', 'java.util.Map', 'java.util.UUID', 'java.lang.String.format', 'java.util.Objects.requireNonNull'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Checkpoint | class |  |



## 类 Checkpoint

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | Checkpoint |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nextNodeId = null | String |  |
| state = null | Map<String, Object> |  |
| nodeId = null | String |  |
| id | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| toString | String |  |
| copyOf | Checkpoint |  |
| getState | Map<String, Object> |  |
| getId | String |  |
| getNextNodeId | String |  |
| getNodeId | String |  |
| builder | Builder |  |
| updateState | Checkpoint |  |




