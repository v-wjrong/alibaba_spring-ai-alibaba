# 基础信息

|      |      |
|------|------|
| 名称 | NacosAgentCardProvider |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/discovery/NacosAgentCardProvider.java |
| 包名 | com.alibaba.cloud.ai.a2a.registry.nacos.discovery |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.registry.nacos.utils.AgentCardConverterUtil', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardProvider', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardWrapper', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.listener.AbstractNacosAgentCardListener', 'com.alibaba.nacos.api.ai.listener.NacosAgentCardEvent', 'com.alibaba.nacos.api.ai.model.a2a.AgentCard', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.api.exception.runtime.NacosRuntimeException', 'com.alibaba.nacos.common.utils.JacksonUtils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosAgentCardProvider | class |  |



## 类 NacosAgentCardProvider

|      |      |
|------|------|
| 访问范围 | public |
| 类型 | class |
| 名称 | NacosAgentCardProvider |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(NacosAgentCardProvider.class) | Logger |  |
| agentCard | AgentCardWrapper |  |
| a2aService | A2aService |  |

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| getAgentCard | AgentCardWrapper |  |
| getAgentCard | AgentCardWrapper |  |
| supportGetAgentCardByName | boolean |  |




