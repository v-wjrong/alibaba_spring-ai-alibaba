# 基础信息

|      |      |
|------|------|
| 名称 | AgentLlmNode |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/node/AgentLlmNode.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.node |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.serializer.AgentInstructionMessage', 'com.alibaba.cloud.ai.graph.utils.TypeRef', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.InterceptorChain', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.client.advisor.api.Advisor', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.ai.chat.prompt.PromptTemplate', 'org.springframework.ai.model.tool.ToolCallingChatOptions', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.util.StringUtils', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'reactor.core.publisher.Flux'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AgentLlmNode | class |  |



## 类 AgentLlmNode

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AgentLlmNode |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| advisors = new ArrayList<>() | List<Advisor> |  |
| outputKey | String |  |
| outputSchema | String |  |
| modelInterceptors = new ArrayList<>() | List<ModelInterceptor> |  |
| toolCallbacks = new ArrayList<>() | List<ToolCallback> |  |
| toolCallingChatOptions | ToolCallingChatOptions |  |
| chatClient | ChatClient |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| builder | Builder |  |
| setToolCallbacks | void |  |
| augmentUserMessage | void |  |
| apply | Map<String, Object> |  |
| renderPromptTemplate | String |  |
| setAdvisors | void |  |
| setModelInterceptors | void |  |
| renderTemplatedUserMessage | void |  |
| filterToolCallbacks | List<ToolCallback> |  |
| buildChatClientRequestSpec | ChatClient.ChatClientRequestSpec |  |




