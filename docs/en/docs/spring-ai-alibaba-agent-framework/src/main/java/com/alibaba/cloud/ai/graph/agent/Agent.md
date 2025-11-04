# Basic Information

|      |      |
|------|------|
| Name | Agent |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/Agent.java |
| Package Name | com.alibaba.cloud.ai.graph.agent |
| Dependencies | ['java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.Optional', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.CompiledGraph', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.StateGraph', 'com.alibaba.cloud.ai.graph.exception.GraphRunnerException', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.scheduling.ScheduleConfig', 'com.alibaba.cloud.ai.graph.scheduling.ScheduledAgentTask', 'com.alibaba.cloud.ai.graph.state.StateSnapshot', 'org.springframework.ai.chat.messages.Message', 'org.springframework.ai.chat.messages.UserMessage', 'reactor.core.publisher.Flux', 'org.springframework.scheduling.Trigger', 'com.alibaba.cloud.ai.graph.utils.Messageutils.convertToMessages'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Agent | class |  |



## Class Agent

|      |      |
|------|------|
| Access Modifier | public abstract |
| Type | class |
| Name | Agent |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| name | String |  |
| compiledGraph | CompiledGraph |  |
| compileConfig | CompileConfig |  |
| description | String |  |
| graph | StateGraph |  |

### Method List

| Name  | Type  | Description |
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




