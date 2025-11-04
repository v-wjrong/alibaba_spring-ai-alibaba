# Basic Information

|      |      |
|------|------|
| Name | NacosAgentCardProvider |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/discovery/NacosAgentCardProvider.java |
| Package Name | com.alibaba.cloud.ai.a2a.registry.nacos.discovery |
| Dependencies | ['com.alibaba.cloud.ai.a2a.registry.nacos.utils.AgentCardConverterUtil', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardProvider', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardWrapper', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.listener.AbstractNacosAgentCardListener', 'com.alibaba.nacos.api.ai.listener.NacosAgentCardEvent', 'com.alibaba.nacos.api.ai.model.a2a.AgentCard', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.api.exception.runtime.NacosRuntimeException', 'com.alibaba.nacos.common.utils.JacksonUtils', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosAgentCardProvider | class |  |



## Class NacosAgentCardProvider

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosAgentCardProvider |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| LOGGER = LoggerFactory.getLogger(NacosAgentCardProvider.class) | Logger |  |
| agentCard | AgentCardWrapper |  |
| a2aService | A2aService |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getAgentCard | AgentCardWrapper |  |
| getAgentCard | AgentCardWrapper |  |
| supportGetAgentCardByName | boolean |  |




