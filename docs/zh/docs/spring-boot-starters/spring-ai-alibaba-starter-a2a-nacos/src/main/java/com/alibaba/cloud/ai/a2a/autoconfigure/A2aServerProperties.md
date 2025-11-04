# 基础信息

|      |      |
|------|------|
| 名称 | A2aServerProperties |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/A2aServerProperties.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.core.constants.A2aConstants', 'com.alibaba.cloud.ai.a2a.core.route.JsonRpcA2aRouterProvider', 'com.alibaba.cloud.ai.a2a.core.utils.InetUtils', 'org.springframework.boot.context.properties.ConfigurationProperties', 'org.springframework.context.EnvironmentAware', 'org.springframework.core.env.Environment', 'org.springframework.util.StringUtils', 'jakarta.annotation.PostConstruct', 'org.slf4j.Logger', 'org.slf4j.LoggerFactory'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aServerProperties | class |  |



## 类 A2aServerProperties

|      |      |
|------|------|
| 访问范围 | @ConfigurationProperties(prefix = A2aServerProperties.CONFIG_PREFIX);public |
| 类型 | class |
| 名称 | A2aServerProperties |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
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

### 方法列表

| 名称  | 类型  | 说明 |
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




