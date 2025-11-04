# 基础信息

|      |      |
|------|------|
| 名称 | NacosReactAgentBuilder |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosReactAgentBuilder.java |
| 包名 | com.alibaba.cloud.ai.agent.nacos |
| 依赖项 | ['java.util.List', 'java.util.Map', 'com.alibaba.cloud.ai.agent.nacos.utils.ChatOptionsProxy', 'com.alibaba.cloud.ai.agent.nacos.vo.AgentVO', 'com.alibaba.cloud.ai.agent.nacos.vo.McpServersVO', 'com.alibaba.cloud.ai.agent.nacos.vo.ModelVO', 'com.alibaba.cloud.ai.agent.nacos.vo.PromptVO', 'com.alibaba.cloud.ai.graph.agent.ReactAgent', 'com.alibaba.cloud.ai.graph.agent.node.AgentLlmNode', 'com.alibaba.cloud.ai.graph.agent.node.AgentToolNode', 'com.alibaba.cloud.ai.graph.exception.GraphStateException', 'com.alibaba.cloud.ai.observation.model.ObservationMetadataAwareOptions', 'com.alibaba.fastjson.JSON', 'com.alibaba.nacos.api.config.listener.AbstractListener', 'com.alibaba.nacos.api.config.listener.Listener', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.client.config.NacosConfigService', 'com.alibaba.nacos.common.utils.StringUtils', 'io.micrometer.observation.ObservationRegistry', 'org.apache.commons.collections4.CollectionUtils', 'org.springframework.ai.chat.client.ChatClient', 'org.springframework.ai.chat.model.ChatModel', 'org.springframework.ai.openai.OpenAiChatModel', 'org.springframework.ai.openai.OpenAiChatOptions', 'org.springframework.ai.openai.api.OpenAiApi', 'org.springframework.ai.tool.ToolCallback', 'com.alibaba.cloud.ai.agent.nacos.NacosAgentPromptBuilder.getMetadata', 'com.alibaba.cloud.ai.agent.nacos.NacosMcpToolsInjector.convert', 'com.alibaba.cloud.ai.agent.nacos.NacosModelInjector.replaceModel', 'com.alibaba.cloud.ai.agent.nacos.NacosPromptInjector.getPromptByKey'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosReactAgentBuilder | class |  |
| PromptListener | class |  |
| AgentBaseListener | class |  |



## 类 NacosReactAgentBuilder

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NacosReactAgentBuilder |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| nacosOptions | NacosOptions |  |
| agentVOHolder = new NacosContextHolder() | NacosContextHolder |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| buildProxyChatOptions | OpenAiChatOptions |  |
| registerModelListener | void |  |
| registerAgentWithPrompt | void |  |
| nacosOptions | NacosReactAgentBuilder |  |
| build | ReactAgent |  |
| registerPromptListener | void |  |
| registryMcpServerListener | void |  |
| createModel | ChatModel |  |



## 类 PromptListener

|      |      |
|------|------|
| 访问范围 |  |
| 类型 | class |
| 名称 | PromptListener |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| reactAgent | ReactAgent |  |
| nacosContextHolder | NacosContextHolder |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| receiveConfigInfo | void |  |



## 类 AgentBaseListener

|      |      |
|------|------|
| 访问范围 |  |
| 类型 | class |
| 名称 | AgentBaseListener |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| currentPromptKey | String |  |
| nacosOptions | NacosOptions |  |
| nacosContextHolder | NacosContextHolder |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| receiveConfigInfo | void |  |




