# 基础信息

|      |      |
|------|------|
| 名称 | ContextEditingInterceptor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/contextediting/ContextEditingInterceptor.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.interceptor.contextediting |
| 依赖项 | ['com.alibaba.cloud.ai.graph.agent.hook.TokenCounter', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.HashSet', 'java.util.List', 'java.util.Set', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ContextEditingInterceptor | class |  |



## 类 ContextEditingInterceptor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ContextEditingInterceptor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| interceptModel | ModelResponse |  |
| findClearableCandidates | List<ClearableToolMessage> |  |
| getName | String |  |




