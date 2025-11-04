# Basic Information

|      |      |
|------|------|
| Name | AgentLlmNode |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/node/AgentLlmNode.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.node |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.serializer.AgentInstructionMessage', 'com.alibaba.cloud.ai.graph.utils.TypeRef', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.InterceptorChain', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.client.advisor.api.Advisor', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.chat.model.ChatResponse', 'org.springframework.ai.chat.prompt.PromptTemplate', 'org.springframework.ai.model.tool.ToolCallingChatOptions', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.util.StringUtils', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'reactor.core.publisher.Flux'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AgentLlmNode | class |  |



## Class AgentLlmNode

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AgentLlmNode |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| advisors = new ArrayList<>() | List<Advisor> |  |
| outputKey | String |  |
| outputSchema | String |  |
| modelInterceptors = new ArrayList<>() | List<ModelInterceptor> |  |
| toolCallbacks = new ArrayList<>() | List<ToolCallback> |  |
| toolCallingChatOptions | ToolCallingChatOptions |  |
| chatClient | ChatClient |  |

### Method List

| Name  | Type  | Description |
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




