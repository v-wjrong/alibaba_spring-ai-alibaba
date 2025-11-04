# 基础信息

|      |      |
|------|------|
| 名称 | A2aClientAgentCardProviderAutoConfiguration |
| 编码语言 | .java |
| 代码路径 | spring-ai-alibaba/spring-boot-starters/spring-ai-alibaba-starter-a2a-nacos/src/main/java/com/alibaba/cloud/ai/a2a/autoconfigure/client/A2aClientAgentCardProviderAutoConfiguration.java |
| 包名 | com.alibaba.cloud.ai.a2a.autoconfigure.client |
| 依赖项 | ['com.alibaba.cloud.ai.a2a.autoconfigure.A2aClientAgentCardProperties', 'com.alibaba.cloud.ai.a2a.autoconfigure.client.condition.A2aClientAgentCardWellKnownCondition', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardProvider', 'com.alibaba.cloud.ai.graph.agent.a2a.AgentCardWrapper', 'com.alibaba.cloud.ai.graph.agent.a2a.RemoteAgentCardProvider', 'io.a2a.spec.AgentCard', 'org.springframework.boot.autoconfigure.AutoConfiguration', 'org.springframework.boot.autoconfigure.condition.ConditionalOnClass', 'org.springframework.boot.autoconfigure.condition.ConditionalOnProperty', 'org.springframework.boot.context.properties.EnableConfigurationProperties', 'org.springframework.context.annotation.Bean', 'org.springframework.context.annotation.Conditional'] |
| 概述说明 |  |

# 说明



# 类列表 Class Summary

| 名称   | 类型  | 说明 |
|-------|------|-------------|
| A2aClientAgentCardProviderAutoConfiguration | class |  |



## 类 A2aClientAgentCardProviderAutoConfiguration

|      |      |
|------|------|
| 访问范围 | @AutoConfiguration;@EnableConfigurationProperties({ A2aClientAgentCardProperties.class });public |
| 类型 | class |
| 名称 | A2aClientAgentCardProviderAutoConfiguration |
| 说明 |  |


### UML类图




### 内部方法调用关系图



### 字段列表 Field List

| 名称  | 类型  | 说明 |
|-------|-------|------|

### 方法列表

| 名称  | 类型  | 说明 |
|-------|-------|------|
| localAgentCardProvider | AgentCardProvider |  |
| remoteAgentCardProvider | AgentCardProvider |  |




