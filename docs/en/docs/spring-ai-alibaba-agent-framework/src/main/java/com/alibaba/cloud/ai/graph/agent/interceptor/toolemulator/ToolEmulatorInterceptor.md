# Basic Information

|      |      |
|------|------|
| Name | ToolEmulatorInterceptor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolemulator/ToolEmulatorInterceptor.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.interceptor.toolemulator |
| Dependencies | ['com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.Collection', 'java.util.HashSet', 'java.util.Set', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ToolEmulatorInterceptor | class |  |



## Class ToolEmulatorInterceptor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ToolEmulatorInterceptor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| promptTemplate | String |  |
| emulateAll | boolean |  |
| log = LoggerFactory.getLogger(ToolEmulatorInterceptor.class) | Logger |  |
| emulatorModel | ChatModel |  |
| toolsToEmulate | Set<String> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| builder | Builder |  |
| getName | String |  |
| interceptToolCall | ToolCallResponse |  |




