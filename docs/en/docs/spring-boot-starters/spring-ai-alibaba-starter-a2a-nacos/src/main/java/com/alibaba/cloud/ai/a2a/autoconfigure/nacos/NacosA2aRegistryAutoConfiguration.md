# Basic Information

|      |      |
|------|------|
| Name | NacosA2aRegistryAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/nacos/NacosA2aRegistryAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.nacos |
| Dependencies | ['com.alibaba.cloud.ai.a2a.registry.nacos.properties.NacosA2aProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.register.NacosA2aRegistryProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.register.NacosAgentRegistry', 'com.alibaba.cloud.ai.a2a.registry.nacos.service.NacosA2aOperationService', 'com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.server.A2aServerAgentCardAutoConfiguration', 'com.alibaba.cloud.ai.a2a.autoconfigure.server.A2aServerRegistryAutoConfiguration', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.AiFactory', 'com.alibaba.nacos.api.exception.NacosException'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosA2aRegistryAutoConfiguration | class |  |



## Class NacosA2aRegistryAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @ConditionalOnClass({ A2aServerAgentCardAutoConfiguration.class, A2aServerRegistryAutoConfiguration.class });@AutoConfiguration(after = A2aServerAgentCardAutoConfiguration.class,;		before = { A2aServerRegistryAutoConfiguration.class });@EnableConfigurationProperties({ NacosA2aProperties.class, NacosA2aRegistryProperties.class });@ConditionalOnProperty(prefix = NacosA2aRegistryProperties.PREFIX, value = ".enabled", havingValue = "true",;		matchIfMissing = true);public |
| Type | class |
| Name | NacosA2aRegistryAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| a2aService | A2aService |  |
| nacosA2aOperationService | NacosA2aOperationService |  |
| nacosAgentRegistry | NacosAgentRegistry |  |




