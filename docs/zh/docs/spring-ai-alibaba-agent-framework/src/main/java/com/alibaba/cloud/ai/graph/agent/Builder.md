# 基础信息

|      |      |
|------|------|
| 名称 | Builder |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-ai-alibaba-agent-framework/src/main/java/com/alibaba/cloud/ai/graph/agent/Builder.java |
| 包名 | com.alibaba.cloud.ai.graph.agent |
| 依赖项 | ['java.lang.reflect.Type', 'java.util.Arrays', 'java.util.List', 'java.util.function.Function', 'com.alibaba.cloud.ai.graph.CompileConfig', 'com.alibaba.cloud.ai.graph.KeyStrategy', 'com.alibaba.cloud.ai.graph.OverAllState', 'com.alibaba.cloud.ai.graph.agent.hook.Hook', 'com.alibaba.cloud.ai.graph.agent.interceptor.Interceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ModelInterceptor', 'com.alibaba.cloud.ai.graph.agent.interceptor.ToolInterceptor', 'com.alibaba.cloud.ai.graph.checkpoint.BaseCheckpointSaver', 'com.alibaba.cloud.ai.graph.checkpoint.config.SaverConfig', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'io.micrometer.observation.ObservationRegistry', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.client.observation.ChatClientObservationConvention', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.chat.prompt.ChatOptions', 'org.springframework.ai.tool.ToolCallback', 'org.springframework.ai.tool.resolution.ToolCallbackResolver'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| Builder | class |  |



## 类 Builder

|      |      |
|------|------|
| 访问范围 | public abstract |
| 类型 | class |
| 名称 | Builder |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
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




