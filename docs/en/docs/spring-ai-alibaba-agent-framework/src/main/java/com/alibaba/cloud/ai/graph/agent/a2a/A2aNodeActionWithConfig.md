# Basic Information

|      |      |
|------|------|
| Name | A2aNodeActionWithConfig |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/a2a/A2aNodeActionWithConfig.java |
| Package Name | com.alibaba.cloud.ai.graph.agent.a2a |
| Dependencies | ['com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.GraphResponse', 'com.alibaba.cloud.ai.graph.NodeOutput', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.RunnableConfig', 'com.alibaba.cloud.ai.graph.action.NodeActionWithConfig', 'com.alibaba.cloud.ai.graph.async.AsyncGenerator', 'com.alibaba.cloud.ai.graph.async.AsyncGeneratorQueue', 'com.alibaba.cloud.ai.graph.streaming.StreamingOutput', 'org.springframework.ai.chat.prompt.PromptTemplate', 'org.springframework.util.StringUtils', 'java.io.BufferedReader', 'java.io.InputStreamReader', 'java.nio.charset.StandardCharsets', 'java.util.HashMap', 'java.util.List', 'java.util.Map', 'java.util.UUID', 'java.util.concurrent.BlockingQueue', 'java.util.concurrent.LinkedBlockingQueue', 'com.alibaba.fastjson.JSON', 'com.alibaba.fastjson.TypeReference', 'com.fasterxml.jackson.databind.ObjectMapper', 'org.apache.http.HttpEntity', 'org.apache.http.client.methods.CloseableHttpResponse', 'org.apache.http.client.methods.HttpPost', 'org.apache.http.entity.ContentType', 'org.apache.http.entity.StringEntity', 'org.apache.http.impl.client.CloseableHttpClient', 'org.apache.http.impl.client.HttpClients', 'org.apache.http.util.EntityUtils', 'reactor.core.Disposable', 'reactor.core.publisher.Flux', 'reactor.core.publisher.FluxSink', 'reactor.core.scheduler.Schedulers', 'java.lang.String.format'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aNodeActionWithConfig | class |  |



## Class A2aNodeActionWithConfig

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | A2aNodeActionWithConfig |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| agentCard | AgentCardWrapper |  |
| includeContents | boolean |  |
| shareState | boolean |  |
| parentCompileConfig | CompileConfig |  |
| objectMapper = new ObjectMapper() | ObjectMapper |  |
| instruction | String |  |
| streaming | boolean |  |
| outputKeyToParent | String |  |

### Method List

| Name  | Type  | Description |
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




