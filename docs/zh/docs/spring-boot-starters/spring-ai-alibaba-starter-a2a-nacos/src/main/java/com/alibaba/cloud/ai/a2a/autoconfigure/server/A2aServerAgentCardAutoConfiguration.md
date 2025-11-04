# 基础信息

|      |      |
|------|------|
| 名称 | A2aServerAgentCardAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/server/A2aServerAgentCardAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure.server |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerAgentCardProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.A2aServerProperties', 'com.alibaba.cloud.ai.graph.agent.Agent', 'com.alibaba.cloud.ai.a2a.core.constants.A2aConstants', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnBean', 'org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.util.StringUtils', 'java.util.List', 'io.a2a.spec.AgentCapabilities', 'io.a2a.spec.AgentCard', 'io.a2a.spec.AgentInterface', 'io.a2a.spec.AgentSkill'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aServerAgentCardAutoConfiguration | class |  |



## 类 A2aServerAgentCardAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @AutoConfiguration;@ConditionalOnMissingBean(AgentCard.class);@EnableConfigurationProperties({ A2aServerProperties.class, A2aServerAgentCardProperties.class });public |
| 类型 | class |
| 名称 | A2aServerAgentCardAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|
| DEFAULT_PROTOCOL = "http://" | String |  |

### 方法列表

| 名称  | 类型  | 说明 |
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




