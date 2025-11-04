# Basic Information

|      |      |
|------|------|
| Name | A2aServerProperties |
| Language | .java |
| Code Path | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/A2aServerProperties.java |
| Package Name | com.alibaba.cloud.ai.a2a.autoconfigure |
| Dependencies | ['com.alibaba.cloud.ai.a2a.core.constants.A2aConstants', 'com.alibaba.cloud.ai.a2a.core.route.JsonRpcA2aRouterProvider', 'com.alibaba.cloud.ai.a2a.core.utils.InetUtils', 'org.springframework.boot.context.properties.ConfigurationProperties', 'org.springframework.context.EnvironmentAware', 'org.springframework.core.env.Environment', 'org.springframework.util.StringUtils', 'jakarta.annotation.PostConstruct', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| Brief Description |  |

# Description



# Class Summary

| Name   | Type  | Description |
|-------|------|-------------|
| A2aServerProperties | class |  |



## Class A2aServerProperties

|      |      |
|------|------|
| Access Modifier | @ConfigurationProperties(prefix = A2aServerProperties.CONFIG_PREFIX);public |
| Type | class |
| Name | A2aServerProperties |
| Description |  |


### UML Class Diagram




### Internal Method Call Graph



### Field List

| Name  | Type  | Description |
|-------|-------|------|
| log = LoggerFactory.getLogger(A2aServerProperties.class) | Logger |  |
| address | String |  |
| agentCardUrl = JsonRpcA2aRouterProvider.DEFAULT_WELL_KNOWN_URL | String |  |
| type = A2aConstants.AGENT_TRANSPORT_TYPE_JSON_RPC | String |  |
| environment | Environment |  |
| messageUrl = JsonRpcA2aRouterProvider.DEFAULT_MESSAGE_URL | String |  |
| CONFIG_PREFIX = "spring.ai.alibaba.a2a.server" | String |  |
| version = A2aConstants.DEFAULT_AGENT_VERSION | String |  |
| port | Integer |  |

### Method List

| Name  | Type  | Description |
|-------|-------|------|
| setType | void |  |
| setAddress | void |  |
| setAgentCardUrl | void |  |
| getType | String |  |
| getVersion | String |  |
| setVersion | void |  |
| setEnvironment | void |  |
| setPort | void |  |
| getPort | Integer |  |
| getAgentCardUrl | String |  |
| getMessageUrl | String |  |
| init | void |  |
| setMessageUrl | void |  |
| getAddress | String |  |




