# Basic Information

|      |      |
|------|------|
| Name | NacosA2aDiscoveryAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/nacos/NacosA2aDiscoveryAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.nacos |
| Dependencies | ['com.alibaba.cloud.ai.a2a.registry.nacos.discovery.NacosAgentCardProvider', 'com.alibaba.cloud.ai.a2a.registry.nacos.properties.NacosA2aProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.client.A2aClientAgentCardProviderAutoConfiguration', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.AiFactory', 'com.alibaba.nacos.api.exception.NacosException'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosA2aDiscoveryAutoConfiguration | class |  |



## Class NacosA2aDiscoveryAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration(before = { A2aClientAgentCardProviderAutoConfiguration.class });@ConditionalOnClass({ A2aClientAgentCardProviderAutoConfiguration.class });@EnableConfigurationProperties({ NacosA2aProperties.class });@ConditionalOnProperty(prefix = NacosA2aProperties.PREFIX, value = "discovery.enabled", havingValue = "true",;		matchIfMissing = true);public |
| Type | class |
| Name | NacosA2aDiscoveryAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| nacosAgentCardProvider | NacosAgentCardProvider |  |
| a2aService | A2aService |  |




