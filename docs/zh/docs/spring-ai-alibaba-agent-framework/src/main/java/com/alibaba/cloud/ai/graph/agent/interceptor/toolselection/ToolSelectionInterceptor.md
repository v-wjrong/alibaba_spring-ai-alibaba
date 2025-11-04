# 基础信息

|      |      |
|------|------|
| 名称 | ToolSelectionInterceptor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolselection/ToolSelectionInterceptor.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.interceptor.toolselection |
| 依赖项 | ['com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.SystemMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.HashSet', 'java.util.List', 'java.util.Set', 'java.util.stream.Collectors', 'com.fasterxml.jackson.annotation.JsonProperty', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ToolSelectionInterceptor | class |  |



## 类 ToolSelectionInterceptor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ToolSelectionInterceptor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| alwaysInclude | Set<String> |  |
| maxTools | Integer |  |
| systemPrompt | String |  |
| objectMapper | ObjectMapper |  |
| selectionModel | ChatModel |  |
| DEFAULT_SYSTEM_PROMPT =			"Your goal is to select the most relevant tools for answering the user's query." | String |  |
| log = LoggerFactory.getLogger(ToolSelectionInterceptor.class) | Logger |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| interceptModel | ModelResponse |  |
| findLastUserMessage | String |  |
| selectTools | Set<String> |  |
| parseToolSelection | Set<String> |  |
| getName | String |  |




