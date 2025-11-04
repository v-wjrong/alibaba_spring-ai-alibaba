# Basic Information

|      |      |
|------|------|
| Name | NacosReactAgentBuilder |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosReactAgentBuilder.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos |
| Dependencies | ['java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.utils.ChatOptionsProxy', 'com.alibaba.cloud.ai.agent.nacos.vo.AgentVO', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.agent.nacos.vo.ModelVO', 'com.alibaba.cloud.ai.agent.nacos.vo.PromptVO', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.node.AgentLlmNode', 'com.alibaba.cloud.ai.graph.agent.node.AgentToolNode', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.observation.model.ObservationMetadataAwareOptions', 'com.alibaba.fastjson.JSON', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.config.listener.Listener', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.client.config.NacosConfigService', 'com.alibaba.nacos.common.utils.StringUtils', 'io.micrometer.observation.ObservationRegistry', 'org.apache.commons.collections4.CollectionUtils', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.openai.OpenAiChatModel', 'org.springframework.ai.openai.OpenAiChatOptions', 'org.springframework.ai.openai.api.OpenAiApi', 'org.springframework.ai.tool.ToolCallback', 'com.alibaba.cloud.ai.agent.nacos.NacosAgentPromptBuilder.getMetadata', 'com.alibaba.cloud.ai.agent.nacos.NacosMcpToolsInjector.convert', 'com.alibaba.cloud.ai.agent.nacos.NacosModelInjector.replaceModel', 'com.alibaba.cloud.ai.agent.nacos.NacosPromptInjector.getPromptByKey'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosReactAgentBuilder | class |  |
| PromptListener | class |  |
| AgentBaseListener | class |  |



## Class NacosReactAgentBuilder

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosReactAgentBuilder |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| nacosOptions | NacosOptions |  |
| agentVOHolder = new NacosContextHolder() | NacosContextHolder |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| buildProxyChatOptions | OpenAiChatOptions |  |
| registerModelListener | void |  |
| registerAgentWithPrompt | void |  |
| nacosOptions | NacosReactAgentBuilder |  |
| build | ReactAgent |  |
| registerPromptListener | void |  |
| registryMcpServerListener | void |  |
| createModel | ChatModel |  |



## Class PromptListener

|      |      |
|------|------|
| Access Modifier |  |
| Type | class |
| Name | PromptListener |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| reactAgent | ReactAgent |  |
| nacosContextHolder | NacosContextHolder |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| receiveConfigInfo | void |  |



## Class AgentBaseListener

|      |      |
|------|------|
| Access Modifier |  |
| Type | class |
| Name | AgentBaseListener |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| currentPromptKey | String |  |
| nacosOptions | NacosOptions |  |
| nacosContextHolder | NacosContextHolder |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| receiveConfigInfo | void |  |




