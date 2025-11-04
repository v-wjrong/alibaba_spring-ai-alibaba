# Basic Information

|      |      |
|------|------|
| Name | ModelFallbackInterceptor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/modelfallback/ModelFallbackInterceptor.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.interceptor.modelfallback |
| Dependencies | ['com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.ArrayList', 'java.util.List', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ModelFallbackInterceptor | class |  |



## Class ModelFallbackInterceptor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ModelFallbackInterceptor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| fallbackModels | List<ChatModel> |  |
| log = LoggerFactory.getLogger(ModelFallbackInterceptor.class) | Logger |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getName | String |  |
| builder | Builder |  |
| interceptModel | ModelResponse |  |




