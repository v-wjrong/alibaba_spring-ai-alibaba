# 基础信息

|      |      |
|------|------|
| 名称 | NacosA2aRegistryAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/nacos/NacosA2aRegistryAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure.nacos |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.registry.nacos.properties.NacosA2aProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.register.NacosA2aRegistryProperties', 'com.alibaba.cloud.ai.a2a.registry.nacos.register.NacosAgentRegistry', 'com.alibaba.cloud.ai.a2a.registry.nacos.service.NacosA2aOperationService', 'com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.server.A2aServerAgentCardAutoConfiguration', 'com.alibaba.cloud.ai.a2a.autoconfigure.server.A2aServerRegistryAutoConfiguration', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'com.alibaba.nacos.api.ai.A2aService', 'com.alibaba.nacos.api.ai.AiFactory', 'com.alibaba.nacos.api.exception.NacosException'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| NacosA2aRegistryAutoConfiguration | class |  |



## 类 NacosA2aRegistryAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @ConditionalOnClass({ A2aServerAgentCardAutoConfiguration.class, A2aServerRegistryAutoConfiguration.class });@AutoConfiguration(after = A2aServerAgentCardAutoConfiguration.class,;		before = { A2aServerRegistryAutoConfiguration.class });@EnableConfigurationProperties({ NacosA2aProperties.class, NacosA2aRegistryProperties.class });@ConditionalOnProperty(prefix = NacosA2aRegistryProperties.PREFIX, value = ".enabled", havingValue = "true",;		matchIfMissing = true);public |
| 类型 | class |
| 名称 | NacosA2aRegistryAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| a2aService | A2aService |  |
| nacosA2aOperationService | NacosA2aOperationService |  |
| nacosAgentRegistry | NacosAgentRegistry |  |




