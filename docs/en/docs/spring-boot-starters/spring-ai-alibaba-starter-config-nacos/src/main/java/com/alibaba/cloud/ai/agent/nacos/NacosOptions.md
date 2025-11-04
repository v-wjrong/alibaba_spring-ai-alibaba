# Basic Information

|      |      |
|------|------|
| Name | NacosOptions |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/NacosOptions.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos |
| Dependencies | ['java.util.Properties', 'com.alibaba.cloud.ai.mcp.nacos.service.NacosMcpOperationService', 'com.alibaba.nacos.api.exception.NacosException', 'com.alibaba.nacos.client.config.NacosConfigService', 'com.alibaba.nacos.common.utils.StringUtils', 'com.alibaba.nacos.maintainer.client.ai.AiMaintainerService', 'com.alibaba.nacos.maintainer.client.ai.NacosAiMaintainerServiceImpl', 'lombok.Data'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosOptions | class |  |



## Class NacosOptions

|      |      |
|------|------|
| Access Modifier | @Data;public |
| Type | class |
| Name | NacosOptions |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| agentBaseEncrypted | boolean |  |
| nacosConfigService | NacosConfigService |  |
| mcpServersEncrypted | boolean |  |
| mcpOperationService | NacosMcpOperationService |  |
| modelEncrypted | boolean |  |
| promptKey | String |  |
| nacosAiMaintainerService | AiMaintainerService |  |
| encrypted | boolean |  |
| promptEncrypted | boolean |  |
| observationConfiguration | ObservationConfiguration |  |
| agentName | String |  |
| mcpNamespace | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| encryptParamInit | void |  |




