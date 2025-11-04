# Basic Information

|      |      |
|------|------|
| Name | NacosAgentConfig |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-config-nacos/src/main/java/com/alibaba/cloud/ai/agent/nacos/config/NacosAgentConfig.java |
| Package Name | com.alibaba.cloud.ai.agent.nacos.config |
| Dependencies | ['java.util.Arrays', 'java.util.Map', 'java.util.Properties', 'java.util.stream.Collectors', 'com.alibaba.cloud.ai.agent.nacos.NacosOptions', 'com.alibaba.cloud.ai.agent.nacos.ObservationConfiguration', 'com.alibaba.nacos.api.exception.NacosException', 'io.micrometer.observation.ObservationRegistry', 'org.springframework.ai.chat.client.observation.ChatClientObservationConvention', 'org.springframework.ai.chat.observation.ChatModelObservationConvention', 'org.springframework.ai.model.tool.ToolCallingManager', 'org.springframework.beans.factory.ObjectProvider', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.context.annotation.Bean', 'org.springframework.core.env.ConfigurableEnvironment', 'org.springframework.core.env.EnumerablePropertySource', 'org.springframework.stereotype.Component'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| NacosAgentConfig | class |  |



## Class NacosAgentConfig

|      |      |
|------|------|
| Access Modifier | @ConditionalOnProperty(name = "spring.ai.alibaba.agent.proxy.nacos.enabled", havingValue = "true", matchIfMissing = true);@Component;public |
| Type | class |
| Name | NacosAgentConfig |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| nacosOptions | NacosOptions |  |
| nacosAgentProxyProperties | Properties |  |
| observationConfiguration | ObservationConfiguration |  |




