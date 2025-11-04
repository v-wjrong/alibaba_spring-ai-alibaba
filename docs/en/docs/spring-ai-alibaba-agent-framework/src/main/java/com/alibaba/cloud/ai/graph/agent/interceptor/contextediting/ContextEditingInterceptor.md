# Basic Information

|      |      |
|------|------|
| Name | ContextEditingInterceptor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/contextediting/ContextEditingInterceptor.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.interceptor.contextediting |
| Dependencies | ['com.alibaba.cloud.ai.graph.agent.hook.TokenCounter', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.HashSet', 'java.util.List', 'java.util.Set', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ContextEditingInterceptor | class |  |



## Class ContextEditingInterceptor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ContextEditingInterceptor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| placeholder | String |  |
| keep | int |  |
| DEFAULT_PLACEHOLDER = "[cleared]" | String |  |
| tokenCounter | TokenCounter |  |
| clearToolInputs | boolean |  |
| trigger | int |  |
| excludeTools | Set<String> |  |
| log = LoggerFactory.getLogger(ContextEditingInterceptor.class) | Logger |  |
| clearAtLeast | int |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| builder | Builder |  |
| interceptModel | ModelResponse |  |
| findClearableCandidates | List<ClearableToolMessage> |  |
| getName | String |  |




