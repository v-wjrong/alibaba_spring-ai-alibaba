# 基础信息

|      |      |
|------|------|
| 名称 | Agent |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/Agent.java |
| 包名 | com.alibaba.cloud.ai.graph.agent |
| 依赖项 | ['java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.exception.GraphRunnerException', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.state.StateSnapshot', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'reactor.core.publisher.Flux', 'org.springframework.scheduling.Trigger', 'com.alibaba.cloud.ai.graph.utils.Messageutils.convertToMessages'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Agent | class |  |



## 类 Agent

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | Agent |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| name | String |  |
| compiledGraph | CompiledGraph |  |
| compileConfig | CompileConfig |  |
| description | String |  |
| graph | StateGraph |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| name | String |  |
| doInvoke | Optional<OverAllState> |  |
| schedule | ScheduledAgentTask |  |
| invoke | Optional<OverAllState> |  |
| description | String |  |
| stream | Flux<NodeOutput> |  |
| getAndCompileGraph | CompiledGraph |  |
| invoke | Optional<OverAllState> |  |
| stream | Flux<NodeOutput> |  |
| buildMessageInput | Map<String, Object> |  |
| initGraph | StateGraph |  |
| doStream | Flux<NodeOutput> |  |
| doInvokeAndGetOutput | Optional<NodeOutput> |  |
| getGraph | StateGraph |  |
| invoke | Optional<OverAllState> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| getCurrentState | StateSnapshot |  |
| doStream | Flux<NodeOutput> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| invoke | Optional<OverAllState> |  |
| buildNonStreamConfig | RunnableConfig |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| invoke | Optional<OverAllState> |  |
| stream | Flux<NodeOutput> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| invoke | Optional<OverAllState> |  |
| stream | Flux<NodeOutput> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |
| stream | Flux<NodeOutput> |  |
| schedule | ScheduledAgentTask |  |
| stream | Flux<NodeOutput> |  |
| invokeAndGetOutput | Optional<NodeOutput> |  |




