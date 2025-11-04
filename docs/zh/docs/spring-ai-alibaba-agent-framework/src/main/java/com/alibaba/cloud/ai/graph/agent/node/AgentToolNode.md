# 基础信息

|      |      |
|------|------|
| 名称 | AgentToolNode |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/node/AgentToolNode.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.node |
| 依赖项 | ['com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.state.RemoveByHash', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallRequest', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallResponse', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolCallHandler', 'com.alibaba.cloud.ai.graph.agent.interceptor.InterceptorChain', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.model.ToolContext', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.resolution.ToolCallbackResolver', 'java.util.ArrayList', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Set', 'java.util.stream.Collectors'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| AgentToolNode | class |  |



## 类 AgentToolNode

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | AgentToolNode |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| toolCallbackResolver | ToolCallbackResolver |  |
| toolCallbacks = new ArrayList<>() | List<ToolCallback> |  |
| toolInterceptors = new ArrayList<>() | List<ToolInterceptor> |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| resolve | ToolCallback |  |
| builder | Builder |  |
| setToolCallbacks | void |  |
| apply | Map<String, Object> |  |
| getToolCallbacks | List<ToolCallback> |  |
| setToolInterceptors | void |  |
| setToolCallbackResolver | void |  |
| executeToolCallWithInterceptors | ToolCallResponse |  |




