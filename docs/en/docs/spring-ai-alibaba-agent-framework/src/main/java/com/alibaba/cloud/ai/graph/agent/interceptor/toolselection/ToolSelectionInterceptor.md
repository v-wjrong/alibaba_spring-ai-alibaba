# Basic Information

|      |      |
|------|------|
| Name | ToolSelectionInterceptor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolselection/ToolSelectionInterceptor.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.interceptor.toolselection |
| Dependencies | ['com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.HashSet', 'java.util.List', 'java.util.Set', 'java.util.stream.Collectors', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ToolSelectionInterceptor | class |  |



## Class ToolSelectionInterceptor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ToolSelectionInterceptor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| alwaysInclude | Set<String> |  |
| maxTools | Integer |  |
| systemPrompt | String |  |
| objectMapper | ObjectMapper |  |
| selectionModel | ChatModel |  |
| DEFAULT_SYSTEM_PROMPT =			"Your goal is to select the most relevant tools for answering the user's query." | String |  |
| log = LoggerFactory.getLogger(ToolSelectionInterceptor.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| builder | Builder |  |
| interceptModel | ModelResponse |  |
| findLastUserMessage | String |  |
| selectTools | Set<String> |  |
| parseToolSelection | Set<String> |  |
| getName | String |  |




