# 基础信息

|      |      |
|------|------|
| 名称 | MessageSerializer |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/MessageSerializer.java |
| 包名 | com.alibaba.cloud.ai.graph.serializer.std |
| 依赖项 | ['com.alibaba.cloud.ai.graph.serializer.Serializer', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.MessageType', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| MessageSerializer | class |  |



## 类 MessageSerializer

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | MessageSerializer |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| tool = new ToolResponseMessageSerializer() | ToolResponseMessageSerializer |  |
| user = new UserMessageSerializer() | UserMessageSerializer |  |
| system = new SystemMessageSerializer() | SystemMessageSerializer |  |
| assistant = new AssistantMessageSerializer() | AssistantMessageSerializer |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| write | void |  |
| read | Message |  |




