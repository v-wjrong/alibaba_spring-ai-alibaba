# 基础信息

|      |      |
|------|------|
| 名称 | NacosAgentPromptBuilder |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosAgentPromptBuilder.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos |
| 依赖项 | ['java.util.HashMap', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.utils.ChatOptionsProxy', 'com.alibaba.cloud.ai.agent.nacos.vo.PromptVO', 'com.alibaba.cloud.ai.graph.agent.DefaultBuilder', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.observation.model.ObservationMetadataAwareOptions', 'com.alibaba.fastjson.JSON', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.config.listener.Listener', 'com.alibaba.nacos.api.exception.NacosException', 'org.springframework.ai.chat.prompt.ChatOptions', 'org.springframework.ai.openai.OpenAiChatOptions'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosAgentPromptBuilder | class |  |



## 类 NacosAgentPromptBuilder

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NacosAgentPromptBuilder |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nacosOptions | NacosOptions |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getMetadata | Map<String, String> |  |
| build | ReactAgent |  |
| registryPrompt | void |  |
| nacosOptions | NacosAgentPromptBuilder |  |




