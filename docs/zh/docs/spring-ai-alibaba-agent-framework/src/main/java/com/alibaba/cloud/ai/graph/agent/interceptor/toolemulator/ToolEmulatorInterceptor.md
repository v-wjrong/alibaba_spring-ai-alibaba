# 基础信息

|      |      |
|------|------|
| 名称 | ToolEmulatorInterceptor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/interceptor/toolemulator/ToolEmulatorInterceptor.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.interceptor.toolemulator |
| 依赖项 | ['com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.ai.chat.prompt.Prompt', 'java.util.Collection', 'java.util.HashSet', 'java.util.Set', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| ToolEmulatorInterceptor | class |  |



## 类 ToolEmulatorInterceptor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | ToolEmulatorInterceptor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| promptTemplate | String |  |
| emulateAll | boolean |  |
| log = LoggerFactory.getLogger(ToolEmulatorInterceptor.class) | Logger |  |
| emulatorModel | ChatModel |  |
| toolsToEmulate | Set<String> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| getName | String |  |
| interceptToolCall | ToolCallResponse |  |




