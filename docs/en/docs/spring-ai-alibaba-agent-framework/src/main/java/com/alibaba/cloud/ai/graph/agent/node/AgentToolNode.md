# Basic Information

|      |      |
|------|------|
| Name | AgentToolNode |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/node/AgentToolNode.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.node |
| Dependencies | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.state.RemoveByHash', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.InterceptorChain', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.resolution.ToolCallbackResolver', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Set', 'java.util.stream.Collectors'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AgentToolNode | class |  |



## Class AgentToolNode

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AgentToolNode |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| toolCallbackResolver | ToolCallbackResolver |  |
| toolCallbacks = new ArrayList<>() | List<ToolCallback> |  |
| toolInterceptors = new ArrayList<>() | List<ToolInterceptor> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| resolve | ToolCallback |  |
| builder | Builder |  |
| setToolCallbacks | void |  |
| apply | Map<String, Object> |  |
| getToolCallbacks | List<ToolCallback> |  |
| setToolInterceptors | void |  |
| setToolCallbackResolver | void |  |
| executeToolCallWithInterceptors | ToolCallResponse |  |




