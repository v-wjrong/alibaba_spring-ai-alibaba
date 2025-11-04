# Basic Information

|      |      |
|------|------|
| Name | AgentCardConverterUtil |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/utils/AgentCardConverterUtil.java |
| Package Name | com.alibaba.cloud.ai.a2a.registry.nacos.utils |
| Dependencies | ['java.util.List', 'java.util.Map', 'java.util.stream.Collectors', 'com.alibaba.nacos.api.ai.model.a2a.AgentCapabilities', 'com.alibaba.nacos.api.ai.model.a2a.AgentCard', 'com.alibaba.nacos.api.ai.model.a2a.AgentInterface', 'com.alibaba.nacos.api.ai.model.a2a.AgentProvider', 'com.alibaba.nacos.api.ai.model.a2a.AgentSkill', 'com.alibaba.nacos.api.ai.model.a2a.SecurityScheme', 'com.alibaba.nacos.common.utils.JacksonUtils', 'com.fasterxml.jackson.core.type.TypeReference'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| AgentCardConverterUtil | class |  |



## Class AgentCardConverterUtil

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | AgentCardConverterUtil |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| convertToNacosAgentCard | AgentCard |  |
| convertToNacosAgentCapabilities | AgentCapabilities |  |
| convertToNacosAgentInterfaces | List<AgentInterface> |  |
| convertToNacosAgentSkill | AgentSkill |  |
| convertToA2aAgentCapabilities | io.a2a.spec.AgentCapabilities |  |
| transferAgentInterface | io.a2a.spec.AgentInterface |  |
| convertToA2aAgentInterfaces | List<io.a2a.spec.AgentInterface> |  |
| convertToA2aAgentCard | io.a2a.spec.AgentCard |  |
| transferAgentSkill | io.a2a.spec.AgentSkill |  |
| convertToA2aAgentSecuritySchemes | Map<String, io.a2a.spec.SecurityScheme> |  |
| convertToNacosAgentInterface | AgentInterface |  |
| convertToNacosAgentProvider | AgentProvider |  |
| convertToA2aAgentSkills | List<io.a2a.spec.AgentSkill> |  |
| convertToA2aAgentProvider | io.a2a.spec.AgentProvider |  |
| convertToNacosSecuritySchemes | Map<String, SecurityScheme> |  |




