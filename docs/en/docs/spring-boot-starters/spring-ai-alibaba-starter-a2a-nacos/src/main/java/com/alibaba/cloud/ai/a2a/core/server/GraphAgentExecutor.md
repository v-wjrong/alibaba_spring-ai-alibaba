# Basic Information

|      |      |
|------|------|
| Name | GraphAgentExecutor |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/server/GraphAgentExecutor.java |
| Package Name | com.alibaba.cloud.ai.a2a.core.server |
| Dependencies | ['com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.exception.GraphRunnerException', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.util.StringUtils', 'java.util.Collections', 'java.util.List', 'java.util.Map', 'java.util.Set', 'java.util.UUID', 'java.util.concurrent.TimeUnit', 'java.util.concurrent.atomic.AtomicInteger', 'java.util.function.Consumer', 'com.alibaba.fastjson.JSON', 'com.alibaba.fastjson.JSONObject', 'io.a2a.A2A', 'io.a2a.server.agentexecution.AgentExecutor', 'io.a2a.server.agentexecution.RequestContext', 'io.a2a.server.events.EventQueue', 'io.a2a.server.tasks.TaskUpdater', 'io.a2a.spec.JSONRPCError', 'io.a2a.spec.Message', 'io.a2a.spec.MessageSendParams', 'io.a2a.spec.Part', 'io.a2a.spec.Task', 'io.a2a.spec.TaskState', 'io.a2a.spec.TaskStatus', 'io.a2a.spec.TextPart', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| GraphAgentExecutor | class |  |



## Class GraphAgentExecutor

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | GraphAgentExecutor |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(GraphAgentExecutor.class) | Logger |  |
| IGNORE_NODE_TYPE = Set.of("preLlm", "postLlm", "preTool", "tool", "postTool") | Set<String> |  |
| STREAMING_METADATA_KEY = "isStreaming" | String |  |
| executeAgent | Agent |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| executeStreamTask | void |  |
| cancel | void |  |
| executeForNonStreamTask | void |  |
| waitTaskCompleted | void |  |
| getRunnableConfig | RunnableConfig |  |
| newTask | Task |  |
| execute | void |  |
| isStreamRequest | boolean |  |




