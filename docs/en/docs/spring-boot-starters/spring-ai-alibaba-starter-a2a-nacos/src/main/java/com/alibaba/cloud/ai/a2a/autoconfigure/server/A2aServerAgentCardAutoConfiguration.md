# Basic Information

|      |      |
|------|------|
| Name | A2aServerAgentCardAutoConfiguration |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerAgentCardAutoConfiguration.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| Dependencies | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerAgentCardProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.a2a.core.constants.A2aConstants', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.util.StringUtils', 'java.util.List', 'io.a2a.spec.AgentCapabilities', 'io.a2a.spec.AgentCard', 'io.a2a.spec.AgentInterface', 'io.a2a.spec.AgentSkill'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aServerAgentCardAutoConfiguration | class |  |



## Class A2aServerAgentCardAutoConfiguration

|      |      |
|------|------|
| Access Modifier | @AutoConfiguration;@ConditionalOnMissingBean(AgentCard.class);@EnableConfigurationProperties({ A2aServerProperties.class, A2aServerAgentCardProperties.class });public |
| Type | class |
| Name | A2aServerAgentCardAutoConfiguration |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| DEFAULT_PROTOCOL = "http://" | String |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| getDefaultOutputModes | List<String> |  |
| getCapabilities | AgentCapabilities |  |
| getAgentSkills | List<AgentSkill> |  |
| getUrl | String |  |
| getDescription | String |  |
| getDefaultInputModes | List<String> |  |
| getName | String |  |
| agentCard | AgentCard |  |
| getAdditionalInterfaces | List<AgentInterface> |  |
| buildUrl | String |  |




