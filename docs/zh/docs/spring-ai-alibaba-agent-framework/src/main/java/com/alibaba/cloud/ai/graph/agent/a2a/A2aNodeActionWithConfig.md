# 基础信息

|      |      |
|------|------|
| 名称 | A2aNodeActionWithConfig |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/a2a/A2aNodeActionWithConfig.java |
| 包名 | com.alibaba.cloud.ai.graph.agent.a2a |
| 依赖项 | ['com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.async.AsyncGenerator', 'com.alibaba.cloud.ai.graph.async.AsyncGeneratorQueue', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.prompt.PromptTemplate', 'org.springframework.util.StringUtils', 'java.io.BufferedReader', 'java.io.InputStreamReader', 'java.nio.charset.StandardCharsets', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.UUID', 'java.util.concurrent.BlockingQueue', 'java.util.concurrent.LinkedBlockingQueue', 'com.alibaba.fastjson.JSON', 'com.alibaba.fastjson.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.apache.http.HttpEntity', 'org.apache.http.client.methods.CloseableHttpResponse', 'org.apache.http.client.methods.HttpPost', 'org.apache.http.entity.ContentType', 'org.apache.http.entity.StringEntity', 'org.apache.http.impl.client.CloseableHttpClient', 'org.apache.http.impl.client.HttpClients', 'org.apache.http.util.EntityUtils', 'reactor.core.Disposable', 'reactor.core.publisher.Flux', 'reactor.core.publisher.FluxSink', 'reactor.core.scheduler.Schedulers', 'java.lang.String.format'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aNodeActionWithConfig | class |  |



## 类 A2aNodeActionWithConfig

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | A2aNodeActionWithConfig |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| agentCard | AgentCardWrapper |  |
| includeContents | boolean |  |
| shareState | boolean |  |
| parentCompileConfig | CompileConfig |  |
| objectMapper = new ObjectMapper() | ObjectMapper |  |
| instruction | String |  |
| streaming | boolean |  |
| outputKeyToParent | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| createRealTimeSseStreamingGenerator | AsyncGenerator<NodeOutput> |  |
| createSseStreamingGenerator | AsyncGenerator<NodeOutput> |  |
| getSubGraphRunnableConfig | RunnableConfig |  |
| createStreamingGenerator | AsyncGenerator<NodeOutput> |  |
| resolveAgentBaseUrl | String |  |
| subGraphId | String |  |
| createSingleStreamingGenerator | AsyncGenerator<NodeOutput> |  |
| autoDetectAndParseResponse | Map<String, Object> |  |
| getEffectiveInstruction | String |  |
| parseStreamingResponse | Map<String, Object> |  |
| isSSEResponse | boolean |  |
| toFlux | Flux<GraphResponse<E>> |  |
| sendMessageToServer | String |  |
| createStreamingOutputFromResult | StreamingOutput |  |
| unwrapCompletionException | Throwable |  |
| extractResponseText | String |  |
| apply | Map<String, Object> |  |
| buildSendStreamingMessageRequest | String |  |
| buildSendMessageRequest | String |  |
| drainGenerator | void |  |




