# Basic Information

|      |      |
|------|------|
| Name | MessageSerializer |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-graph-core/src/main/java/com/alibaba/cloud/ai/graph/serializer/std/MessageSerializer.java |
| Package Name | com.alibaba.cloud.ai.graph.serializer.std |
| Dependencies | ['com.alibaba.cloud.ai.graph.serializer.Serializer', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.MessageType', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'java.io.IOException', 'java.io.ObjectInput', 'java.io.ObjectOutput'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| MessageSerializer | class |  |



## Class MessageSerializer

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | MessageSerializer |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| tool = new ToolResponseMessageSerializer() | ToolResponseMessageSerializer |  |
| user = new UserMessageSerializer() | UserMessageSerializer |  |
| system = new SystemMessageSerializer() | SystemMessageSerializer |  |
| assistant = new AssistantMessageSerializer() | AssistantMessageSerializer |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| write | void |  |
| read | Message |  |




