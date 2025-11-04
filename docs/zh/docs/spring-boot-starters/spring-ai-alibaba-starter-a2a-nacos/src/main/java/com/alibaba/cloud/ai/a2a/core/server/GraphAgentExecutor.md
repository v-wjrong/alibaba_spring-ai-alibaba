# 基础信息

|      |      |
|------|------|
| 名称 | GraphAgentExecutor |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/core/server/GraphAgentExecutor.java |
| 包名 | com.alibaba.cloud.ai.a2a.core.server |
| 依赖项 | ['com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.graph.agent.BaseAgent', 'com.alibaba.cloud.ai.graph.exception.GraphRunnerException', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.util.StringUtils', 'java.util.Collections', 'java.util.List', 'java.util.Map', 'java.util.Set', 'java.util.UUID', 'java.util.concurrent.TimeUnit', 'java.util.concurrent.atomic.AtomicInteger', 'java.util.function.Consumer', 'com.alibaba.fastjson.JSON', 'com.alibaba.fastjson.JSONObject', 'io.a2a.A2A', 'io.a2a.server.agentexecution.AgentExecutor', 'io.a2a.server.agentexecution.RequestContext', 'io.a2a.server.events.EventQueue', 'io.a2a.server.tasks.TaskUpdater', 'io.a2a.spec.JSONRPCError', 'io.a2a.spec.Message', 'io.a2a.spec.MessageSendParams', 'io.a2a.spec.Part', 'io.a2a.spec.Task', 'io.a2a.spec.TaskState', 'io.a2a.spec.TaskStatus', 'io.a2a.spec.TextPart', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory', 'reactor.core.publisher.Flux'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| GraphAgentExecutor | class |  |



## 类 GraphAgentExecutor

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | GraphAgentExecutor |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(GraphAgentExecutor.class) | Logger |  |
| IGNORE_NODE_TYPE = Set.of("preLlm", "postLlm", "preTool", "tool", "postTool") | Set<String> |  |
| STREAMING_METADATA_KEY = "isStreaming" | String |  |
| executeAgent | Agent |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| executeStreamTask | void |  |
| cancel | void |  |
| executeForNonStreamTask | void |  |
| waitTaskCompleted | void |  |
| getRunnableConfig | RunnableConfig |  |
| newTask | Task |  |
| execute | void |  |
| isStreamRequest | boolean |  |




