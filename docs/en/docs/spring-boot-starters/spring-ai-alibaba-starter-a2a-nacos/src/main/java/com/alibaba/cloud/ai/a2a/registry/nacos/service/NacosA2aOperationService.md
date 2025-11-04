# Basic Information

|      |      |
|------|------|
| Name | NacosA2aOperationService |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/registry/nacos/service/NacosA2aOperationService.java |
| Package Name | com.alibaba.cloud.ai.a2a.registry.nacos.service |
| Dependencies | ['com.alibaba.cloud.ai.a2a.registry.nacos.properties.NacosA2aProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.register.NacosA2aRegistryProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.utils.AgentCardConverterUtil', 'com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.constant.AiConstants', 'com.alibaba.nacos.api.ai.model.a2a.AgentCard', 'com.alibaba.nacos.api.ai.model.a2a.AgentEndpoint', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.api.exception.runtime.NacosRuntimeException', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosA2aOperationService | class |  |



## Class NacosA2aOperationService

|      |      |
|------|------|
| Access Modifier | public |
| Type | class |
| Name | NacosA2aOperationService |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| a2aServerProperties | A2aServerProperties |  |
| LOGGER = LoggerFactory.getLogger(NacosA2aOperationService.class) | Logger |  |
| a2aService | A2aService |  |
| nacosA2aProperties | NacosA2aProperties |  |
| nacosA2aRegistryProperties | NacosA2aRegistryProperties |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| registerAgent | void |  |
| tryReleaseAgentCard | void |  |
| registerEndpoint | void |  |




