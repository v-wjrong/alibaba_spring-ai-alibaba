# Basic Information

|      |      |
|------|------|
| Name | ReactAgent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/ReactAgent.java |
| Package Name | com.alibaba.cloud.ai.graph.agent |
| Dependencies | ['com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.KeyStrategyFactory', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.SubGraphNode', 'com.alibaba.cloud.ai.graph.action.EdgeAction', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.agent.factory.AgentBuilderFactory', 'com.alibaba.cloud.ai.graph.agent.factory.DefaultAgentBuilderFactory', 'com.alibaba.cloud.ai.graph.agent.hook.AgentHook', 'com.alibaba.cloud.ai.graph.agent.hook.Hook', 'com.alibaba.cloud.ai.graph.agent.hook.HookPosition', 'com.alibaba.cloud.ai.graph.agent.hook.JumpTo', 'com.alibaba.cloud.ai.graph.agent.hook.ModelHook', 'com.alibaba.cloud.ai.graph.agent.hook.ToolInjection', 'com.alibaba.cloud.ai.graph.agent.hook.hip.HumanInTheLoopHook', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'com.alibaba.cloud.ai.graph.serializer.AgentInstructionMessage', 'com.alibaba.cloud.ai.graph.exception.GraphRunnerException', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.internal.node.Node', 'com.alibaba.cloud.ai.graph.agent.node.AgentLlmNode', 'com.alibaba.cloud.ai.graph.agent.node.AgentToolNode', 'com.alibaba.cloud.ai.graph.state.strategy.AppendStrategy', 'org.springframework.ai.chat.messages.AssistantMessage', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.ToolResponseMessage', 'org.springframework.ai.chat.messages.UserMessage', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.util.StringUtils', 'java.util.ArrayList', 'java.util.Arrays', 'java.util.HashMap', 'java.util.HashSet', 'java.util.List', 'java.util.Map', 'java.util.Objects', 'java.util.Optional', 'java.util.Set', 'java.util.concurrent.atomic.AtomicReference', 'java.util.function.Function', 'java.util.stream.Collectors', 'org.jetbrains.annotations.NotNull', 'reactor.core.publisher.Flux', 'com.alibaba.cloud.ai.graph.StateGraph.START', 'com.alibaba.cloud.ai.graph.action.AsyncEdgeAction.edge_async', 'com.alibaba.cloud.ai.graph.action.AsyncNodeActionWithConfig.node_async', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| ReactAgent | class |  |



## Class ReactAgent

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | ReactAgent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| DEFAULT_MAX_ITERATIONS = 10 | int |  |
| iterations = 0 | int |  |
| maxIterations | int |  |
| hooks | List<Hook> |  |
| compiledGraph | CompiledGraph |  |
| modelInterceptors | List<ModelInterceptor> |  |
| shouldContinueFunc | Function<OverAllState, Boolean> |  |
| toolNode | AgentToolNode |  |
| instruction | String |  |
| llmNode | AgentLlmNode |  |
| toolInterceptors | List<ToolInterceptor> |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getOutputKeyStrategy | KeyStrategy |  |
| builder | Builder |  |
| determineLoopExitNode | String |  |
| setupToolRouting | void |  |
| builder | com.alibaba.cloud.ai.graph.agent.Builder |  |
| filterHooksByPosition | List<Hook> |  |
| doMessageInvoke | AssistantMessage |  |
| chainHook | void |  |
| call | AssistantMessage |  |
| makeToolsToModelEdge | EdgeAction |  |
| call | AssistantMessage |  |
| resolveJump | String |  |
| setupToolsForHooks | void |  |
| getStateGraph | StateGraph |  |
| buildMessagesKeyStrategyFactory | KeyStrategyFactory |  |
| determineLoopEntryNode | String |  |
| call | AssistantMessage |  |
| determineEntryNode | String |  |
| call | AssistantMessage |  |
| makeModelToTools | EdgeAction |  |
| setupHookEdges | void |  |
| instruction | String |  |
| determineExitNode | String |  |
| getCompiledGraph | CompiledGraph |  |
| addHookEdge | void |  |
| call | AssistantMessage |  |
| setInstruction | void |  |
| asNode | Node |  |
| findToolForHook | ToolCallback |  |
| fetchLastToolResponseMessage | ToolResponseMessage |  |
| chainHookReverse | void |  |
| initGraph | StateGraph |  |
| call | AssistantMessage |  |
| setOutputKeyStrategy | void |  |




