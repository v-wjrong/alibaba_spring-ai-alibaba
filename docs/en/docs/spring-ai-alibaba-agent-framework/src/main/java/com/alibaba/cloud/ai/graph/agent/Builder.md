# Basic Information

|      |      |
|------|------|
| Name | Builder |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/Builder.java |
| Package Name | com.alibaba.cloud.ai.graph.agent |
| Dependencies | ['java.lang.reflect.Type', 'java.util.Arrays', 'java.util.List', 'java.util.function.Function', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.agent.hook.Hook', 'com.alibaba.cloud.ai.graph.agent.interceptor.Interceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'io.micrometer.observation.ObservationRegistry', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.client.observation.ChatClientObservationConvention', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.ChatOptions', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.resolution.ToolCallbackResolver'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| Builder | class |  |



## Class Builder

|      |      |
|------|------|
| Access Modifier | public abstract |
| Type | class |
| Name | Builder |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| outputType | Class<?> |  |
| saver | BaseCheckpointSaver |  |
| resolver | ToolCallbackResolver |  |
| returnReasoningContents | boolean |  |
| shouldContinueFunc | Function<OverAllState, Boolean> |  |
| chatClient | ChatClient |  |
| hooks | List<Hook> |  |
| observationRegistry | ObservationRegistry |  |
| description | String |  |
| outputKeyStrategy | KeyStrategy |  |
| outputSchema | String |  |
| inputType | Type |  |
| toolInterceptors | List<ToolInterceptor> |  |
| interceptors | List<Interceptor> |  |
| tools | List<ToolCallback> |  |
| instruction | String |  |
| inputSchema | String |  |
| outputKey | String |  |
| maxIterations = 10 | int |  |
| modelInterceptors | List<ModelInterceptor> |  |
| releaseThread | boolean |  |
| systemPrompt | String |  |
| name | String |  |
| customObservationConvention | ChatClientObservationConvention |  |
| includeContents = true | boolean |  |
| chatOptions | ChatOptions |  |
| model | ChatModel |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| outputSchema | Builder |  |
| includeContents | Builder |  |
| interceptors | Builder |  |
| customObservationConvention | Builder |  |
| buildConfig | CompileConfig |  |
| releaseThread | Builder |  |
| inputType | Builder |  |
| outputKeyStrategy | Builder |  |
| observationRegistry | Builder |  |
| inputSchema | Builder |  |
| chatOptions | Builder |  |
| interceptors | Builder |  |
| tools | Builder |  |
| returnReasoningContents | Builder |  |
| instruction | Builder |  |
| resolver | Builder |  |
| model | Builder |  |
| outputType | Builder |  |
| description | Builder |  |
| hooks | Builder |  |
| outputKey | Builder |  |
| hooks | Builder |  |
| build | ReactAgent |  |
| systemPrompt | Builder |  |
| tools | Builder |  |
| name | Builder |  |
| shouldContinueFunction | Builder |  |
| maxIterations | Builder |  |
| chatClient | Builder |  |
| saver | Builder |  |




