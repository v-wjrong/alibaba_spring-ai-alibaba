# Basic Information

|      |      |
|------|------|
| Name | NacosAgentPromptBuilder |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosAgentPromptBuilder.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos |
| Dependencies | ['java.util.HashMap', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.utils.ChatOptionsProxy', 'com.alibaba.cloud.ai.agent.nacos.vo.PromptVO', 'com.alibaba.cloud.ai.graph.agent.DefaultBuilder', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.observation.model.ObservationMetadataAwareOptions', 'com.alibaba.fastjson.JSON', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.config.listener.Listener', 'com.alibaba.nacos.api.exception.NacosException', 'org.springframework.ai.chat.prompt.ChatOptions', 'org.springframework.ai.openai.OpenAiChatOptions'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosAgentPromptBuilder | class |  |



## Class NacosAgentPromptBuilder

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosAgentPromptBuilder |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nacosOptions | NacosOptions |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getMetadata | Map<String, String> |  |
| build | ReactAgent |  |
| registryPrompt | void |  |
| nacosOptions | NacosAgentPromptBuilder |  |




